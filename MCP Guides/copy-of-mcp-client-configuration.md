---
title: MCP Client Configuration
excerpt: >-
  This guide provides the step-by-step instructions for connecting the Test Customer 1
  MCP server to Claude (Chat, Cowork, and Code), Visual Studio Code, n8n, and
  ChatGPT — including authentication setup, server configuration, and
  validation.
deprecated: false
hidden: false
metadata:
  robots: index
next:
  pages:
    - slug: assessment-tools
      title: Assessment Tools
      type: basic
category:
  uri: MCP Guides
---
## Overview

The **Model Context Protocol (MCP)** is an open standard that allows AI clients to connect to external data sources and tools. Test Customer 1 exposes its **Assessment** and **AppSecOps** capabilities as MCP servers, enabling users to query cloud assessment data, manage workloads, analyze frameworks, and investigate policy violations — all from within their preferred AI client using plain language.

This guide covers configuration for the following clients:

* **Claude Chat / Cowork / Code** (Claude Desktop, desktop automation tool, and CLI-based coding assistant)
* **Visual Studio Code** (via the native MCP extension)
* **n8n** (open-source workflow automation platform — for automated, scheduled workflows)
* **ChatGPT** (via a local Node.js proxy and ngrok tunnel to support custom API header injection)

<Callout icon="📘" theme="info">
  **Note:** **MCP availability** — By default, MCP is disabled. It is enabled on a per-account basis by your Account Administrator. Once enabled, users can integrate Test Customer 1 MCP servers with any supported client. The MCP server and its data are not exposed to any LLM unless the user explicitly integrates with an MCP client — at which point the data is available to the LLM selected by the user for reasoning. 
</Callout>

<br />

## MCP Server Specifications

The following parameters apply across all client configurations. Replace `{environment}` in all URLs with the subdomain for your Test Customer 1 deployment — for example, `https://appsecops.corestack.io/mcp`. Your administrator can confirm the correct subdomain for your account.

| Parameter         | Value                                          |
| ----------------- | ---------------------------------------------- |
| **Name**          | assessment-mcp / appsecops-mcp                 |
| **Type**          | HTTP                                           |
| **Base URL**      | `https://{environment}.corestack.io/mcp`       |
| **Auth Header 1** | `X-API-Access-Key: <Test Customer 1 API-Access-Key>` |
| **Auth Header 2** | `X-API-Secret-Key: <Test Customer 1 API-Secret-Key>` |

<br />

## Generating API Access Keys

API access keys are required to authenticate with the Test Customer 1 MCP server. Only users with the **Account Administrator** role can generate these keys.

#### Step 1: Navigate to Identity and Access Management

In Test Customer 1, navigate to **Identity and Access Management > Users**. Locate your username in the user list.

#### Step 2: Generate the key

In the user configuration panel next to your username, click **Generate Key**. Test Customer 1 sends an email containing your `X-API-Access-Key` and `X-API-Secret-Key` credentials.

#### Step 3: Share credentials securely

These credentials can be shared with other users who need to integrate Test Customer 1 MCP servers with their clients. Store and share them securely — do not include them in public repositories or unencrypted messages.

<Callout icon="📘" theme="info">
  **Note:** If you do not have Account Administrator access, contact your Test Customer 1 administrator to request API credentials.
</Callout>

## Configuring Claude

### Prerequisites

#### Node.js and npx

Node.js v18 or later version is required for configuring Claude. If not already installed, download it from [https://nodejs.org](https://nodejs.org) (LTS version recommended). After installation, verify both tools are available:

```bash Code
node --version
npx --version
```

Both commands should return a version number.

#### mcp-remote package

The `mcp-remote` package acts as a bridge between the Claude desktop application and the Test Customer 1 MCP server. Install it globally using the following command:

```bash Code
npm install -g mcp-remote
```

Verify the installation using the following command:

```bash Code
npm list -g mcp-remote
```

You should see the `mcp-remote` version listed in the output.

### Claude Chat/Cowork/Code

Both applications use the same `claude_desktop_config.json` file and the same `mcp-remote` setup. Once configured, Claude Cowork can additionally save MCP outputs — such as reports and spreadsheets — directly to your desktop using plain-language instructions.

#### Step 1: Locate the configuration file

Open the configuration file at the path for your operating system.

**macOS:**

```Text Code
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows:**

```Text Code
%APPDATA%\Claude\claude_desktop_config.json
```

<Callout icon="📘" theme="info">
  **Tip:** You can also access this file directly from the application by going to **Settings → Developer → Edit Config**.
</Callout>

#### Step 2: Add the MCP server configuration

Add the following code to your configuration file. Replace `{environment}` with your Test Customer 1 environment subdomain and the placeholder keys with your actual credentials.

**macOS / Linux:**

```json
{
  "mcpServers": {
    "corestack-assessment-server": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@latest",
        "https://{environment}.corestack.io/mcp/assessment/",
        "--header",
        "X-API-Access-Key: <YOUR_ACCESS_KEY>",
        "--header",
        "X-API-Secret-Key: <YOUR_SECRET_KEY>"
      ]
    }
  }
}
```

**Windows:**

```json
{
  "mcpServers": {
    "corestack-assessment-server": {
      "command": "cmd.exe",
      "args": [
        "/C", "npx", "-y", "mcp-remote@latest",
        "https://{environment}.corestack.io/mcp/assessment/",
        "--header", "X-API-Access-Key: <YOUR_ACCESS_KEY>",
        "--header", "X-API-Secret-Key: <YOUR_SECRET_KEY>"
      ]
    }
  }
}
```

#### Step 3: Restart the application

Close and reopen Claude Chat or Claude Cowork for the configuration changes to take effect.

#### Step 4: Verify the connection

In a conversation, type:

```Text Code
Connect to Test Customer 1
```

On success, Claude will authenticate and display your Master Account, Tenant, and available accounts.

### Claude Code (CLI)

Claude Code uses the `claude mcp add-json` CLI command to register MCP servers directly — no configuration file needs to be edited manually.

**Prerequisites:** Ensure that Node.js 18+ and Claude Code are installed (`npm install -g @anthropic-ai/claude-code`).

#### Step 1: Register the Test Customer 1 MCP server

Run the following command in your terminal, replacing `{environment}` with your Test Customer 1 environment subdomain and the placeholder keys with your actual credentials:

```bash Code
claude mcp add-json corestack-assessment '{
  "type": "http",
  "url": "https://{environment}.corestack.io/mcp/assessment",
  "headers": {
    "X-API-Access-Key": "<YOUR_ACCESS_KEY>",
    "X-API-Secret-Key": "<YOUR_SECRET_KEY>"
  }
}'
```

<Callout icon="📘" theme="info">
  **WARNING:** **Do not commit real API keys** — Never share or commit real API keys to version control. For team deployments, use environment variable references and inject keys at runtime.
</Callout>

#### Step 2: Choose a scope

Append one of the following flags to control where the configuration is stored:

| Flag              | Scope                  | When to use                                           |
| ----------------- | ---------------------- | ----------------------------------------------------- |
| _(no flag)_       | Local (default)        | Available only to you in the current project folder.  |
| `--scope user`    | Global (your account)  | Available to you across all projects on this machine. |
| `--scope project` | Shared via `.mcp.json` | Committed to the repo — shared with your entire team. |

<Callout icon="📘" theme="info">
  **Note:** **Team-wide setup** — For team-wide use, run with `--scope project`. This creates or updates a `.mcp.json` file in your project root. Commit this file to share the configuration with your team — but do not include real API keys in a committed file.
</Callout>

#### Step 3: Verify the connection

Use the following command to confirm the server was registered.

```bash Code
claude mcp list
```

You should see `corestack-assessment` listed with `type: http`. Then start a session and check MCP status:

```bash Code
claude
/mcp
```

The Test Customer 1 server should appear as connected.

#### Step 4: Query Test Customer 1

Once connected, use plain language inside a Claude Code session. Examples:

```Text Code
Check my Test Customer 1 connection status and tell me which tenant and master account I am connected to.
```
```
List all assessment definitions available in Test Customer 1 for my tenant.
```
```
Get the pillar-wise Well-Architected Framework scores for assessment run ID <your-run-id>.
```

#### Managing the connection

**Remove the server:**

```bash Code
claude mcp remove corestack-assessment
```

**Update the server** (remove and re-add with new keys):

```bash Code
claude mcp remove corestack-assessment
claude mcp add-json corestack-assessment '{...updated config...}'
```

<br />

## Configuring Visual Studio Code

VS Code supports MCP natively via the `.vscode/mcp.json` workspace file. No additional packages are required — VS Code communicates with the Test Customer 1 MCP server directly over HTTP.

#### Step 1: Create the configuration file

Create or edit `.vscode/mcp.json` in your workspace root, replacing `{environment}` with your Test Customer 1 environment subdomain:

```json
{
  "servers": {
    "assessment-mcp": {
      "type": "http",
      "url": "https://{environment}.corestack.io/mcp",
      "headers": {
        "X-API-Access-Key": "<Test Customer 1 API-Access-Key>",
        "X-API-Secret-Key": "<Test Customer 1 API-Secret-Key>"
      }
    }
  }
}
```

#### Step 2: Enable auto-discovery (optional)

To allow VS Code to automatically discover MCP servers, add the following to your VS Code user settings:

```json
"chat.mcp.discovery.enabled": true
```

#### Step 3: Restart VS Code

Close and reopen Visual Studio Code to apply the configuration changes.

#### Step 4: Validate the setup

In the VS Code chat interface, type:

```Text Code
List available tools.
```

The `assessment-mcp` or `appsecops-mcp` server should appear in the available tools list.

## Configuring n8n

### Prerequisites

#### n8n via Docker

n8n must be running via Docker with terminal access to the host. If you are setting up n8n for the first time, see **Configuring n8n** below for full container setup instructions.

<Callout icon="📘" theme="info">
  **Note:** This step is only needed if you're looking to test the n8n integration. If you already have n8n configured, feel free to skip ahead.
</Callout>

#### Test Customer 1 API Credentials

You will need a valid Test Customer 1 **Access Key ID** and **Secret Access Key** to authenticate with the Test Customer 1 MCP server. These are used when configuring the MCP credential and when passing the secret key via the Headers Override field in each MCP node. See [Generating API Access Keys](https://docs.corestack.io/v6.0/docs/copy-of-mcp-client-configuration#generating-api-access-keys) above if you have not yet generated these credentials.

#### OpenAI API Credential

n8n is an open-source workflow automation platform. By connecting it to the Test Customer 1 MCP server, you can build automated workflows that retrieve cloud assessment data, generate compliance summaries, and deliver formatted reports — all without manual intervention. This section walks you through a **sample workflow** to help you get started; the node configuration, tools, and AI prompt can all be adapted to build your own custom automation.

<Callout icon="📘" theme="info">
  **Note:** This section applies to **n8n running via Docker**, using the `n8n-nodes-mcp` community node (tested on n8n v2.12.3).
</Callout>

#### Step 1: Prepare the n8n container

To use community nodes as tools in AI Agent workflows, you must enable community package support in Docker. This requires recreating the n8n container.

<Callout icon="📘" theme="info">
  **Note:** All the steps below are for testing the Test Customer 1 MCP integration with n8n using a sample workflow. If you already have n8n set up, you can skip ahead and directly integrate by creating a credential in Step 3.
</Callout>

<Callout icon="❗️" theme="error">
  **WARNING:** **Back up your data first** — Before proceeding, confirm your workflow data is persisted to a volume by running: `docker inspect n8n --format='{{range .Mounts}}{{println .Source .Destination}}{{end}}'`.

  If no path is returned, add `-v ~/.n8n:/home/node/.n8n` to recreate the command below.
</Callout>

Stop and remove the existing container:

```bash Code
docker stop n8n && docker rm n8n
```

Recreate the container with community package support, replacing `<your-hostname>` with your actual hostname.

```bash Code
docker run --hostname=<your-hostname> \
  --user=node \
  --env=NODE_ENV=production \
  --env=N8N_RELEASE_TYPE=stable \
  --env=N8N_COMMUNITY_PACKAGES_ALLOW_TOOL_USAGE=true \
  --network=bridge \
  --workdir=/home/node \
  -p 5678:5678 \
  --restart=no \
  -d n8nio/n8n:latest
```

#### Step 2: Install the community node

In n8n, navigate to **Settings > Community Nodes** and click **Install**. Enter `n8n-nodes-mcp` and click **Install**. Restart n8n if prompted.

#### Step 3: Configure the MCP Credential

Save your Test Customer 1 API credentials as an MCP credential in n8n. This credential authenticates all MCP calls in your workflows.

Navigate to **Credentials > Add Credential**, search for **MCP Client HTTP API**, and select it. Fill in the fields as follows:

| Setting          | Value                                               |
| ---------------- | --------------------------------------------------- |
| **URL**          | `https://{environment}.corestack.io/mcp/assessment` |
| **Header Name**  | `X-API-Access-Key`                                  |
| **Header Value** | `<Your Test Customer 1 API Access Key>`                   |

Click **Save**.

<Callout icon="📘" theme="info">
  **Note** **Second header** — The `X-API-Secret-Key` cannot be stored in this credential. It is passed via the **Headers Override** field directly in each MCP node.
</Callout>

#### Step 4: Build the Sample Assessment Summary Workflow

This sample workflow retrieves assessment definitions from Test Customer 1 and formats them into a summary using an AI model.

<Callout icon="📘" theme="info">
  **Note:** **Sample workflow** — The steps below are provided as a sample to help you get started with n8n and Test Customer 1. The node configuration, tools called, and AI prompt can all be adapted to suit your own use case.
</Callout>

**Step 4a: Add a Manual Trigger node**

Create a new workflow and add a **Manual Trigger** node. No configuration is needed.

**Step 4b: Add a Connect to Test Customer 1 node**

Add an **MCP Client** node (community node) with these settings:

| Setting              | Value                                                                   |
| -------------------- | ----------------------------------------------------------------------- |
| **Operation**        | Execute Tool                                                            |
| **Tool Name**        | `connect_to_corestack`                                                  |
| **Headers Override** | `X-API-Access-Key=<Your Access Key> X-API-Secret-Key=<Your Secret Key>` |

**Step 4c: Add a List Assessment Definitions node**

Add a second **MCP Client** node with these settings:

| Setting              | Value                                                                   |
| -------------------- | ----------------------------------------------------------------------- |
| **Operation**        | Execute Tool                                                            |
| **Tool Name**        | `assessment_definition_list_and_retrieval`                              |
| **Tool Parameters**  | `{}`                                                                    |
| **Headers Override** | `X-API-Access-Key=<Your Access Key> X-API-Secret-Key=<Your Secret Key>` |

**Step 4d: Add an AI Format Summary node**

Add an **OpenAI** node (model: `gpt-4o-mini`) with the following prompt:

```Text Code
You are a cloud governance assistant. Below is raw assessment data from Test Customer 1.

Convert this into a clean HTML email body with:
1. A brief 2-line executive summary
2. An HTML table: Assessment Name | Status | Severity | Resource Count | Last Run
3. Short bullet-point recommendations

No markdown — pure HTML only.

Data: {{ JSON.stringify($json) }}
```

**Step 4e: Connect the nodes and run**

Connect: **Manual Trigger → Connect to Test Customer 1 → List Assessment Definitions → AI Format Summary**. Click **Execute Workflow** and inspect each node's output to confirm data flows correctly.

<Callout icon="👍" theme="okay">
  **Tip:** **Automate delivery** — Replace the **Manual Trigger** with a **Schedule Trigger** and add a **Send Email** node at the end to deliver reports automatically.
</Callout>

<br />

## Configuring ChatGPT

ChatGPT does not support passing custom HTTP headers directly through its MCP connector interface. This guide uses a lightweight Node.js proxy to inject your Test Customer 1 API credentials into every request, exposed to the internet via ngrok. The connection flow is: **ChatGPT** → **ngrok** (public HTTPS URL) → **Local Node.js Proxy** (injects API key headers) → **Test Customer 1 MCP Server** (`https://qa.corestack.io/mcp/assessment/`).

### Prerequisites

Before you begin, ensure you have the following:

* Node.js (v18 or later) installed on your machine
* ngrok installed with a free account and authtoken configured (see setup steps below)
* ChatGPT Business, Enterprise, or Edu plan (required for full MCP/Developer Mode support)
* Test Customer 1 API Credentials:
  * `X-API-Access-Key` — Your Test Customer 1 API access key
  * `X-API-Secret-Key` — Your Test Customer 1 API secret key

<Callout icon="📘" theme="info">
  **Note:** Contact your Test Customer 1 administrator to obtain valid API credentials.
</Callout>

#### Install Node.js

If Node.js is not already installed, download it from [https://nodejs.org](https://nodejs.org) (LTS version recommended). After installation, verify by running:

```bash Code
node --version
npx --version
```

Both commands should return a version number.

#### Install and Configure ngrok

ngrok creates a public HTTPS URL that tunnels traffic to your local proxy. Follow these steps to set it up:

1. Download ngrok from [https://ngrok.com/download](https://ngrok.com/download) and install it for your operating system.

   **Windows:** Download the ZIP, extract `ngrok.exe`, and add it to your PATH or run it from the extracted folder.

   **macOS:** Install via Homebrew:

   ```bash Code
   brew install ngrok
   ```

   _Alternatively, download the ZIP from the ngrok website, extract it, and move the binary to `/usr/local/bin/`._

2. Create a free ngrok account at [https://dashboard.ngrok.com/signup](https://dashboard.ngrok.com/signup) (you can sign up with Google or GitHub).

3. After signing in, go to [https://dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) to find your authtoken.

4. Copy the authtoken and run the following command in your terminal:

   ```bash Code
   ngrok config add-authtoken YOUR_AUTHTOKEN_HERE
   ```

5. Verify ngrok is installed correctly by running:

   ```bash Code
   ngrok version
   ```

   You should see the ngrok version number in the output.

<Callout icon="📘" theme="info">
  **Note:** Without a valid authtoken, ngrok will fail with error `ERR_NGROK_4018`. You must create an account and configure the authtoken before proceeding.
</Callout>

#### Step 1: Start the Test Customer 1 MCP Servers

Before ChatGPT can connect, the Test Customer 1 MCP server must be running. You can run either or both of the following servers depending on your needs.

#### Step 2: Create the Proxy Script

ChatGPT's MCP connector only supports OAuth or no authentication — it cannot send custom API key headers. To bridge this gap, we use a lightweight Node.js proxy that intercepts ChatGPT's requests and injects the required Test Customer 1 headers before forwarding them.

Create a file named `proxy.cjs` (the `.cjs` extension ensures Node.js treats it as CommonJS). Paste the following code:

**Windows:** Open Notepad, paste the code, and save as `proxy.cjs` (set "Save as type" to "All Files" to avoid `.txt` extension).

**macOS / Linux:** Open Terminal, navigate to your desired folder, and create the file with `nano proxy.cjs` or use any text editor. Paste the code and save.

```javascript
const http = require("http");
const https = require("https");
const ACCESS_KEY = "<YOUR_ACCESS_KEY>";
const SECRET_KEY = "<YOUR_SECRET_KEY>";
const server = http.createServer((req, res) => {
  let body = [];
  req.on("data", (chunk) => body.push(chunk));
  req.on("end", () => {
    const targetPath = "/mcp/assessment/";
    const headers = {};
    for (const [key, value] of Object.entries(req.headers)) {
      if (key === "host" || key === "connection") continue;
      headers[key] = value;
    }
    headers["host"] = "qa.corestack.io";
    headers["X-API-Access-Key"] = ACCESS_KEY;
    headers["X-API-Secret-Key"] = SECRET_KEY;
    const options = {
      hostname: "qa.corestack.io",
      port: 443, path: targetPath,
      method: req.method, headers: headers,
    };
    const proxy = https.request(options, (proxyRes) => {
      res.writeHead(proxyRes.statusCode, proxyRes.headers);
      proxyRes.on("data", (chunk) => {
        res.write(chunk);
        if (typeof res.flush === "function") res.flush();
      });
      proxyRes.on("end", () => res.end());
    });
    proxy.on("error", (e) => {
      res.writeHead(502);
      res.end("Proxy error: " + e.message);
    });
    if (body.length) proxy.write(Buffer.concat(body));
    proxy.end();
  });
});
server.listen(8000, () =>
  console.log("Proxy running on http://localhost:8000")
);
```

<Callout icon="📘" theme="info">
  **Note:** Replace `<YOUR_ACCESS_KEY>` and `<YOUR_SECRET_KEY>` with your actual Test Customer 1 API credentials.
</Callout>

#### Step 3: Run the Proxy

Open a terminal, navigate to the folder containing `proxy.cjs`, and run:

**Windows:** Open PowerShell or Command Prompt.

**macOS / Linux:** Open Terminal.app (or your preferred terminal).

```bash Code
node proxy.cjs
```

You should see:

```Text Code
Proxy running on http://localhost:8000
```

<Callout icon="👍" theme="okay">
  **Tip:** If you get an error "require is not defined in ES module scope", make sure the file is named `proxy.cjs` (not `proxy.js`). The `.cjs` extension is required if your folder has a `package.json` with `"type": "module"`.
</Callout>

#### Step 4: Start ngrok

Open a second terminal window (keep the proxy running in the first one) and run:

**Windows:** Open a new PowerShell or Command Prompt window.

**macOS / Linux:** Open a new Terminal.app tab or window (Cmd+T or Cmd+N).

```bash Code
ngrok http 8000
```

When ngrok starts successfully, you will see output similar to this:

```Text Code
ngrok (Ctrl+C to quit)
 
Session Status    online
Account           Your Name (Plan: Free)
Region            India (in)
Web Interface     http://127.0.0.1:4040
Forwarding        https://your-unique-id.ngrok-free.dev -> http://localhost:8000
```

**Important:** Copy the **Forwarding URL** (the `https://….ngrok-free.dev` address shown in the Forwarding line). This is your public MCP server URL that you will enter in ChatGPT. Each time you restart ngrok, this URL changes — always use the latest URL.

<Callout icon="📘" theme="info">
  **Note:** On the free ngrok plan, the forwarding URL changes every time you restart ngrok. If the URL changes, you must update the connector URL in ChatGPT **Settings → Apps → Test Customer 1 Assessment Server**.
</Callout>

#### Step 5: Enable Developer Mode in ChatGPT

1. Open ChatGPT at [[https://chat.openai.com](https://chat.openai.com)] ([https://chat.openai.com](https://chat.openai.com))
2. Click your profile icon → **Settings**
3. Navigate to the **Apps** tab
4. Click **Advanced settings** (or **Create app**)
5. Toggle on **Developer mode** (marked as "Elevated Risk")

<Callout icon="📘" theme="info">
  **Note:** Developer Mode disables memory for conversations that use custom connectors. This is a security measure by OpenAI.
</Callout>

#### Step 6: Create the Test Customer 1 MCP Connector

1. In the Apps settings page, click **Create app**

2. Fill in the following details:

   | Field              | Value                                                                                     |
   | ------------------ | ----------------------------------------------------------------------------------------- |
   | Connector Name     | Test Customer 1 Assessment Server                                                               |
   | Description        | Test Customer 1 MCP server for cloud assessments, frameworks, policies, and workload management |
   | **MCP Server URL** | `https://<YOUR_NGROK_URL>.ngrok-free.dev/mcp`                                             |
   | Authentication     | No Auth                                                                                   |

   **Important:** The MCP Server URL must end with `/mcp`. Use the exact Forwarding URL from your ngrok output and append `/mcp` to it. For example, if your ngrok Forwarding URL is `https://abc123.ngrok-free.dev`, then enter: `https://abc123.ngrok-free.dev/mcp`

3. Check the "I understand and want to continue" checkbox

4. Click **Create**

On success, you will see **Test Customer 1 Assessment Server** listed under **Enabled apps** with a **DEV** label.

#### Step 7: Verify the Connection

In a new ChatGPT conversation:

1. Click the "+" icon in the message composer
2. Select **More → Developer Mode**
3. Toggle on **Test Customer 1 Assessment Server**
4. Type `Check connection status`
5. Click **Confirm** when ChatGPT shows the tool call

ChatGPT will attempt to authenticate using your credentials. On success, you'll see your Master Account, Tenant, and available accounts listed.

<br />

## Available Tools

Once connected, the following tools are available across all clients — including n8n workflows. Tools with no required parameters are the safest starting point for testing.

| Tool                                         | Description                                                                       |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| `connect_to_corestack`                       | Establishes an authenticated session with Test Customer 1 and walks through auth steps. |
| `check_connection_status`                    | Returns the current master account, tenant, and available account options.        |
| `switch_master_account`                      | Changes the active master account.                                                |
| `switch_tenant`                              | Changes the active tenant.                                                        |
| `agent_type_retrieval`                       | Lists agent types available to the tenant.                                        |
| `framework_list_and_retrieval`               | Returns all available frameworks with pillars and questions.                      |
| `assessment_definition_list_and_retrieval`   | Lists assessment definitions (all parameters have defaults).                      |
| `assessment_run_list_and_retrieval`          | Views assessment run details for given definition IDs.                            |
| `assessment_run_question_list_and_retrieval` | Gets question details for specific assessment runs.                               |
| `get_question_level_risk`                    | Gets a question-level risk summary per pillar for an assessment run.              |
| `get_pillar_wise_scores`                     | Gets pillar-wise scores for an assessment run.                                    |
| `workload_definition_list_and_retrieval`     | Lists workload definitions.                                                       |
| `create_workload_definition`                 | Creates a new workload definition.                                                |
| `get_workload_definition_version_details`    | Gets version details for a workload.                                              |
| `workload_query_list_and_retrieval`          | Queries resources in a workload.                                                  |
| `get_workload_resource_filters`              | Gets resource filter options for workloads.                                       |
| `find_related_policies`                      | Finds policies related to a given framework.                                      |
| `get_policy_descriptions`                    | Gets policy descriptions by URI.                                                  |
| `get_policy_job_batch`                       | Retrieves batch policy job execution details.                                     |
| `get_policy_job_details`                     | Retrieves single policy job execution details.                                    |
| `get_violations_by_policy_job`               | Lists resources that violated a specific policy job.                              |
| `get_resource_batch`                         | Batch retrieves resource details.                                                 |
| `generate_assessment_report`                 | Generates an assessment report for a given run and framework.                     |

<br />

## Troubleshooting

| Issue                                                     | Solution                                                                                                                                                                                 |
| :-------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **"Invalid AccessKey/SecretKey"**                         | Double-check your API keys. Ensure there are no extra spaces or characters. Verify the keys are active with your Test Customer 1 administrator.                                                |
| **"Method not found"**                                    | The MCP server may already be connected. Try calling `check_connection_status` instead.                                                                                                  |
| **"No access key"**                                       | The configuration file is missing or the keys are not set correctly. Re-check the config file path and JSON format.                                                                      |
| **Connection timeout**                                    | Ensure your network allows outbound access to your Test Customer 1 environment URL. Check firewall or proxy settings.                                                                          |
| **npx errors (Claude Chat / Cowork)**                     | Ensure Node.js and `mcp-remote` are installed. Run `npx --version` to verify. If `mcp-remote` is missing, run: `npm install -g mcp-remote`                                               |
| **Tools not appearing after restart**                     | MCP servers are loaded at application startup. Make sure you fully closed and reopened the application after editing the config file.                                                    |
| **Server not in /mcp (Claude Code)**                      | Run `claude mcp list` to confirm registration. If missing, re-run the `mcp add-json` command. Confirm you are in the correct project directory if using local scope.                     |
| **mcp add-json invalid input (Windows)**                  | Use the legacy command: `claude mcp add --transport http corestack-assessment https://qa.corestack.io/mcp/assessment --header "X-API-Access-Key: KEY" --header "X-API-Secret-Key: KEY"`  |
| **Node.js version error on install**                      | Claude Code requires Node.js 18 or higher. Check your version with `node -v` and update before re-running the install command.                                                           |
| **Tools not called automatically (Claude Code)**          | Ensure you are inside an active Claude Code session (run `claude`). Type `/mcp` to confirm the server shows as connected. If disconnected, restart the session.                          |
| **"Credentials not found" on MCP node (n8n)**             | Go to **Credentials > New > MCP Client HTTP API**, create and save the credential, then assign it to the node.                                                                           |
| **Headers not being sent (n8n)**                          | In Headers Override, enter one header per line with no quotes or spaces around the equals sign.                                                                                          |
| **Community package setting not active (n8n)**            | Run: `docker exec -it n8n printenv                                                                                                                                                       |
| **AI node returns no output (n8n)**                       | Confirm your OpenAI credential is valid. Run the preceding MCP node first to verify assessment data is available in the execution panel.                                                 |
| **"Received error from MCP server: Not Found" (ChatGPT)** | Ensure the MCP Server URL in ChatGPT ends with `/mcp`. The proxy forwards all requests to `/mcp/assessment/` on Test Customer 1.                                                               |
| **"No access key, check your configuration" (ChatGPT)**   | The proxy is not injecting headers. Verify `proxy.cjs` has the correct API keys and is running.                                                                                          |
| **"Session terminated" (ChatGPT)**                        | The proxy may not be handling SSE streaming correctly. Ensure you are using the latest proxy code from this guide.                                                                       |
| **ngrok URL changed after restart (ChatGPT)**             | Free ngrok URLs change on restart. Update the connector URL in ChatGPT **Settings → Apps → Test Customer 1 Assessment Server**.                                                                |
| **ngrok `ERR_NGROK_4018`**                                | You need a free ngrok account. Sign up at [https://dashboard.ngrok.com/signup](https://dashboard.ngrok.com/signup), get your authtoken, and run: `ngrok config add-authtoken YOUR_TOKEN` |
| **ngrok `ERR_NGROK_334`**                                 | Another ngrok instance is already running. Find that terminal and press Ctrl+C to stop it, then try again.                                                                               |
| **"require is not defined in ES module scope" (ChatGPT)** | Rename `proxy.js` to `proxy.cjs`. The `.cjs` extension is required if your folder has a `package.json` with `"type": "module"`.                                                          |
| **Tools not appearing in ChatGPT**                        | Delete and re-create the connector in ChatGPT. Ensure both the proxy and ngrok are running.                                                                                              |
| **"Error creating connector" (ChatGPT)**                  | Verify both the proxy (`node proxy.cjs`) and ngrok (`ngrok http 8000`) are running. Check the MCP Server URL is correct and ends with `/mcp`.                                            |

<br />

## Security Notes

* Never share your API keys in public repositories, chat messages, or unencrypted files.
* Store credentials securely and rotate them periodically. Update the MCP registration after rotating keys.
* Use environment variables where possible instead of hardcoding keys directly in configuration files.
* For team deployments with Claude Code, use environment variable references in the committed `.mcp.json` file and inject keys at runtime.
* The `--scope user` registration in Claude Code stores keys in your local `~/.claude.json` file — treat this file as sensitive.
* MCP servers can read and act on your Test Customer 1 data — only register servers from trusted sources.
