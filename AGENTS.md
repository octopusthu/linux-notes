# AGENTS.md

This repo holds personal Linux notes (`.md`) plus an executable Ansible bootstrap role.
**All content in this repo is written in English.**

## Scope

- Target OS: **Ubuntu 26.04 LTS** (other distributions may be added later).
- Use the notes when installing or maintaining Linux hosts described here.
- For the five bootstrap goals below, use `roles/linux_bootstrap` via `site.yml`:
  1. Dedicated non-root user, no root login.
  2. SSH key only, `PasswordAuthentication no`.
  3. Homebrew installed and used as the default package manager.
  4. Git at the latest version (from Homebrew).
  5. Zsh as the default login shell (from Homebrew).

## Local setup (SSH SOP)

- The user names the target host for each task (typically an SSH host alias). The agent never guesses which host to operate on.
- The agent runs on the operator's host and resolves the named host's `HostName`, `User`, `Port`, and `IdentityFile` from that host's `~/.ssh/config`. Never ask for IP, port, username, keys, or passphrases. If the alias is missing or ambiguous, ask the user to confirm the alias only.
- Key passphrases are handled by the host's `ssh-agent` / keyring; the agent never reads private keys or passphrases.
- Runtime variables live outside the repo at `~/.config/linux-notes/vars.json` (gitignored): `linux_bootstrap_user` and `linux_bootstrap_ssh_public_key`; optional keys: `linux_bootstrap_git_name`, `linux_bootstrap_git_email`.
- If the agent runs in an isolated sandbox without `~/.ssh/config` or `SSH_AUTH_SOCK`, do not attempt live SSH from that sandbox; run the commands on the operator's host instead.
- Setup: `ansible-galaxy collection install -r requirements.yml`

## Non-negotiable rules

1. Never connect or log in as root; use the dedicated non-root user and sudo.
2. Authorize the user's SSH public key **before** disabling `PasswordAuthentication` or `PermitRootLogin`.
3. Homebrew is the default package manager; `apt` is used only for Homebrew prerequisites.
4. Do not commit passwords, private keys, tokens, or host-specific values. Pass runtime inputs with `-e @"$HOME/.config/linux-notes/vars.json"`.
5. Preview every change with `--check --diff` and get confirmation before applying.

## Workflow

1. Confirm the target host named by the user, then probe the host: OS, package manager, current user, SSH configuration.
2. Preview: `ansible-playbook -i '<ssh-alias>,' --check --diff site.yml -e @"$HOME/.config/linux-notes/vars.json"`
3. Apply: `ansible-playbook -i '<ssh-alias>,' site.yml -e @"$HOME/.config/linux-notes/vars.json"`
4. Verify: the role asserts `sshd -T`, Homebrew, latest Git, login shell, and authorized key.
5. If a note or task turns out to be wrong or outdated, record the evidence and propose a minimal diff rather than rewriting the file.

`brew update` runs weekly via cron (`linux_bootstrap_brew_update_enabled`), not in the main flow.

## Tests and evals

- `evals/cases.yaml` - minimal trigger and safety checks for this workflow.
- `.github/workflows/integration.yml` - integration test on a GitHub-hosted Ubuntu 26.04 runner (syntax, lint, converge, idempotence).

## TODO

- Record structured execution logs outside the repo (`run_id`, host alias, mode, raw `--diff` output, JSONL summary) for query, audit, and troubleshooting.
