# Credential helpers (HTTPS)

A credential helper is a program that git calls to get, store and erase HTTPS credentials. Git runs `git credential-<name>` and adds the action (`get`, `store` or `erase`) as the last argument.

```shell
git config --show-origin --get-all credential.helper   # list the active helpers and their files
```

## Configuration rules

- You can set several helpers. Git asks them in order. If git has a username and a password that did not expire, it stops.
- An empty value resets the list. Use it to ignore a helper from the system configuration.
- `credential.<url>.helper` limits a helper to one host.
- `credential.useHttpPath true` makes git use the repository path, not only the host, to look up a credential.

```ini
[credential]
    helper =
    helper = cache --timeout 3600
[credential "https://gitlab.com"]
    useHttpPath = true
```

## Built-in helpers

| Helper | Storage | Pros | Cons |
| ------ | ------- | ---- | ---- |
| `cache` | Memory of a local daemon. Default timeout 900 seconds | Nothing on disk | Lost after the timeout or a reboot |
| `store` | Plain text in `~/.git-credentials` | Permanent, simple | Anybody who reads the file gets the token |

```shell
git config --global credential.helper 'cache --timeout=3600'
git credential-cache exit                              # forget all cached credentials
git config --global credential.helper 'store --file ~/.config/git/credentials'
```

The `store` helper saves tokens in plain text. Use it only on machines that only you can access.

### Inline helper

A helper can be a shell function. Git adds the action as `$1`. This example reads the token from a file on `get` only:

```ini
[credential "https://example.com"]
    username = <username>
    helper = "!f() { test \"$1\" = get && echo \"password=$(cat $HOME/.secret)\"; }; f"
```

Pros: the token can come from any source (a file, a vault CLI, an environment variable).
Cons: you write and maintain the script.

## Platform helpers

These helpers store the credential in the keystore of the operating system:

| Platform | Helper | Backend |
| -------- | ------ | ------- |
| macOS | `osxkeychain` | macOS Keychain (included with git from Xcode tools and Homebrew) |
| Windows | `wincred` | Windows Credential Manager |
| Linux | `libsecret` | GNOME Keyring or KWallet through the Secret Service API |

```shell
git config --global credential.helper osxkeychain   # macOS
git config --global credential.helper wincred       # Windows
git config --global credential.helper libsecret     # Linux, after you install the helper
```

Fedora ships the helper as a package: `dnf install git-credential-libsecret`. Debian and Ubuntu do not package it. They ship only the source in `/usr/share/doc/git/contrib/credential/libsecret/`. To build it you need `libsecret-1-dev`, so you need root or a build container.

Pros: tokens are encrypted at rest and unlocked with your login.
Cons: no keyring on servers and over SSH sessions, and you still create and rotate tokens by hand.

## Git Credential Manager

Git Credential Manager (GCM) logs in with OAuth in the browser, so you do not copy tokens. It supports GitHub, GitLab, Bitbucket and Azure Repos, plus generic HTTPS hosts.

Install it on Linux without root from the release tarball:

```shell
tar -xvf gcm-linux_amd64.<version>.tar.gz -C ~/bin
git-credential-manager configure
git config --global credential.credentialStore secretservice
```

Linux has no default store, so you must select one:

| Store | Backend |
| ----- | ------- |
| `secretservice` | GNOME Keyring or KWallet. Needs a desktop session |
| `gpg` | Files encrypted with GPG and `pass`. Works on servers |
| `cache` | The git `cache` daemon. Memory only |
| `plaintext` | Plain files. Not secure |

On a machine without a browser, set `GCM_GITHUB_AUTHMODES=device` to use the device code flow for GitHub. Set `GCM_INTERACTIVE=0` in scripts.

Pros: no manual tokens, MFA support, one tool for many providers.
Cons: a large binary, and on Linux it needs a keyring or a GPG setup.

## git-credential-oauth

git-credential-oauth gets an OAuth token in the browser and stores nothing. Put a storage helper before it. It supports GitHub, GitLab, Bitbucket, Gitea, Forgejo and Gerrit.

```shell
go install github.com/hickford/git-credential-oauth@latest
```

```ini
[credential]
    helper = cache --timeout 21600
    helper = oauth
```

Use `helper = oauth -device` on a machine without a browser. Storage of refresh tokens needs git 2.45 or later.

Pros: small static binary, no token to create.
Cons: you need a second helper to keep the token.

## Provider CLIs

```shell
gh auth login && gh auth setup-git                                                    # GitHub CLI
glab auth login --hostname gitlab.com --web --setup-git-credential-helper             # GitLab CLI
```

Pros: one login for the CLI and for git, and `glab` refreshes OAuth tokens.
Cons: one provider per tool.

## Links

- [git-credential](https://git-scm.com/docs/git-credential)
- [gitcredentials](https://git-scm.com/docs/gitcredentials)
- [Git Credential Manager: Install](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/install.md)
- [Git Credential Manager: Credential stores](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md)
- [git-credential-oauth](https://github.com/hickford/git-credential-oauth)
- [gh auth setup-git](https://cli.github.com/manual/gh_auth_setup-git)
- [glab auth login](https://docs.gitlab.com/cli/auth/login/)
