---
name: docrenewal
description: Use DocRenewal MCP tools to check expiring documents, renew dates, add tracked documents, and review reminders for the signed-in account.
---

# DocRenewal

Use this skill when the user asks about contract or document renewals, expiration dates, overdue items, reminders, or adding a tracked document in DocRenewal.

## When to use

- Check what expires soon or is already overdue
- Look up one tracked document
- Renew a document by updating its expiration date
- Add a new tracked document
- Review reminder dates or dashboard counts

## How to use the tools

1. Call `get_dashboard_summary` or `get_expiring_documents` for a quick status check.
2. Call `list_documents` with `search`, `category`, `status`, or `expiringWithinDays` to find a record.
3. Call `get_document` before changing a record.
4. Call `update_document` with `expirationDate` (YYYY-MM-DD) to renew a document.
5. Call `create_document` with `title` or `name`, `category`, and `expirationDate`.
6. Call `list_reminders` when the user asks what alerts are scheduled.

Every tool is limited to the signed-in DocRenewal account. If a document is not found, do not guess another account's data.

## Connection

The MCP server is `https://docrenewal.com/mcp`. Cursor connects with OAuth. If tools fail with an authorization error, ask the user to reconnect DocRenewal from Cursor's Connect apps flow.
