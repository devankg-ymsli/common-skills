---
name: secrets-preflight
description: Use before every commit, and whenever the user stages config, .env, key or connection-string files. Scans staged changes for credentials and .env leaks, blocks the commit if any are found, and explains how to move the secret to Azure Key Vault.
---

# Secrets Preflight

Check what is about to be committed for secrets. A secret that reaches a remote is compromised and must be rotated, so catching it here saves real work.

## 1. Collect staged content

1. `git diff --cached --name-status` to list staged files.
2. `git diff --cached -U0 --no-color` to get only added lines. Scan lines starting with `+`, ignoring `+++` headers.
3. If nothing is staged, say so and stop.

## 2. Check file names

Block any staged file matching: `.env`, `.env.*` (except `.env.example` and `.env.sample`), `*.pem`, `*.key`, `*.pfx`, `*.p12`, `id_rsa*`, `*.jks`, `credentials.json`, `secrets.*`, `*.publishsettings`, `local.settings.json`, `appsettings.*.json` containing `ConnectionStrings` values.

## 3. Check content

Match added lines against every pattern in `scripts/patterns.txt` (format: `<id> <regex>`, PCRE, one per line, `#` for comments). For example:

```sh
git diff --cached -U0 --no-color | grep '^+' | grep -v '^+++' | grep -nP '<regex>'
```

Also flag high-entropy strings of 32 or more characters assigned to names containing `key`, `secret`, `token`, `password`, `pwd` or `conn`.

**Not a finding:** placeholders such as `<YOUR_TOKEN>`, `${API_KEY}`, `changeme`, `xxxx`, values read from the environment (`process.env.X`, `os.environ["X"]`, `@Microsoft.KeyVault(...)`), and test fixtures that are clearly fake. Say why you dismissed each candidate.

## 4. Report

For each finding give: file, line, pattern id, and the value masked (first 4 characters, then `****`). Never print a full secret in your output.

If there are findings, tell the user not to commit, and run nothing that commits or pushes.

## 5. Fix

1. Unstage the file or remove the value: `git restore --staged <file>`, then replace the literal with a reference to configuration.
2. Add the file to `.gitignore` if it should never be committed, and offer a `.env.example` with placeholder values.
3. Move the secret to Azure Key Vault, reading the value from a file so it does not end up in shell history:
   `az keyvault secret set --vault-name <vault> --name <secret-name> --file <path-to-temp-file>`, then delete the temp file.
4. Read it at runtime through managed identity: `DefaultAzureCredential` with the Key Vault `SecretClient`, or a Key Vault reference in App Service or Functions settings: `@Microsoft.KeyVault(SecretUri=https://<vault>.vault.azure.net/secrets/<secret-name>/)`.
5. For local development, use `az login` plus the same `DefaultAzureCredential` code, or an untracked `.env`.

## 6. If it was already committed

If the secret is in an earlier local commit, it must be removed from history before pushing (offer to help amend or rebase). If it was ever pushed anywhere, tell the user plainly: **rotate the secret now**, then clean history. Deleting the commit does not make it safe.
