# DocRenewal Cursor plugin

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-herci123-docrenewal-cursor-plugin-c43bd695/badge.svg)](https://www.tensorblock.co/mcp/servers/github-herci123-docrenewal-cursor-plugin-c43bd695)

Connect Cursor to [DocRenewal](https://docrenewal.com) so the agent can check expiring documents, renew dates, add tracked documents, and review reminders for the signed-in account.

## Setup

1. Install this plugin from the Cursor Marketplace, or copy `mcp.json` into your Cursor MCP config.
2. Open Cursor Settings → MCP, find **docrenewal**, and choose **Connect**.
3. Sign in to DocRenewal if asked, then approve access on the consent screen.
4. After the connection succeeds, ask Cursor to check upcoming expirations or renew a document.

The remote MCP server is:

```text
https://docrenewal.com/mcp
```

## OAuth connection flow

Cursor discovers DocRenewal automatically:

1. An unauthenticated request to `/mcp` returns `401` with `WWW-Authenticate` pointing at `/.well-known/oauth-protected-resource`.
2. Cursor reads the protected-resource and authorization-server metadata.
3. Cursor registers with Dynamic Client Registration at `/oauth/register`.
4. You sign in at DocRenewal and approve the consent screen.
5. Cursor exchanges the authorization code with PKCE and stores access and refresh tokens.

Access is limited to the DocRenewal account that approved the connection.

## Tools

| Tool | Purpose |
| --- | --- |
| `list_documents` | List tracked documents with optional `category`, `status`, `expiringWithinDays`, `search`, and `limit` filters |
| `get_document` | Fetch one document by `id` |
| `get_expiring_documents` | Upcoming expirations within N days (default 30) plus overdue items |
| `create_document` | Add a tracked document (`title`/`name`, `category`, `expirationDate`, notes, and other contract fields) |
| `update_document` | Update fields, including renewing `expirationDate` |
| `delete_document` | Delete a document by `id` |
| `list_reminders` | List upcoming and configured reminders |
| `get_dashboard_summary` | Counts for total, active, expiring soon, and overdue documents |

## Usage examples

- "Which DocRenewal documents expire in the next 30 days?"
- "Renew the office lease to 2027-12-31."
- "Add a passport that expires on 2028-01-15."
- "Show my DocRenewal dashboard summary."

## Support

Questions about the connector: [support@docrenewal.com](mailto:support@docrenewal.com)
