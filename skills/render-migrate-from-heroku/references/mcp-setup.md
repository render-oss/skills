# MCP Server Setup for Heroku to Render Migration

The Render MCP server is recommended for direct service creation and automated verification, but not required for the Blueprint path. The Heroku MCP server is optional — it enables automatic discovery of config vars, add-on plans, and dyno sizes.

## Render MCP Server (Recommended)

Follow [render-access.md](render-access.md) for the current hosted server, client setup, authentication, workspace selection, capability discovery, and fallback workflow. Verify Render access with a read-only operation before starting the migration.

## Heroku MCP Server (Optional)

If a Heroku MCP server is already connected (its `list_apps` tool is available), use it to discover config vars, add-on plans, and dyno sizes. Don't set one up or tell the user to add one. Without it, the migration still works: if the Heroku CLI is installed and logged in, gather the same details with the read-only commands in Step 1b of the skill; otherwise read local project files and ask the user for the values.

## Verification

Test the connections that are available:
- Ask: "List my Render services" — should return services via Render MCP (required)
- Ask: "List my Heroku apps" — only if a Heroku MCP server is already connected

If Render MCP fails, troubleshoot it through [render-access.md](render-access.md). If Heroku MCP is not configured, the migration skill still works—it reads local project files and asks you to provide config var values manually.
