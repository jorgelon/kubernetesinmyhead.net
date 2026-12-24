# SSH authentication

SSH authentication uses a key pair. You add the public key to your provider profile. The private key stays on your machine and signs a challenge from the server, so no secret travels over the network.

| Provider | SSH host | Test command |
| -------- | -------- | ------------ |
| GitHub | `github.com` | `ssh -T git@github.com` |
| GitLab.com | `gitlab.com` | `ssh -T git@gitlab.com` |
| Bitbucket Cloud | `ssh.bitbucket.org` | `ssh -T git@ssh.bitbucket.org` |

Bitbucket Cloud moved SSH to `ssh.bitbucket.org`. Since 2026-12-10, `bitbucket.org` refuses SSH connections. HTTPS remotes did not change. Update old remotes:

```shell
git remote set-url origin git@ssh.bitbucket.org:<workspace>/<repository>.git
```

## Key types

| Provider | Recommended type | Notes |
| -------- | ---------------- | ----- |
| GitHub | ECDSA P-384 (`-t ecdsa -b 384`) | RSA 4096 as fallback. RSA keys added after 2021-11-02 must sign with SHA-2 |
| GitLab | Ed25519 | RSA at least 4096 bits. DSA is deprecated |
| Bitbucket Cloud | No preference | Ed25519, ECDSA, RSA (2048 bits or more) |

Ed25519 works on all three providers.

## Create and load a key

1. Create the key and set a passphrase:

    ```shell
    ssh-keygen -t ed25519 -C "you@example.com"
    ```

2. Start the agent and add the key. The agent keeps the decrypted key in memory:

    ```shell
    eval "$(ssh-agent -s)"
    ssh-add ~/.ssh/id_ed25519
    ```

3. Add the public key (`~/.ssh/id_ed25519.pub`) to your provider profile.
4. Test the connection with the command from the table above.

Pros: no secret on the network, every provider and every git tool supports it.
Cons: the key does not expire and it gives the full access of the account. If the key has no passphrase, a copy of the file is enough to use it.

## Per-host configuration

Use `~/.ssh/config` to select a key for each host and to load it into the agent at first use:

```txt
Host github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github
  IdentitiesOnly yes
  AddKeysToAgent yes

Host gitlab.com
  User git
  IdentityFile ~/.ssh/id_ed25519_gitlab
  IdentitiesOnly yes
```

`IdentitiesOnly yes` tells SSH to offer only the listed key. Without it, SSH offers every key in the agent, and the server can close the connection after too many failed keys.

## SSH over port 443

If a firewall blocks port 22, use the provider endpoint on port 443:

| Provider | Host and port | Test command |
| -------- | ------------- | ------------ |
| GitHub | `ssh.github.com:443` | `ssh -T -p 443 git@ssh.github.com` |
| GitLab.com | `altssh.gitlab.com:443` | `ssh -T -p 443 git@altssh.gitlab.com` |
| Bitbucket Cloud | `altssh.bitbucket.org:443` | `ssh -T -p 443 git@altssh.bitbucket.org` |

Redirect the normal host name in `~/.ssh/config`, so the remote URLs do not change:

```txt
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

SSH stores the host key as `[ssh.github.com]:443`, so you accept a new host key at the first connection.

## Known hosts

At the first connection SSH shows the host key fingerprint. Compare it with the fingerprint that the provider publishes before you accept it:

- GitHub: [SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints), or `curl -s https://api.github.com/meta | jq .ssh_key_fingerprints`
- GitLab.com: [SSH host keys fingerprints](https://docs.gitlab.com/user/gitlab_com/#ssh-host-keys-fingerprints)
- Bitbucket Cloud: `https://bitbucket.org/site/ssh`

`ssh-keyscan` trusts any server that answers. If you use it in automation, compare its output with the published fingerprints:

```shell
ssh-keyscan -t ed25519 github.com > /tmp/github.pub
ssh-keygen -l -f /tmp/github.pub
```

## FIDO2 security keys

A FIDO2 key keeps the private key inside a hardware token (for example a YubiKey). Each use needs a touch. GitHub and GitLab accept these keys. Bitbucket Cloud does not. You need OpenSSH 8.2 or later and libfido2.

```shell
ssh-keygen -t ed25519-sk -O resident -O verify-required -C "you@example.com"
ssh-keygen -t ecdsa-sk -C "you@example.com"   # if the device does not support ed25519-sk
ssh-keygen -K                                 # copy resident keys from the device to a new machine
```

`-O resident` stores the key handle on the device. `-O verify-required` asks for the PIN on each use. Not all devices support it.

Pros: the key cannot be copied, and malware cannot use it without a touch.
Cons: you must carry the device, and you need a backup device.

## SSH agents from password managers

| Tool | Configuration |
| ---- | ------------- |
| 1Password | Enable `Settings > Developer > Use the SSH Agent`. Linux: `IdentityAgent ~/.1password/agent.sock`. Not with Flatpak or Snap installs |
| Bitwarden | `export SSH_AUTH_SOCK=$HOME/.bitwarden-ssh-agent.sock` (Snap and Flatpak use other paths) |
| KeePassXC | Not an agent. It adds keys to the running agent. If the database locks, it removes them. Enable `Settings > SSH Agent` |
| gpg-agent | Add `enable-ssh-support` to `~/.gnupg/gpg-agent.conf`, then `export SSH_AUTH_SOCK="$(gpgconf --list-dirs agent-ssh-socket)"` and `gpgconf --launch gpg-agent` |

Pros: keys are encrypted at rest, synced between machines, and each use can need approval.
Cons: you depend on a desktop app, and sandboxed installs often break the socket path.

## Links

- [GitHub: Generate a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [GitHub: Using SSH over the HTTPS port](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port)
- [GitLab: Use SSH keys](https://docs.gitlab.com/user/ssh/)
- [Bitbucket Cloud: Configure SSH](https://support.atlassian.com/bitbucket-cloud/docs/configure-ssh-and-two-step-verification/)
- [ssh-keygen man page](https://man.openbsd.org/ssh-keygen)
- [1Password SSH agent](https://www.1password.dev/ssh/get-started/)
- [Bitwarden SSH agent](https://bitwarden.com/help/ssh-agent/)
