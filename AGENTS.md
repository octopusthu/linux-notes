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

## Non-negotiable rules

1. Never connect or log in as root; use the dedicated non-root user and sudo.
2. Authorize the user's SSH public key **before** disabling `PasswordAuthentication` or `PermitRootLogin`.
3. Homebrew is the default package manager; `apt` is used only for Homebrew prerequisites.
4. Do not commit passwords, private keys, tokens, or host-specific values. Pass runtime inputs with `-e @vars.json`.
5. Preview every change with `--check --diff` and get confirmation before applying.

## Workflow

1. Probe the host: OS, package manager, current user, SSH configuration.
2. Preview: `ansible-playbook -i 'HOST,' --check --diff site.yml -e @vars.json`
3. Apply: `ansible-playbook -i 'HOST,' site.yml -e @vars.json`
4. Verify: the role asserts `sshd -T`, Homebrew, latest Git, login shell, and authorized key.
5. If a note or task turns out to be wrong or outdated, record the evidence and propose a minimal diff rather than rewriting the file.

`brew update` runs weekly via cron (`linux_bootstrap_brew_update_enabled`), not in the main flow.

Setup:

```bash
ansible-galaxy collection install -r requirements.yml
```

`vars.json` must provide `linux_bootstrap_user` and `linux_bootstrap_ssh_public_key`;
optional keys: `linux_bootstrap_git_name`, `linux_bootstrap_git_email`.

## Tests and evals

- `evals/cases.yaml` - minimal trigger and safety checks for this workflow.
- `.github/workflows/integration.yml` - integration test on a GitHub-hosted Ubuntu 26.04 runner (syntax, lint, converge, idempotence).
