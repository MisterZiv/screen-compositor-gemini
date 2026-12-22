# Screen Compositor for Gemini CLI

Puts your own screen recording on the green phone, tablet, laptop or TV screen in a video you filmed. The screen is tracked in every frame and the green is keyed out; your recording is only warped and lit to match the shot. Nothing is generated.

This extension connects Gemini CLI to the Screen Compositor MCP server at `https://screencompositor.app/api/mcp` and adds a short context file so Gemini states the price and waits for your yes before it spends credit.

## Install

```bash
gemini extensions install https://github.com/MisterZiv/screen-compositor-gemini
```

## Sign in

Start Gemini CLI, then run:

```
/mcp auth screen-compositor
```

A browser opens on screencompositor.app. Sign in to your Screen Compositor account (or open one) and approve the connection. No key to paste.

You can use an API key instead of signing in. Make a key in the dashboard at https://screencompositor.app/app, then add the server yourself:

```bash
gemini mcp add --transport http --header "Authorization: Bearer <your key>" screen-compositor https://screencompositor.app/api/mcp
```

## What you can ask

- "Show me the sample shots."
- "What would a 12-second shot cost?"
- "Put recording.mp4 on the phone in shot.mp4."

Tools: `list_samples`, `get_price`, `get_balance`, `create_upload`, `start_job`, `get_job`, `wait_for_job`, `send_feedback`.

## Price

$0.10 per started second of finished video, from credit in your Screen Compositor account; $0.12 per second with the ProRes master. Failed jobs cost nothing. `start_job` is the only tool that spends credit. A new account starts with $1.50 of credit, enough for one sample shot.

## Limits

Shots up to 60 seconds, one screen per frame. Download links last one hour; uploads and results are deleted after 7 days. When last measured, the sample shots took 1.5 to 6.5 minutes to finish.

## Links

- Docs: https://screencompositor.app/docs
- Full text for assistants: https://screencompositor.app/llms-full.txt
- Support: ziv@meiriconsulting.com, https://screencompositor.app/support
- Terms: https://screencompositor.app/terms · Privacy: https://screencompositor.app/privacy

The MIT licence covers the files in this repository only (the extension's configuration and text). The Screen Compositor service is run by Meiri Consulting LLC under its own terms.
