# Multiple accounts on one machine

A provider identifies you by the key or the token, not by `user.email`. If you have a work account and a personal account on the same provider, you must tell git which credential to use for each repository.

## SSH host aliases

Create one alias per account in `~/.ssh/config`. Each alias points to the real host and to its own key:

```txt
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes

Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
```

Use the alias in the remote URL:

```shell
git clone git@github-work:<organization>/<repository>.git
ssh -G github-work | grep -E '^(hostname|identityfile) '   # show the resolved configuration
```

Do not put an `IdentityFile` line outside a `Host` block. SSH then offers that key for every host, and `IdentitiesOnly` does not prevent it.

Pros: clear and visible in each remote URL.
Cons: the URLs are not the standard ones, so copied clone commands need a manual change.

## Key per repository

Set the SSH command for one repository:

```shell
git config core.sshCommand "ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes"
```

Set it for one command only:

```shell
GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes" git clone git@github.com:<organization>/<repository>.git
```

`GIT_SSH_COMMAND` has priority over `core.sshCommand`. If you add `-F /dev/null`, SSH ignores your whole `~/.ssh/config`.

Pros: standard remote URLs.
Cons: easy to forget on a new clone.

## Identity per directory

If a condition is true, `includeIf` loads an extra configuration file. Keep all work repositories under one directory:

```ini
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

```ini
# ~/.gitconfig-work
[user]
    email = you@company.example
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes
```

You can also match on the remote URL, independent of the directory:

```ini
[includeIf "hasconfig:remote.*.url:git@github.com:<organization>/**"]
    path = ~/.gitconfig-work
```

`gitdir:` needs the trailing slash to match all subdirectories. If the first clone uses the wrong key, set `GIT_SSH_COMMAND` on the clone command.

```shell
git config --show-origin user.email   # show which file sets the value
```

Pros: the commit email and the key change together, with no per-repository steps.
Cons: it depends on the directory layout or on the remote URL.

## HTTPS with two accounts

By default a credential helper stores one credential per host. Use one of these configurations:

```ini
# Store credentials per repository path, not per host
[credential "https://github.com"]
    useHttpPath = true

# Select the account by organization
[credential "https://github.com/<work-organization>"]
    username = <work-username>
```

You can also add the username to the remote URL, without the token:

```shell
git remote set-url origin https://<work-username>@github.com/<organization>/<repository>.git
```

Git Credential Manager then asks which account to use and stores one credential per user.

Pros: works with every helper.
Cons: with `useHttpPath`, you log in once per repository.

## Links

- [Git: Conditional includes](https://git-scm.com/docs/git-config#_conditional_includes)
- [gitcredentials](https://git-scm.com/docs/gitcredentials)
- [GitLab: Use different accounts on a single GitLab instance](https://docs.gitlab.com/user/ssh_advanced/)
