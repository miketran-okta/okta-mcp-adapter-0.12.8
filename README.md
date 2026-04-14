# Deploy Server Setup Guide

Step-by-step instructions for configuring the Deploy Ops MCP Server with Cross-App Access authentication.

## Prerequisites

- Okta organization with AI Agents enabled
- Okta MCP Adapter installed and running
- AI Agent configured in Okta Universal Directory
- Admin access to Okta Admin Console

## Step 1: Create Custom Authorization Server

1. Go to **Security > API > Authorization Servers**
2. Click **Add Authorization Server**
3. Configure:
   - **Name**: `Deploy Server Authorization Server`
   - **Audience**: `api://deploy-server`
   - **Description**: `Authorization server for Deploy MCP Server`
4. Click **Save**
5. **Copy the Authorization Server ID** (format: `ausXXXXXXXXXX`)

## Step 2: Add Scopes

1. In your authorization server, go to **Scopes** tab
2. Click **Add Scope** for each:
   - **Name**: `mcp:read`, **Description**: `Read access to MCP tools`
   - **Name**: `mcp:write`, **Description**: `Write access to MCP tools`

## Step 3: Create Access Policy

1. Go to **Access Policies** tab
2. Click **Add Policy**
3. Configure:
   - **Name**: `Deploy Server Token Exchange Policy`
   - **Assign to**: Select your AI Agent's OIDC application
4. Click **Create Policy**
5. Click **Add Rule**:
   - **Rule Name**: `JWT Bearer Token Exchange`
   - **Non-interactive grants**: Check **JWT Bearer**
   - **Scopes**: Select `mcp:read` and `mcp:write`
6. Click **Create Rule**

## Step 4: Create Managed Connection

1. Go to **Directory > AI Agents**
2. Select your AI Agent
3. Click **Connections** tab
4. Click **Add Connection**
5. Select **Authorization Server**
6. Configure:
   - **Authorization Server**: Select Deploy Server Authorization Server
   - **Scopes**: Select `mcp:read` and `mcp:write`
7. Click **Add Connection**

## Step 5: Create Deploy Server Application (Optional)

1. Go to **Applications > Applications**
2. Click **Create App Integration**
3. Select **OIDC**, then **Web Application**
4. Configure:
   - **Name**: `Deploy MCP Server`   
   - **Redirect URI**: `http://localhost:8005/oauth/callback`
5. Click **Save**
6. **Copy the Client ID** (format: `0oaXXXXXXXXXX`)

## Step 6: Update Environment Variables

Edit the root `.env` file:

```bash
# Deploy Example Resource (Cross-App Access)
DEMO_OPS_DEPLOY_AUTH_DISABLED=false
DEMO_OPS_DEPLOY_OKTA_DOMAIN=your-org.okta.com
DEMO_OPS_DEPLOY_OKTA_AUTH_SERVER_ID=ausXXXXXXXXXX
DEMO_OPS_DEPLOY_OKTA_AUDIENCE=api://deploy-server
DEMO_OPS_DEPLOY_OKTA_CLIENT_ID=0oaXXXXXXXXXX

# Gateway-side: target auth server for ID-JAG token exchange
DEMO_OPS_DEPLOY_TARGET_AUTH_SERVER=https://your-org.okta.com/oauth2/ausXXXXXXXXXX
DEMO_OPS_DEPLOY_TARGET_TOKEN_ENDPOINT=https://your-org.okta.com/oauth2/ausXXXXXXXXXX/v1/token
```

Replace:
- `your-org.okta.com` with your Okta domain
- `ausXXXXXXXXXX` with your authorization server ID (from Step 1)
- `0oaXXXXXXXXXX` with your client ID (from Step 5, if created)

## Step 7: Create Resource in Admin Console

### Option A: Via Admin UI

1. Open `http://localhost:3001`
2. Sign in with Okta
3. Go to **Resources** page
4. Click **Create Resource**
5. Fill in:
   ```
   Name:                   deploy-server
   Type:                   MCP
   URL:                    http://deploy-mcp-server:8005/mcp
   Protocol:               mcp
   Connection Resource ID: ausXXXXXXXXXX   
   ```

## Step 8: Link Resource to AI Agent

1. In MCP Adapter Admin UI, go to **Agents**
2. Click on your AI Agent or select **Import from Okta** if not available
3. Verify `deploy-server` is linked to the OKTA MANAGED CONNECTION for your MCP server (resync if not available)
4. If not, click **Link existing resource**
5. Select the **Configuration** tab and under settings select **DCR Enabled** and **Agent Enabled**
6. Select **Generate & Register New Key** and then **Fetch Secret from Okta**

## Step 9: Start Services

```bash
# Restart all services
docker compose down

# Start all services
docker-compose -f docker-compose.yml -f docker-compose.examples.yml up -d

# Check status
docker compose ps
```

## Step 10: Connect Claude Code

```bash
# Add server
claude mcp add --transport http deploy-server http://localhost:8000/deploy-server

# In Claude Code, run:
/mcp
# Select "Authenticate" and complete Okta login

# Test
"List deployments for api-gateway service"
```s
