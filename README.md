# Tadween for Claude

Plan, draft, schedule and publish social media posts from Claude, in any language. The plugin connects Claude to the
Tadween MCP server at `https://studio.tadween.app/mcp-oauth-claude`; you sign in to your own Tadween account (OAuth), no API key.

## What you need
- A Tadween account with at least one connected social account (https://tadween.app). Every plan includes the connector, the free plan too.

## What it can do
List your connected channels, check a channel's posting rules, create drafts or scheduled posts, attach media from a link,
from your device or from your Tadween media library, and review, update or delete upcoming posts. Claude asks for confirmation before write actions.

## Privacy Policy
https://tadween.app/privacy covers what Tadween collects (account data, connected-channel tokens, your posts and media), why,
who it is shared with (the platforms you connect and the providers that run Tadween), how long it is kept, and how to delete it.
Contact: support@tadween.app.

## License
AGPL-3.0, built on Postiz.

## Cursor and Grok Bot

The same folder is also a Cursor plugin (`.cursor-plugin/plugin.json`, `mcp.json`). Cursor and Grok Bot use `https://studio.tadween.app/mcp-oauth-dynamic` and sign you in to your own Tadween account with OAuth the first time the tools are used (no API key). The Claude plugin (`.mcp.json`) uses the `/mcp-oauth-claude` endpoint required by Claude's directory.
