_Updated 19-03-2023_
# Primer on Discord

I've never been much of a Discord user, but I just realized it's a killer platforms for developing apps. Discord is probably one of the best examples of "webhook applications" on the internet right now 

Your users get a world-class social platform with audio, video, and text and developers get a fully-featured API for developing `bots` - for **free**.

# The Discord-specific Parts

Every Discord "bot" you see on the platform is created through `applications`. You can read more about this distinction in FAQs. 

To build confidence in what we're actually doing - we are walking through everything you need to know about creating and tearing down all of the resources we're using.

The only entry point for building Discord `applications` is through https://discord.com/developers/applications

1. Navigate to [discord.com/developers](https://discord.com/developers/applications)
2. Click `Create Application` (creates `application` resource)
3. Navigate to `Sidebar > Bot` 
4. Add `Bot > Disable "Public Bot" Switch` (creates `bot` resource)
5. Navigate to `Sidebar > OAuth > URL Generator`
6. Check off `Scopes > "bot"` and `Bot Permissions > Text Permissions > "Send Messages"`
7. Open URL in another tab and `Add to Server` (creates `integrations` resource and `bot` user)

You can now see that a bot is on your server, it just can't do anything yet. 

- To delete all resources at once, delete the `application` (`Navigate to discord.com/developers > Delete App`)
- To delete `integrations` navigate to `Server Settings > Integrations > Bots and Apps > Remove Integration`
- To get rid of the `bot` user, `kick` them out of the server `Right-click Bot Profile > Kick`

# Setup a Discord Bot Locally (Your Development Platform)

The Discord "bot" is just a server that acts as a "webhook target". In other words, it's effectively a server that listens for POST requests and responds depending on the data). Discord expects you to provide a public endpoint to POST interaction data.

I want to be able to test and deploy Discord bots as quickly as possible, so I shouldn't have to read through a bunch of documentation around permissions, security, deploying custom infrastructure, etc.

## Simple Web Server

Here we're going to use Python for demonstration because it's the most readable.

1. Setup virtual environment
```
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies - we only need a method of responding to POST requests.
```
pip install fastapi
pip install "uvicorn[standard]"
```

3. Setup the most basic server that responds to POST requests, accepts JSON data, and returns it back to the client.
```python
# ./main.py
from fastapi import FastAPI, Request, Response

app = FastAPI()

@app.post("/")
async def target(request: Request):
  data = await request.json()
  return data
```

Now, we can start the local server on port 8000 and test it out.
```
uvicorn main:app --port 8000 --reload
```

For the sake of making experimentation easier, we will make a file containing the data for the requests and reference it later in `curl`
```json
{ "data": "hello" }
```

Now, we can post data to the local server and get the response back
```
curl http://localhost:8000 -d @request.json -v
```

## Listening for Discord Interactions

In order to listen to `interactions` on this server we need to figure out a way for Discord to POST data to our server. 

We'll be using `cloudflared` to accomplish this. See FAQ if you're wondering how this works or are afraid that it's dangerous.

```
brew install cloudflared
```

Once it's finished installing we can start the local server and make it available to the public internet (you probably want to run these commands in separate shell instances)

```
uvicorn main:app --port 8000 --reload
cloudflared tunnel --url localhost:8000
```

Now, all we have to do is copy the URL provided by `cloudflared` and paste it into the interactions URL of the app.


## Signature Validation

- [Directly from the guide on validating the signature](https://discord.com/developers/docs/interactions/receiving-and-responding#security-and-authorization)
- [Adding Interactions Endpoint URL](https://discord.com/developers/docs/tutorials/upgrading-to-application-commands#adding-an-interactions-endpoint-url)

In order to start receiving requests from interactions, we need to
1. respond to PING (payload contains `{ "type": 1 }`)
2. be able to validate the signature (they will likely check if the endpoint 401s using invalid requests)

First, let's handle the ping.

```python
# ./main.py
from fastapi import FastAPI, Request

app = FastAPI()

@app.post("/")
async def target(request: Request):
  data = await request.json()
  return data
```

Then, we have to add all of the verification logic (this comes from Discord docs, see FAQs to explain why we add `nacl`)

```
pip install nacl
```

```python
import json
from fastapi import FastAPI, Request, Response
from nacl.signing import VerifyKey
from nacl.exceptions import BadSignatureError

PUBLIC_KEY      = os.getenv("MINIAPP_PUBLIC_KEY")

app = FastAPI()

@app.post("/")
async def target(req: Request, res: Response):

  verify_key = VerifyKey(bytes.fromhex(PUBLIC_KEY))

  signature = req.headers["X-Signature-Ed25519"]
  timestamp = req.headers["X-Signature-Timestamp"]
  body = (await req.body()).decode("utf-8")

  try:
    verify_key.verify(f'{timestamp}{body}'.encode(), bytes.fromhex(signature))
  except BadSignatureError:
    res.status_code = 401
    return {"error": "Invalid request signature"}

  data = json.loads(body)

  if data.get("type") == 1: return {"type": 1}

  return data
```

## Register Slash Commands

- [Discord - Registering Slash Commands](https://discord.com/developers/docs/interactions/application-commands#registering-a-command)

Now, when we add the tunnel URL to the interactions endpoint - it will pass the criteria. However, we're still not finished setting up. In order to make the bot useful at all, it needs something like `Slash Commands`.

Here, we'll setup a file that defines a simple Slash Command
```json
{
  "name": "echo",
  "type": 1,
  "description": "echo a message"
}
```

And a simple Python script to enumerate the directory for slash commands

```python
import os, pathlib
import requests, json

APPLICATION_ID  = os.getenv("MINIAPP_ID")
BOT_TOKEN       = os.getenv("MINIBOT_TOKEN")
DISCORD_COMMAND_URL = f"https://discord.com/api/v10/applications/{APPLICATION_ID}/commands"

if APPLICATION_ID is None or BOT_TOKEN is None:
  print("Please set the environment variables MINIAPP_ID and MINIBOT_TOKEN")
  exit(1)

headers = {
    "Authorization": f"Bot {BOT_TOKEN}"
}

commands_directory = pathlib.Path(__file__).parent.absolute() / "commands"

for file in commands_directory.glob("*.json"):
    with open(file, "r") as f:
      command_config = json.load(f)
      r = requests.post(DISCORD_COMMAND_URL, headers=headers, json=command_config)
      print(r.status_code)
      print(r.text)
```

## Receiving your First Event Payload

Once you've registered the event, you are ready to execute a `Slash Command` in your discord server and receive your first event payload.

However, you'll see that the UI will render an error to the user. If we go back into the docs, we'll find out that we need to respond to the interaction properly.

- [Format for Responding to Interactions](https://discord.com/developers/docs/interactions/receiving-and-responding#responding-to-an-interaction)

Luckily, this is just a one-liner. We'll set the response to just send a message back "echo"
```python
...
  return { "type": 4, "data": { "content": "echo" } }
```

# Conclusion

There you have it, the minimum viable Discord bot. This is not a complete solution yet, but hopefully this spelled out guide helps you see the power of Discord bots without bogging you down with too much information.