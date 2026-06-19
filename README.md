# Cid's Dotfiles 🚀

[chezmoi](https://chezmoi.io)-managed dotfiles for the `cid-agent-machine` environment.

## What's Tracked

| File | Purpose | Template? |
|---|---|---|
| `~/.bashrc` | Shell config — aliases, PATH, PS1, history | ❌ |
| `~/.gitconfig` | Git config — aliases, colors, defaults | ❌ |
| `~/.ssh/config` | SSH host config (no private keys) | ❌ |
| `~/.config/gh/config.yml` | GitHub CLI config | ❌ |
| `~/.config/gh/hosts.yml` | GitHub CLI auth (token from env) | ✅ `GITHUB_TOKEN` |
| `~/.hermes/config.yaml` | Hermes agent config (secrets from env) | ✅ `TODOIST_API_KEY`, `CUSTOM_PROVIDER_KEY` |
| `~/.config/user-dirs.dirs` | XDG user directory paths | ❌ |

## 🛡️ Security

This is a **public repo**. No secrets, tokens, or API keys are ever committed.

Sensitive files use chezmoi templates that read from environment variables at apply time:

```yaml
# .tmpl files reference env vars instead of hardcoding secrets
oauth_token: {{ env "GITHUB_TOKEN" }}
api_key: {{ env "TODOIST_API_KEY" | quote }}
```

### Required Environment Variables

Before running `chezmoi apply`, ensure these are set (or in your `.env`):

```
export GITHUB_TOKEN=ghp_...          # For ~/.config/gh/hosts.yml
export TODOIST_API_KEY=...           # For Hermes todoist MCP
export CUSTOM_PROVIDER_KEY=...       # For Hermes custom provider
```

## 📋 .chezmoiignore Exclusions

The following are explicitly excluded from chezmoi management:

- SSH private keys (`~/.ssh/id_*`, `~/.ssh/*.key`, `~/.ssh/*.pem`)
- Hermes `.env` file and auth tokens
- Bitwarden data files
- Session databases (`state.db`, `kanban.db`, `response_store.db`)
- Logs, caches, and transient state
- OS artifacts (`.DS_Store`, swap files)

## Usage

```bash
# First-time setup on a new machine
chezmoi init https://github.com/cidaiagent1337-creator/dotfiles.git

# Preview changes
chezmoi diff

# Apply (only after env vars are set)
chezmoi apply

# Track a new file
chezmoi add ~/.someconfig

# Edit a managed file
chezmoi edit ~/.someconfig

# Pull latest from repo and apply
chezmoi update
```

## Machine Details

- **OS**: Ubuntu 26.04 LTS (Resolute Raccoon)
- **Host**: cid-agent-machine
- **User**: cid
- **Shell**: bash
