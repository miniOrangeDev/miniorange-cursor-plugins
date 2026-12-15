# MCP Server for Magento

Connect your Magento store to Cursor via the miniOrange MCP gateway. Cursor
can use the tools exposed by the miniOrange MCP Server extension for Magento
to perform actions on your Magento store directly from an AI-assisted workflow.

## What's included

- `mcp.json`: registers the `magento` MCP server, pointed at the miniOrange
  gateway (`https://magento.miniorange.com/mcp`).

## Privacy & terms

- Privacy policy: <https://plugins.miniorange.com/privacy-policy-for-security-mcp-server>
- Terms of service: <https://www.miniorange.com/terms-and-policies/terms-of-service>

The gateway only processes the Magento data needed to fulfill the specific
tool/action requested by the agent (e.g., reading an order or updating a product) and
does not sell or share that data with third parties.

## Requirements

- A Magento 2 / Adobe Commerce store with the miniOrange MCP Server extension
  installed and connected to the gateway.

## Authentication

The gateway authenticates using OAuth 2.1 with Dynamic Client Registration
(DCR) — no API key or bearer token needs to be configured in `mcp.json`. On
first connection, Cursor will discover the gateway's OAuth metadata, register
itself as a client automatically, and prompt you to sign in and authorize
access to your Magento store in the browser.

## Usage

Once authorized, Cursor will connect to the `magento` MCP server and expose
the tools your Magento store publishes (for example: managing orders,
products, customers, or inventory) as tools the agent can call during a chat.