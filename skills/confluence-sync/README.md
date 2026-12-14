# MCP: Confluence Sync

An MCP server that finds the right Confluence page and pulls it into the assistant's context when it needs design docs, runbooks or decisions that live outside the repo.

## What it does

- Searches Confluence with CQL, limited to the spaces you choose, and ranks results by title match, labels and recency.
- Fetches a page as clean Markdown (tables, code blocks and headings kept; macros and navigation stripped), so it uses fewer tokens than raw HTML.
- Follows links to child pages and attachments' text when asked.
- Returns the page URL and last-updated date with every result, so the assistant can cite its source and warn you when a page is stale.

Tools exposed to the assistant: `confluence_search`, `confluence_get_page`, `confluence_get_children`.

The server is read-only. It cannot create, edit or delete pages.

## When to use it

- Implementing a feature whose design doc is in Confluence.
- Answering "why does this service do X?" when the answer is in an ADR or architecture page.
- Following a runbook during an incident without copying it into chat.

## Setup

Create an Atlassian API token at id.atlassian.com, under Security > API tokens, then install the skill above — the CLI adds the server to your tool's MCP config and prompts for the variables below. Secrets go into your OS keychain.

| Variable | Required | Secret | Notes |
|---|---|---|---|
| `CONFLUENCE_BASE_URL` | yes | no | Include `/wiki` for Atlassian Cloud |
| `CONFLUENCE_EMAIL` | yes | no | Account that owns the token |
| `CONFLUENCE_API_TOKEN` | yes | yes | Rotate it if it ever lands in a file or chat |
| `CONFLUENCE_SPACES` | no | no | e.g. `ENG,ARCH,PLAT`; narrows search and improves results |

The token acts as you: the server only sees pages you can see. Setting `CONFLUENCE_SPACES` is strongly recommended in large instances, where unscoped search returns a lot of noise.

## Example

Ask: "Implement the retry policy described in the payments webhook design doc."

The assistant calls `confluence_search` with `title ~ "webhook" AND space = PLAT`, picks "Payments: Webhook Delivery Design (v3)", fetches it, and quotes the backoff schedule from the page before writing code. If the page was last updated more than a year ago, it says so.

## Changes in 1.4.0

Adds `CONFLUENCE_SPACES` to limit search to selected spaces.

Owner: Himanshu Sharma (AI CoE)
