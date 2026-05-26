# 1Password CLI (`op`) Reference

A (hopefully helpful) reference for working with passwords, vaults, items, and files using the 1Password `op` command-line tool.
The [1Password CLI Ref](https://developer.1password.com/docs/cli/reference/) lists many of these if you don't mind 1000 clicks to get them.
I'm sure Claude has already clicked through them so below is that result.  I've only tested about a handful. 

Some of them are obviously (and some not so obviously) more risky than others, especially when it comes to passing secrets to a container or leaving rendered secrets
in a file, so use extra caution when evaluating the list.

The `opv` tool in the repo is a linux console tool to reduce some of the tedium in building 1Password paths for use in shell scripts.  It's especially useful when you need to manage more than a couple variables.  The tool was built with Claude. It implements the Python `rich` library for console integration. I've gone through it to make sure it wasn't creating temp files with secrets in them, or caching things weirdly. Looks fine. I disabled the clipboard integration by setting the global to "1". It didn't quite work anyway so this is probably best anyway.

## Considerations

- **Shell history exposure** - Secrets passed as CLI arguments (`password=s3cr3t`) can appear in `ps aux`, shell history, and audit logs
- **`eval $(op signin)`** - Executes arbitrary shell output so verify PATH integrity in sensitive environments. If in doubt, always use the full path. eg: `/usr/bin/op`
- **Plaintext on disk** - Any file produced by `op inject` or `op read > file` contains live secrets in the output. 
- **`/proc/<pid>/environ`** - Secrets in shell variables may be readable by /proc eg: `cat /proc/<PID>/environ`
- **`op item share`** - Generates a publicly accessible URL that anyone with the link can read
- **`OP_SESSION_*` and `OP_SERVICE_ACCOUNT_TOKEN`** - Sensitive credentials
- **Service account tokens** - Best practice: always set an expiration at creation and rotate on a schedule.
- **`docker inspect`** - Secrets passed via `-e` or `--env-file` (resolved) at container runtime can be visible with docker inspect/logs (use `op run` instead)
- **`.env.tpl` vs `.env`** - Never commit a rendered file

---

## Table of Contents

- [Auth & Account](#auth--account)
- [Vaults](#vaults)
- [Items & Passwords — List & Get](#items--passwords--list--get)
- [Items — Create, Edit, Delete](#items--create-edit-delete)
- [Secret References — the `op://` URI](#secret-references--the-op-uri)
- [op read — Resolve a Secret Reference](#op-read--resolve-a-secret-reference)
- [op run — Inject Secrets into a Process](#op-run--inject-secrets-into-a-process)
- [op inject — Render Secrets into a Config File](#op-inject--render-secrets-into-a-config-file)
- [.env File Patterns](#env-file-patterns)
- [Output Control & Useful Flags](#output-control--useful-flags)
- [Service Accounts (CI/CD)](#service-accounts-cicd)
- [Shell Completion & Misc](#shell-completion--misc)

---

## Auth & Account

```bash
# Interactive sign-in; prompts for account, password & 2FA
op signin

# Sign in to a specific account domain
op signin --account my.1password.com

# Export OP_SESSION_* token into shell environment
eval $(op signin)

# Sign out of the active session
op signout

# Sign out of all locally configured accounts
op signout --all

# Print account, email, and session info
op whoami

# List all locally configured accounts
op account list

# Show details of the active account
op account get

# Remove all locally configured accounts
op account forget --all
```

---

## Vaults

```bash
# List all vaults in the account
op vault list

# Print only vault names via jq
op vault list --format json | jq '.[].name'

# Show vault ID, name, type, creation time, item count
op vault get "My Vault"

# Same, as JSON
op vault get "My Vault" --format json

# Create a new vault
op vault create "Dev Secrets"
op vault create "Dev Secrets" --description "CI/CD tokens"

# Rename a vault
op vault edit "Dev Secrets" --name "Dev Secrets v2"

# Permanently delete a vault
op vault delete "Old Vault"
```

### Vault Access Control

```bash
# List users who have access to a vault
op vault user list "My Vault"

# Grant a user access to a vault
op vault user grant --vault "My Vault" --user alice@example.com --permissions view_items

# Revoke a user's access to a vault
op vault user revoke --vault "My Vault" --user alice@example.com

# List groups with access to a vault
op vault group list "My Vault"
```

---

## Items & Passwords — List & Get

```bash
# List all items across all vaults
op item list

# List items in a specific vault
op item list --vault "Dev Secrets"

# Filter by category: Login, Password, Server, Database, API Credential, etc.
op item list --categories Login

# Filter by tag
op item list --tags production

# Print all item titles as JSON
op item list --format json | jq '.[].title'

# Only favorited items
op item list --favorite
```

```bash
# Show all fields for an item
op item get "GitHub Token"
op item get "GitHub Token" --vault "Dev Secrets"

# Print only the password field value
op item get "GitHub Token" --fields label=password

# Multiple specific fields
op item get "GitHub Token" --fields label=username,label=password

# Show concealed/masked fields in plaintext
op item get "GitHub Token" --fields label=password --reveal

# Full item as JSON including all metadata
op item get "GitHub Token" --format json

# Extract password value cleanly via jq
op item get "GitHub Token" --format json | jq '.fields[] | select(.label=="password") | .value'

# Get current TOTP code if item has one
op item get "GitHub Token" --otp
```

---

## Items — Create, Edit, Delete

```bash
# Create a login item with username, password, URL
op item create --category login --title "My App" --vault "Dev Secrets" \
  username=admin password=s3cr3t url=https://myapp.com

# Create a standalone password item
op item create --category password --title "DB Root" \
  --vault "Dev Secrets" password=supersecret

# Create an API credential item
op item create --category "API Credential" --title "Stripe Key" \
  --vault "Dev Secrets" credential=sk_live_xxxx

# Auto-generate a strong password
op item create --category login --title "New Login" \
  --vault "Dev Secrets" --generate-password

# Auto-generate with specific recipe (type, length)
op item create --category login --title "New Login" \
  --generate-password="letters,digits,symbols,32"
```

```bash
# Update a field value
op item edit "GitHub Token" password=newvalue

# Rename an item
op item edit "GitHub Token" --title "GitHub PAT"

# Set tags (replaces existing tags)
op item edit "GitHub Token" --tags "ci,production"

# Mark as favorite
op item edit "GitHub Token" --favorite

# Move item to trash
op item delete "Old Token"
op item delete "Old Token" --vault "Dev Secrets"

# Archive an item (hide without deleting)
op item archive "Old Token"

# Move item to another vault
op item move "GitHub Token" --destination-vault "Production"

# Generate a shareable link (expires in 7 days)
op item share "GitHub Token" --vault "Dev Secrets" --expiry 7d
```

---

## Secret References — the `op://` URI

Secret references are URIs that point to where a secret is stored in 1Password. They contain no plaintext secrets and are safe to commit to version control.

```
op://<vault>/<item>/<field>
op://<vault>/<item>/<section>/<field>
```

```bash
# Print the secret value to stdout
op read "op://Dev Secrets/GitHub Token/password"

# Omit trailing newline (useful in scripts)
op read "op://Dev Secrets/GitHub Token/password" --no-newline

# Write secret to a file
op read "op://Dev Secrets/GitHub Token/password" > /tmp/token.txt

# Capture secret into a shell variable
TOKEN=$(op read "op://Dev Secrets/GitHub Token/password")

# Save a document/file field to disk
op read "op://Dev Secrets/TLS Cert/certificate" --out-file ./cert.pem

# If the vault and item are in crazy-format, note UUIDs from `op (item|vault) list` can be used
op read "op://vaultuuid1234567890/itemuuid1234567890/password"

# Can be mixed and matched as needed
op read "op://Dev Secrets/itemuuid1234567890/password"
op read "op://vaultuuid1234567890/GitHub Token/password"
```

---

## op run — Inject Secrets into a Process

Secrets are available only for the duration of the subprocess. They are masked in stdout by default.

```bash
# Run a command with secrets resolved from exported env var references
op run -- <your-command>

# Inline reference — op resolves it before passing to the subprocess
DB_PASS="op://Dev/Postgres/password" op run -- python app.py

# Load references from a .env file and run the command
op run --env-file .env -- python app.py

# Stack multiple env files (later files take precedence)
op run --env-file .env --env-file .env.local -- npm start

# Disable secret masking in stdout (for debugging)
op run --env-file .env --no-masking -- printenv

# Restrict which vault can be accessed
op run --env-file .env --vault "Production" -- ./deploy.sh

# Use a shell var inside op:// references to switch environments
APP_ENV=prod op run --env-file .env.tpl -- ./server
```

---

## op inject — Render Secrets into a Config File

```bash
# Read template, replace op:// references, write to output file
op inject -i config.tpl -o config.yml

# Generate a populated .env from a template
op inject -i .env.tpl -o .env

# Pipe injected config directly to a privileged location
op inject -i nginx.conf.tpl | sudo tee /etc/nginx/nginx.conf

# stdin → inject → stdout pipeline
cat config.tpl | op inject > config.yml

# Overwrite output file even if it exists
op inject -i docker-compose.tpl -o docker-compose.yml --force
```

---

## .env File Patterns

### Template file (`.env.tpl`) — safe to commit to version control

```bash
DB_USER=op://Dev/Postgres/username
DB_PASS=op://Dev/Postgres/password
API_KEY=op://Dev/Stripe/credential
AWS_ACCESS_KEY_ID=op://Dev/AWS IAM/access key id
AWS_SECRET_ACCESS_KEY=op://Dev/AWS IAM/secret access key
```

### Running your app with resolved secrets

```bash
op run --env-file .env.tpl -- python manage.py runserver
op run --env-file .env.tpl -- docker compose up
op run --env-file .env.tpl -- npm run dev
```

### Generate a real `.env` (use carefully — contains plaintext secrets)

```bash
op inject -i .env.tpl -o .env
```

### Multi-environment: switch vaults via `$APP_ENV`

```bash
# .env.tpl contains: DB_PASS=op://$APP_ENV/Postgres/password
APP_ENV=staging  op run --env-file .env.tpl -- ./server
APP_ENV=production op run --env-file .env.tpl -- ./server
```

> **Tip:** Add `!.env.tpl` to `.gitignore` to explicitly allow the template file while still blocking real `.env` files.

---

## Output Control & Useful Flags

```bash
# JSON output for any command (also: --format human, --format csv)
op item list --format json

# Parse JSON output with jq
op item list --format json | jq '.[].title'

# Set default output format via environment variable
OP_FORMAT=json op item list

# Specify account via env var instead of --account flag
OP_ACCOUNT=my.1password.com op vault list

# Set default vault via env var
OP_VAULT=Dev op item list

# Disable item cache (useful in CI/CD environments)
op --cache=false item get "GitHub Token"

# Show all flags for any subcommand
op item get --help
op run --help
```

---

## Service Accounts (CI/CD)

Service accounts provide non-interactive authentication scoped to specific vaults — ideal for CI/CD pipelines.

```bash
# Create a read-only service account scoped to one vault
op service-account create "CI Deploy" --expires-in 365d \
  --vault "Production" r

# List service accounts
op service-account list

# Revoke a service account token
op service-account revoke <account-id>

# Use a service account token (no interactive sign-in needed)
OP_SERVICE_ACCOUNT_TOKEN=<token> op run --env-file .env.tpl -- ./deploy.sh
```

---

## Shell Completion & Misc

```bash
# Enable bash tab completion
op completion bash >> ~/.bashrc

# Enable zsh tab completion
op completion zsh >> ~/.zshrc

# Enable fish shell completion
op completion fish > ~/.config/fish/completions/op.fish

# Check for and install CLI updates
op update

# Print installed CLI version
op --version
```

---

## Environment Variables Summary

| Variable | Description |
|---|---|
| `OP_SESSION_*` | Session token exported by `eval $(op signin)` |
| `OP_SERVICE_ACCOUNT_TOKEN` | Token for non-interactive service account auth |
| `OP_ACCOUNT` | Default account domain |
| `OP_VAULT` | Default vault name or ID |
| `OP_FORMAT` | Default output format (`json`, `human`, `csv`) |
| `OP_CACHE` | Set to `false` to disable item caching |

---

## Quick Reference

| Task | Command |
|---|---|
| Read a single secret | `op read "op://Vault/Item/field"` |
| Run app with secrets | `op run --env-file .env.tpl -- <cmd>` |
| Render a config file | `op inject -i file.tpl -o file.conf` |
| Get a password | `op item get "Item" --fields label=password` |
| List vault contents | `op item list --vault "Vault"` |
| Generate TOTP code | `op item get "Item" --otp` |
| Copy item to vault | `op item move "Item" --destination-vault "Other"` |

