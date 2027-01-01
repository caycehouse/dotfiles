# dotfiles

My [chezmoi](https://www.chezmoi.io/) configuration for macOS and Fedora.

## Machines

| Device | OS | Use | Shell |
| --- | --- | --- | --- |
| MacBook Air | macOS | Personal laptop | Fish |
| Mac mini | macOS | Personal desktop and remote development | Fish |
| Workstation | Fedora | Work | Fish |

## Layout

- [home/](home/) contains the dotfiles and templates.
- [home/.chezmoiscripts/](home/.chezmoiscripts/) contains shared setup scripts and platform-specific scripts under `darwin/` and `linux/`.
- [home/.chezmoiignore.tmpl](home/.chezmoiignore.tmpl) selects files and scripts by OS and work profile.

## Bootstrap

Set up the [SSH key](#ssh-and-git-signing) first, then run the [installer](install.sh) from an interactive terminal.

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/caycehouse/dotfiles/HEAD/install.sh)"
```

The installer runs `chezmoi init` and `chezmoi apply`. Chezmoi detects the OS and saves the answer to the work computer prompt locally as `isWorkComputer`. On Fedora, select **yes** and enter the work email and Git server hostname.

## SSH and Git signing

Each machine uses its own Ed25519 key for authentication and signing. If you already have a key at `~/.ssh/id_ed25519`, keep it. Otherwise, run `ssh-keygen -t ed25519`, accept the default path and choose a passphrase.

Load the key into the native SSH agent before signing.

| OS | Command |
| --- | --- |
| macOS | `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` |
| Fedora | `ssh-add ~/.ssh/id_ed25519` |

Register **only the public key** (`~/.ssh/id_ed25519.pub`) with the Git provider for both authentication and signing.

For local signature verification, add each new public key to [allowed_signers.tmpl](home/private_dot_ssh/allowed_signers.tmpl) and run `chezmoi apply`. Put personal keys above the work conditional and work keys inside it. Keep old keys to verify past commits.

### Login on personal Macs

Run the macOS command above once while unlocked to save the passphrase in Keychain. After `chezmoi apply`, the [LaunchAgent](home/private_Library/private_LaunchAgents/com.caycehouse.ssh-add.plist.tmpl) loads `~/.ssh/id_ed25519` into the native SSH agent at graphical login. If Keychain is locked or the agent is unavailable, launchd retries failed attempts about every 30 seconds until the key loads. Apps with access to the agent can use the key for SSH and Git signing while the screen is locked.

After your next login, run `ssh-add -T ~/.ssh/id_ed25519.pub` to test signing without creating a commit. Success is silent. If it fails, unlock the Mac, run the macOS command above and repeat the test.

## Codex and MCP

Only the personal Macs use Codex and the home MCP gateway. Enable 1Password CLI integration on each Mac. Every `chezmoi apply` checks the gateway token in 1Password and updates Keychain if needed. Codex reads the token from Keychain.

## Notes

This repo covers the machines listed above. Add configuration when a new use case arises.
