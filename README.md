# Solvecha MCP server: a captcha solver for AI agents

A remote [MCP](https://modelcontextprotocol.io) server that solves captcha pictures. Your agent sends a screenshot of the challenge and gets back which tiles to click, which text to type or how far to drag the slider. There is nothing to install.

```text
https://api.solvecha.com/mcp
```

Transport: Streamable HTTP. Login: your API key in the header `Authorization: Bearer YOUR_API_KEY`.

[Get a free API key](https://solvecha.com/register?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp) · [MCP guide](https://solvecha.com/docs/mcp-server?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp) · [Pricing](https://solvecha.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp)

## What it does, and what it does not do

| Captcha | Answer you get |
|---|---|
| reCAPTCHA v2 image challenge (3x3, 4x4 and single 1x1 tiles) | The tiles to click |
| Text captcha (distorted letters and digits) | The text |
| GeeTest slider | How far to drag, in percent of the background width |
| FunCAPTCHA (Arkose Labs) tile and match puzzles | The tiles to pick |

- **Picture answers only.** The server never returns a token such as `g-recaptcha-response`. Your agent needs a browser in which it can take screenshots, click and type.
- **Not supported:** hCaptcha, Cloudflare Turnstile and reCAPTCHA v3.
- **Legitimate use only,** for example accessibility, tests of your own sites, and places where you have permission. See the [Acceptable Use Policy](https://solvecha.com/legal/acceptable-use?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp).

## Install with one prompt

Put your key into the environment variable `SOLVECHA_API_KEY`, then paste this into your coding agent:

```text
Add the remote MCP server "solvecha" to this MCP client.
URL: https://api.solvecha.com/mcp (Streamable HTTP, nothing to install).
Send the header "Authorization: Bearer <key>". Read the key from the environment
variable SOLVECHA_API_KEY. Do not print the key and do not write it into a file
that is under version control.
The config for each client is in https://github.com/Solvecha/solvecha-mcp#manual-setup
If the variable is empty, stop and ask me to set it.
Then list the tools of the server (there are 6) and call get_account_status,
which is free. Tell me the plan and the solves left today.
```

Many clients load a new MCP server only after a restart.

## Manual setup

Replace `YOUR_API_KEY` with your key, or set `SOLVECHA_API_KEY` in the environment where the client starts. Never commit a key.

### Claude Code

```bash
claude mcp add --transport http solvecha https://api.solvecha.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

Or for a whole project, in `.mcp.json`:

```json
{
  "mcpServers": {
    "solvecha": {
      "type": "http",
      "url": "https://api.solvecha.com/mcp",
      "headers": { "Authorization": "Bearer ${SOLVECHA_API_KEY}" }
    }
  }
}
```

### Claude Desktop

In `claude_desktop_config.json` (Settings, Developer, Edit Config). The entry runs [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), a small local bridge, and needs Node.js. The space sits inside the `env` value on purpose, because Windows does not escape spaces in `args`.

```json
{
  "mcpServers": {
    "solvecha": {
      "command": "npx",
      "args": ["mcp-remote", "https://api.solvecha.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "solvecha": {
      "url": "https://api.solvecha.com/mcp",
      "headers": { "Authorization": "Bearer ${env:SOLVECHA_API_KEY}" }
    }
  }
}
```

### Codex

```bash
codex mcp add solvecha --url https://api.solvecha.com/mcp \
  --bearer-token-env-var SOLVECHA_API_KEY
```

### VS Code

In `.vscode/mcp.json`. VS Code asks for the key once:

```json
{
  "inputs": [
    { "type": "promptString", "id": "solvecha-key", "description": "Solvecha API key", "password": true }
  ],
  "servers": {
    "solvecha": {
      "type": "http",
      "url": "https://api.solvecha.com/mcp",
      "headers": { "Authorization": "Bearer ${input:solvecha-key}" }
    }
  }
}
```

### Windsurf

In `mcp_config.json`. Open it with the Cascade action "Open MCP config file":

```json
{
  "mcpServers": {
    "solvecha": {
      "serverUrl": "https://api.solvecha.com/mcp",
      "headers": { "Authorization": "Bearer ${env:SOLVECHA_API_KEY}" }
    }
  }
}
```

OpenClaw, Hermes Agent and other clients: see the [MCP guide](https://solvecha.com/docs/mcp-server?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp).

### Check the connection

```bash
npx @modelcontextprotocol/inspector --cli https://api.solvecha.com/mcp --transport http \
  --header "Authorization: Bearer YOUR_API_KEY" --method tools/list
```

The list of tools also loads without a valid key. Call `get_account_status` to check the key.

## Tools

| Tool | What it does | Input |
|---|---|---|
| `solve_recaptcha_grid` | Returns the tiles to click in a reCAPTCHA v2 image challenge | `task` (the instruction text), `grid` (`3x3`, `4x4` or `1x1`), `images` |
| `solve_text_captcha` | Reads distorted letters and digits, case-sensitive | `image` |
| `solve_geetest_slider` | Returns how far to drag a GeeTest slider | `images` (the background, then the puzzle piece) |
| `solve_funcaptcha` | Returns the tiles to pick in a FunCAPTCHA puzzle | `task`, `image`, `mode` (`tile` or `match`) |
| `get_account_status` | Shows plan, solves left today, balance and time to the daily reset. Free | none |
| `report_result` | Tells Solvecha whether the site accepted a reCAPTCHA answer. Free and optional | `job_id`, `verdict` (`accepted` or `rejected`), `grid` |

Pictures are base64 or `https` URLs, up to 2 MB per picture and 3 MB per call. Base64 goes through the model and costs tokens, so send a small picture of only the challenge, or a URL.

## Try it

Paste this into your agent after the setup. It uses one solve.

```text
Use the solvecha tools. First call get_account_status. Then solve the text captcha at
https://solvecha.com/site/static/sample-text-captcha-2.png and tell me the text.
```

![Sample text captcha](https://solvecha.com/site/static/sample-text-captcha-2.png)

This is a real run in Claude Code (24 December 2026, shortened). It took about 10 seconds in total:

```text
> get_account_status {}
  {"status": "Active", ...}
> solve_text_captcha {"image": "https://solvecha.com/site/static/sample-text-captcha-2.png"}
  {"text": "K4gRd", ...}

The captcha text is K4gRd.
```

## Price and free tier

- Free: 100 successful solves a day after you confirm your e-mail address (20 a day before that). No card.
- Then $0.10 per 1,000 successful solves, without VAT. Failed solves cost nothing.
- The MCP server uses the same key, limits and balance as the [REST API](https://solvecha.com/docs?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp).

## Privacy

- The server gets the pictures and the text that your agent puts into the tool call. It does not see the page, your cookies or your browser.
- The recognition engine deletes pictures after 7 days and request records after 30 days. Some reviewed samples are kept longer to check and improve the models.
- Do not send screenshots with personal data. Crop them to the challenge.
- Details: [Privacy Policy](https://solvecha.com/legal/privacy?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp).

## Questions

**Is the server code in this repository?** No. The server is hosted by Solvecha. This repository has the setup, the tool list and the server description (`server.json`). The entry in the official MCP Registry is `com.solvecha/solvecha`.

**Does it click for the agent?** No. It returns the answer, and the agent clicks in its own browser. The [browser extension](https://solvecha.com/extension?utm_source=github&utm_medium=readme&utm_campaign=solvecha-mcp) solves and clicks reCAPTCHA v2 image challenges without tool calls.

**What happens when the free solves are used up?** The tool returns an error text that tells the agent not to retry and to tell you the next step.

**Is there a skill or a Python package?** Yes, in [solvecha-skills](https://github.com/Solvecha/solvecha-skills): an agent skill for Claude Code, OpenClaw and Hermes Agent, and Python tools for LangChain, CrewAI, LlamaIndex, OpenAI Agents and Browser Use.

Something does not work? [Open an issue](https://github.com/Solvecha/solvecha-mcp/issues), without your API key.

MIT licensed. Solvecha is not affiliated with Google, GeeTest, Arkose Labs or the MCP clients named here.
