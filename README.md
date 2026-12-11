# bootstrap

One command for a fresh Mac from the YubiKey. Plug it in, then:

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/franko-tujani/bootstrap/main/bootstrap)" bootstrap <owner/repo> <host> [<gh-scopes>]
```

`<owner/repo>` is the nix-darwin flake to switch to, `<host>` its host, and `<gh-scopes>` (optional, comma-separated,
e.g. `read:packages`) the scopes gh's login asks for beyond its defaults. The script is POSIX sh for macOS's
`/bin/sh`. Each step prints one line and is skipped when it is already done, so the command can be run again at
any point, on a half-done Mac too. A failed step stops the run with its name; rerun to resume.

1. **args**: `<owner/repo> <host> [<gh-scopes>]`, or the usage.
2. **lix**: installs Lix with its installer, unless `/nix/var/nix/profiles/default/bin/nix` exists.
3. **tools**: gnupg, pinentry-mac, git, gh and openssh from nixpkgs, so nothing needs the Command Line Tools.
4. **card**: the YubiKey must hold the authentication key `3538 41B7 F1A1 4040 9E29 37C0 FA53 E7E5 54B9 DDCC`.
5. **agent**: unless SSH to GitHub already works, a temporary gpg-agent with SSH support (flags only, no
   `gpg-agent.conf`). SSH uses it and GitHub's published host key, kept in a temporary directory; nothing is
   written to `~/.ssh`. The YubiKey PIN is asked in a window.
6. **credential**: unless the keychain has a github.com credential, `gh auth login` with `<gh-scopes>` (pick the account this
   Mac uses), then its token goes into the keychain. Whatever gh writes to git's global config is thrown away, so
   there is no `~/.gitconfig`.
7. **clone**: clones `<owner/repo>` to `~/Projects/<repo>` over SSH. An existing clone is fetched and
   fast-forwarded only when it is clean on its default branch; otherwise it is left alone and what is checked
   out is built.
8. **etc**: before the first switch only, moves `/etc/nix/nix.conf`, `/etc/nix/nix.custom.conf`, `/etc/shells`,
   `/etc/zshrc` and `/etc/bashrc` to `<file>.before-nix-darwin` (with sudo) unless they are nix-darwin's links.
9. **switch**: `nix run .#build-switch -- <host>` in the clone (sudo asks for the password to activate).
10. **handover**: stops the temporary agent and starts Home Manager's. What is left is in the repo's README,
    "After the bootstrap".

The script holds no secrets: the key fingerprint and GitHub's host key are public. It is tested with stub
commands (`test/run`) and shellcheck in CI.
