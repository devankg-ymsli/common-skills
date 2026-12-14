# Secrets Preflight

Scans your staged changes for credentials before you commit, and shows you how to move anything it finds into Azure Key Vault.

## Why

Any secret pushed to a remote is compromised, even if you delete the commit a minute later. Rotating a key means tracking down every service that uses it. Catching it before `git commit` takes seconds.

## What it does

1. Lists staged files and blocks risky names: `.env`, `*.pem`, `*.pfx`, `id_rsa`, `local.settings.json` and similar.
2. Checks every added line against the patterns in `scripts/patterns.txt`: Azure storage and Service Bus connection strings, SAS tokens, GitHub and Azure DevOps tokens, Atlassian tokens, private keys, JWTs, credentials in URLs (including internal `corp.yamaha-motor-india.com` hosts), and generic `password = "..."` assignments.
3. Ignores obvious placeholders (`<YOUR_TOKEN>`, `${API_KEY}`, `process.env.X`, Key Vault references) and says why.
4. Reports each finding with the file, line and a masked value. It never prints a full secret.
5. Walks you through the fix: unstage, replace the literal with configuration, store the secret in Key Vault, and read it with managed identity.

## When to use it

- Before every commit, especially ones that touch config files, Docker or pipeline definitions, or test fixtures.
- When you copy a snippet from a wiki or chat that might include a real token.
- When onboarding a repo that has never had secret scanning.

## Compatibility

Works in Claude Code, Cursor, GitHub Copilot and Windsurf. No configuration needed. To move secrets into Key Vault you need the Azure CLI (`az login`) and permission to set secrets on the vault.

This skill complements the gitleaks check in CI and GitHub push protection. It does not replace them.

## Example

Ask: "Run secrets preflight before I commit."

```
Blocked: 2 findings

src/config/storage.ts:14  azure-storage-conn-string  DefaultEndpointsProtocol=https;AccountName=****
.env                      file name                  .env should not be committed

Dismissed: tests/fixtures/auth.json:3 "token": "<TEST_TOKEN>" (placeholder)
```

It then suggests replacing line 14 with `process.env.STORAGE_CONNECTION_STRING`, adding `.env` to `.gitignore`, creating `.env.example`, and storing the value with `az keyvault secret set --vault-name <vault> --name storage-conn --file <tmp-file>`.

## Adding patterns

Open a PR that adds a line to `scripts/patterns.txt` and bumps the version in `csp.json`. Patterns only, never example keys.

Owner: Arjun Mehta (Security)
