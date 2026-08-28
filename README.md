# Beihilfe_App

## MCP servers

This project registers the `dokumentenarchiv` MCP server (HTTP transport) in `.mcp.json`.
It authenticates via a bearer token read from the `DOKUMENTENARCHIV_MCP_TOKEN` environment
variable, which must be set locally before starting Claude Code — the token itself is not
committed to the repository.

