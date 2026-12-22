# Plainly's Official MCP Servers

Plainly has two official remote MCP servers. They let AI assistants such as Claude, ChatGPT, Copilot, or any other client that supports remote MCP servers work with Plainly on your behalf.

| Server | Use it to | Website |
| --- | --- | --- |
| [Plainly Videos](#plainly-videos) | Browse your After Effects projects and templates, and render videos from them | [mcp.plainlyvideos.com](https://mcp.plainlyvideos.com) |
| [Plainly Flows](#plainly-flows) | Run your organization's automated creative workflows and get their deliverables | [mcp.eu.plainlyflows.com](https://mcp.eu.plainlyflows.com) |

There is nothing to install and no API key to manage. Add the server to your AI tool and sign in with your account.

> [!IMPORTANT]
> The local `@plainly-videos/mcp-server` npm package that used to live here is deprecated. See [Legacy MCP server](#legacy-mcp-server).

## Plainly Videos

[Plainly Videos](https://plainlyvideos.com) is a video automation platform that renders Adobe After Effects templates in the cloud. With its MCP server, your assistant can find a template, fill in its parameters, submit one render or a whole batch, and give you the output links once they are done.

Ask your assistant, for example:

- *"Find a template for a product promo and show me what parameters it needs"*
- *"Render the promo template with the headline 'Summer sale' and the color #87CEEB"*
- *"Render a video for every row in this CSV file"*
- *"Are my renders done? Give me the links"*

### Tools

| Tool | What it does |
| --- | --- |
| `get-current-user` | Returns your user and the organizations you belong to |
| `list-projects` | Lists and searches projects, with a preview of their templates |
| `get-template-details` | Returns a template and the parameters it takes |
| `render-video` | Checks the parameters and submits a render |
| `get-render-details` | Returns the state of a render, with its output link or error |
| `list-renders` | Lists renders, for example of a project, template or batch |
| `batch-render-videos` | Checks the data and submits a batch, with a render per row and template |
| `get-batch-details` | Returns a batch, with its project, templates and total renders |

### Setup

You need a [Plainly Videos account](https://app.plainlyvideos.com). The server URL is:

```text
https://mcp.plainlyvideos.com/mcp
```

**Claude:** [add Plainly Videos to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plainly%20Videos&connectorUrl=https%3A%2F%2Fmcp.plainlyvideos.com%2Fmcp), click **Add**, then **Connect**, and sign in.

**ChatGPT** (web, with a Business, Enterprise or Edu plan):

1. Open [Plugins](https://chatgpt.com/plugins), click **+** and choose **Add custom MCP server**.
2. Enter `Plainly Videos` as the name, paste `https://mcp.plainlyvideos.com/mcp` under **Connection** and choose **OAuth**.
3. Confirm the warning, click **Create as a plugin** and sign in when asked.
4. Install it, then type `@` in a new chat and pick **Plainly Videos**.

**Claude Code:** run the command below, then run `/mcp` in Claude Code, select **plainly-videos** and choose **Authenticate**.

```bash
claude mcp add --transport http plainly-videos https://mcp.plainlyvideos.com/mcp
```

**VS Code:** run `MCP: Open User Configuration` from the Command Palette, add the server, then start it and sign in.

```json
{
  "servers": {
    "plainly-videos": {
      "type": "http",
      "url": "https://mcp.plainlyvideos.com/mcp"
    }
  }
}
```

For other tools, see [Other clients](#other-clients).

## Plainly Flows

Plainly Flows runs automated creative workflows for organizations. With its MCP server, your assistant can find a workflow you can run, collect and check its inputs, start it, and bring back the deliverables.

Ask your assistant, for example:

- *"Which workflows can I run?"*
- *"Run the product video workflow for these three products"*
- *"Find our logo in the asset library and use it as the input"*
- *"Is my submission done? Show me the results"*

### Tools

| Tool | What it does |
| --- | --- |
| `get-current-user` | Returns your user, your organizations, and your role and permissions in each |
| `list-workflow-interfaces` | Lists the workflows you can run and the interfaces they offer |
| `get-workflow-interface` | Returns what a workflow does and the input fields it accepts |
| `search-assets` | Finds files in your organization's asset library to use as inputs |
| `validate-submission` | Checks the inputs without starting anything |
| `run-submission` | Starts a workflow with the given inputs |
| `get-submission` | Returns the status, runs and deliverables of a submission |

The tools you can use depend on your permissions in the organization.

### Setup

You need a Plainly Flows account. The server URL is:

```text
https://mcp.eu.plainlyflows.com/mcp
```

**Claude:** [add Plainly Flows to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Plainly%20Flows&connectorUrl=https%3A%2F%2Fmcp.eu.plainlyflows.com%2Fmcp), click **Add**, then **Connect**, and sign in.

**ChatGPT** (web, with a Business, Enterprise or Edu plan):

1. Open [Plugins](https://chatgpt.com/plugins), click **+** and choose **Add custom MCP server**.
2. Enter `Plainly Flows` as the name, paste `https://mcp.eu.plainlyflows.com/mcp` under **Connection** and choose **OAuth**.
3. Confirm the warning, click **Create as a plugin** and sign in when asked.
4. Install it, then type `@` in a new chat and pick **Plainly Flows**.

**Claude Code:** run the command below, then run `/mcp` in Claude Code, select **plainly-flows** and choose **Authenticate**.

```bash
claude mcp add --transport http plainly-flows https://mcp.eu.plainlyflows.com/mcp
```

**VS Code:** run `MCP: Open User Configuration` from the Command Palette, add the server, then start it and sign in.

```json
{
  "servers": {
    "plainly-flows": {
      "type": "http",
      "url": "https://mcp.eu.plainlyflows.com/mcp"
    }
  }
}
```

For other tools, see [Other clients](#other-clients).

## Other clients

Any other tool that supports remote MCP servers over HTTP with OAuth sign-in can connect too. Add the server URL as a remote (HTTP) MCP server and sign in when asked.

## Team and Enterprise plans

On Claude Team and Enterprise plans, an owner has to add the connector for the organization first. In a ChatGPT workspace, an admin or owner might need to add the server first.

## Resources

- [Plainly Videos MCP documentation](https://help.plainlyvideos.com/docs/mcp-server)
- [Plainly Videos help center](https://help.plainlyvideos.com/)

## Legacy MCP server

The local MCP server, published on npm as [`@plainly-videos/mcp-server`](https://www.npmjs.com/package/@plainly-videos/mcp-server), is deprecated and will be retired. Use the remote [Plainly Videos](#plainly-videos) server instead.

Its code and documentation are on the [`v1` branch](https://github.com/plainly-videos/mcp-server/tree/v1).
