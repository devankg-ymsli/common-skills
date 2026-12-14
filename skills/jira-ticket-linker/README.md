# MCP: Jira Ticket Linker

An MCP server that links your commits and pull requests to Jira tickets, using the ticket key in your branch name.

## What it does

- Reads the current branch name and extracts a Jira key such as `PAY-1423` from names like `feature/PAY-1423-retry-webhooks` or `PAY-1423_fix-totals`.
- Looks the ticket up so the assistant can see its summary, status, assignee and acceptance criteria while it works.
- Adds the key to commit messages that are missing it (`fix(api): handle empty cart [PAY-1423]`).
- Adds a link to the Jira ticket in the PR description, and posts a remote link back to the PR on the ticket.
- Can move a ticket to a named transition, such as "In Review", when asked. It never transitions on its own.

Tools exposed to the assistant: `jira_ticket_from_branch`, `jira_get_issue`, `jira_link_pr`, `jira_transition_issue`.

## When to use it

Use it in any repo where your team expects every commit or PR to reference a Jira ticket. It saves you from copying keys around and gives the assistant the ticket's context when writing code or PR descriptions.

## Setup

Create an Atlassian API token at id.atlassian.com, under Security > API tokens, then install the config above — the CLI writes the server entry into your tool's MCP config (Claude Code, Cursor, Copilot or Windsurf) and prompts for the variables below. Secrets go into your OS keychain, not into the config file.

| Variable | Required | Secret | Notes |
|---|---|---|---|
| `JIRA_BASE_URL` | yes | no | e.g. `https://yourcompany.atlassian.net` |
| `JIRA_EMAIL` | yes | no | Account that owns the token |
| `JIRA_API_TOKEN` | yes | yes | Rotate it if it ever lands in a file or chat |

The token acts as you, so the server can only see projects you can see.

## Example

On branch `feature/PAY-1423-retry-webhooks`, ask: "Commit these changes and open a PR."

The assistant calls `jira_ticket_from_branch`, reads PAY-1423 ("Retry failed payment webhooks with backoff"), writes the commit as `feat(webhooks): retry failed deliveries with backoff [PAY-1423]`, and opens a PR whose description starts with a link to the ticket.

## Branch name formats recognised

`<prefix>/<KEY>-<n>-...`, `<KEY>-<n>-...` and `<KEY>-<n>_...`, case-insensitive. Project keys are 2 to 10 uppercase letters. If the branch has no key, the server says so and does nothing.

## Changes in 2.0.1

Fixes key detection for branch names that use underscores.

Owner: Rahul Verma (Platform)
