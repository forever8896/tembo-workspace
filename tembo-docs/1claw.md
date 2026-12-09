# 1Claw

> Let agents call GitHub, Stripe and other APIs with credentials that never enter the sandbox.

## Features

* Agents use API credentials without receiving them: 1Claw adds the credential to each request, and the response comes back with it scrubbed
* Per-agent limits on hosts, paths and methods, checked before any credential is used
* Every call recorded in an audit log, under the agent that made it
* Revoke an agent in one step; its credentials never need rotating, because it never had them
* Build-time secrets with `1claw env run --`, injected into one process instead of the whole sandbox

## Installation

**1. Store the credential and create an agent in 1Claw**

In the [1Claw dashboard](https://1claw.co), store the credential (for example a GitHub token) in a vault, create an agent with **Execution Intents** enabled, and give it a binding that says which host, paths and methods it may use. Copy the agent's key (`ocv_…`).

**2. Add 1Claw as a custom MCP server**

Go to **Settings > Integrations**, click **Install** on the **Custom MCP** card, choose **Remote**, and enter:

| Field   | Value                                  |
| ------- | -------------------------------------- |
| Name    | `1claw`                                |
| URL     | `https://mcp.1claw.co/mcp`             |
| Headers | `Authorization: Bearer <agent key>`    |
|         | `X-1Claw-Toolsets: execute`            |

Or as JSON:

```json
{
  "mcpServers": {
    "1claw": {
      "type": "http",
      "url": "https://mcp.1claw.co/mcp",
      "headers": {
        "Authorization": "Bearer ocv_...",
        "X-1Claw-Toolsets": "execute"
      }
    }
  }
}
```

`X-1Claw-Toolsets: execute` limits the server to its brokered-call tools.

**3. Start a new session**

The agent now sees the bindings you gave it and calls them by name. Nothing else changes in your sandbox.

## Usage

Ask the agent to work with the API as usual:

```text
Open a pull request on acme/api that bumps the version to 2.4.0.
```

The agent calls the `github` binding with a method and a path. 1Claw checks them against the binding, adds the token, makes the request and returns the response. A request outside the binding (another repository, a `DELETE`, another host) is refused by 1Claw before the credential is used.

### Build-time secrets

For values a build or test needs, such as a database URL, add `ONECLAW_AGENT_API_KEY` in **Settings > Sandbox** and run commands with:

```bash
npx @1claw/cli env run -e development -- npm test
```

The values are given to that one process, not written to the sandbox environment.

## Optional settings

| Variable           | Purpose                                         |
| ------------------ | ----------------------------------------------- |
| `ONECLAW_API_URL`  | Your 1Claw API URL, if you self-host 1Claw      |
