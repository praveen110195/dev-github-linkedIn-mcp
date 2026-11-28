# GitHub + LinkedIn Account MCP

Ask questions about a GitHub account and an authorized LinkedIn profile from an AI app that supports MCP. The server is read-only: it does not change accounts, send messages, or create content.

> **Quick reality check:** editing Claude Desktop's config runs the MCP server on *your computer*. It does not publish it to the internet. To share a server globally, deploy its HTTP endpoint to a hosting provider and protect it with authentication.

## What is MCP?

The **Model Context Protocol (MCP)** is a standard way for AI apps (MCP clients) to call tools provided by another program (an MCP server). This project gives the AI app a small set of tools for looking up account information. Your API keys stay in the server's environment; do not paste them into chats.

## What it can do

| Tool | Purpose |
| --- | --- |
| `github_account` | Read the configured user's public profile and up to 10 recently updated public repositories. |
| `github_search` | Search GitHub repositories, code, issues/pull requests, or users. |
| `linkedin_account` | Read basic information for the authorized LinkedIn member, when you configure LinkedIn OAuth. |
| `ask_about_accounts` | Ask a natural-language question about the available GitHub and LinkedIn account context using your configured model. |

### LinkedIn limitations

LinkedIn does **not** offer a general public API for searching arbitrary members or reading everything on a profile. This server does not scrape LinkedIn or bypass its access controls. Without a LinkedIn access token, it can show the configured profile URL but cannot read profile details. With an approved LinkedIn app and an authorized OpenID Connect access token, it can call LinkedIn's `/v2/userinfo` endpoint for the signed-in member's basic profile. App approval, scopes, and token issuance are controlled by LinkedIn.

## Requirements

- Node.js 20 or newer and npm
- An OpenAI API key or a key for an OpenAI-compatible API provider
- (Optional) A GitHub token for higher API limits and code search
- (Optional) An approved LinkedIn app and OAuth access token for basic member details

## 1. Install and configure

Open Terminal in this project folder:

```bash
npm install
cp .env.example .env
```

Edit `.env` and set your model provider's key. The default model is `gpt-5.6-luna`, as requested. If your provider does not expose that exact model name or an OpenAI-compatible Chat Completions endpoint, set `OPENAI_MODEL` and (if needed) `OPENAI_BASE_URL` to values supported by your provider.

Keep `.env` private. It is ignored by Git; never commit or share it.

Optional credentials:

- `GITHUB_TOKEN`: use a fine-grained token with no write permissions. A token helps with GitHub API limits; GitHub code search generally requires authentication.
- `LINKEDIN_ACCESS_TOKEN`: a token issued to your LinkedIn app for the signed-in member. This token expires; renew it through your authorized LinkedIn OAuth flow.

## 2. Build and run locally

```bash
npm run build
npm start
```

The default transport is **stdio**, which is what Claude Desktop's local server configuration uses. The server stays running in the terminal.

- **Stop:** press `Ctrl+C` in that terminal.
- **Start again:** run `npm start`.
- For development without building each time, run `npm run dev`; stop it with `Ctrl+C` too.

## 3. Connect Claude Desktop on this computer

Build the project first (`npm run build`). Find the absolute paths for Node.js and this project:

```bash
which node
pwd
```

Open Claude Desktop's config file:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

Create the file if it does not exist. Add the following under `mcpServers`, replacing the example paths and key. Preserve any other server entries already in the file:

```json
{
  "mcpServers": {
    "github-linkedin-account": {
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/to/Custom-MCP/dist/index.js"],
      "env": {
        "GITHUB_USERNAME": "GITHUB-USERNAME",
        "LINKEDIN_PROFILE_URL": "https://www.linkedin.com/in/github-username/",
        "OPENAI_API_KEY": "YOUR_OPENAI_API_KEY",
        "OPENAI_MODEL": "gpt-5.6-luna"
      }
    }
  }
}
```

Add optional `GITHUB_TOKEN`, `LINKEDIN_ACCESS_TOKEN`, or `OPENAI_BASE_URL` to the `env` object only if you use them. The config file contains secrets, so keep it on your computer and do not upload it.

**Restart Claude Desktop** (fully quit it, then open it again) to load the config. In a new conversation, ask Claude to use the GitHub + LinkedIn account tools. If it does not connect, check that both paths are absolute, the JSON is valid, `npm run build` succeeded, and the Claude Desktop logs show no startup error.

## 4. Deploy for remote access

To let another MCP client reach the server over the internet, deploy the **HTTP** transport. Example using Render:

1. Push this project to a private GitHub repository. Do not include `.env`, access tokens, or API keys.
2. In Render, choose **New → Web Service** and connect the repository.
3. Use these settings:
   - Runtime: **Node**
   - Build command: `npm ci && npm run build`
   - Start command: `npm start`
4. Add these environment variables in the hosting dashboard (never in source code):
   - `MCP_TRANSPORT` = `http`
   - `MCP_HTTP_BEARER_TOKEN` = a unique random secret of at least 24 characters
   - `GITHUB_USERNAME` = `GITHUB_USERNAME`
   - `LINKEDIN_PROFILE_URL` = `https://www.linkedin.com/in/githube-username/`
   - `OPENAI_API_KEY` = your provider key
   - `OPENAI_MODEL` = `gpt-5.6-luna`
   - Optional: `OPENAI_BASE_URL`, `GITHUB_TOKEN`, and `LINKEDIN_ACCESS_TOKEN`
5. Deploy. The MCP URL will be `https://YOUR-SERVICE.onrender.com/mcp`; the health check is `https://YOUR-SERVICE.onrender.com/health`.
6. Configure a remote MCP client to connect to that URL and send `Authorization: Bearer YOUR_MCP_HTTP_BEARER_TOKEN`. For Claude, use its **remote connector** option if available in your version, and confirm it can provide the required bearer header. Claude Desktop's JSON `mcpServers` config shown above is for a **local stdio process**, not a hosted server. If your Claude client cannot send this bearer token, put the service behind an OAuth-capable MCP gateway/proxy rather than removing authentication.

### Check a deployment

The health endpoint is public and returns only `{"status":"ok"}`. The MCP endpoint requires the bearer token:

```bash
curl https://YOUR-SERVICE.onrender.com/health
curl -i -H "Authorization: Bearer YOUR_MCP_HTTP_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-check","version":"1.0.0"}}}' \
  https://YOUR-SERVICE.onrender.com/mcp
```

## Important security notes before sharing

- Anyone who has the shared bearer token can use the tools and may incur costs on your model-provider account. Rotate the token immediately if it is exposed.
- The HTTP mode refuses to start without a sufficiently long `MCP_HTTP_BEARER_TOKEN`; do not remove this check for a public deployment.
- The example uses one shared token, not per-user accounts, quotas, or OAuth. For a truly public service, add an OAuth-capable MCP gateway, per-user authorization, rate limits, and usage monitoring before inviting general users.
- Use read-only, least-privilege GitHub credentials. Never expose a GitHub write token, LinkedIn token, or model key in a public repository or client-side code.
- The model receives the public GitHub profile/repository context and, if configured, the authorized LinkedIn basic profile. Do not use this setup for private account data unless you have explicitly reviewed the provider and data-handling requirements.

## Environment variables

| Variable | Required | Default / purpose |
| --- | --- | --- |
| `GITHUB_USERNAME` | No | `GITHUB_USERNAME` |
| `LINKEDIN_PROFILE_URL` | No | The profile URL shown above |
| `OPENAI_API_KEY` | For `ask_about_accounts` | OpenAI-compatible API key |
| `OPENAI_MODEL` | No | `gpt-5.6-luna` |
| `OPENAI_BASE_URL` | No | `https://api.openai.com/v1` |
| `GITHUB_TOKEN` | No | Optional GitHub token |
| `LINKEDIN_ACCESS_TOKEN` | No | Authorized LinkedIn OpenID Connect token |
| `MCP_TRANSPORT` | No | `stdio` locally; set to `http` for deployment |
| `MCP_HTTP_BEARER_TOKEN` | For HTTP | Required bearer secret, at least 24 characters |
| `PORT` | No | `3000` for HTTP |

## Troubleshooting

- **Claude cannot find the server:** restart Claude Desktop after editing its config; verify the executable and `dist/index.js` paths; run `npm run build` again.
- **Model request fails:** check the key, model name, and provider base URL. The chosen provider must support an OpenAI-compatible `/chat/completions` endpoint.
- **GitHub returns a rate limit or authorization error:** configure `GITHUB_TOKEN`; code search needs an authenticated token.
- **LinkedIn data is unavailable:** verify LinkedIn app approval, OAuth scopes, token validity, and that the token belongs to the intended signed-in member. This is not a LinkedIn-wide search tool.
- **Remote MCP returns 401:** send the exact `Authorization: Bearer ...` header configured on the host.

## Project commands

```bash
npm run build   # Compile TypeScript into dist/
npm start       # Start the configured MCP transport
npm run dev     # Run TypeScript directly for local development
```
