# Authentication with git remotes

Git talks to a remote over one of two transports: SSH or HTTPS. The remote URL selects the transport, and the transport selects the authentication methods that you can use.

| Transport | URL format | Credential |
| --------- | ---------- | ---------- |
| SSH | `git@provider.com:organization/repository.git` | An SSH key pair or an SSH certificate |
| HTTPS | `https://provider.com/organization/repository.git` | A username and a token (passwords are not accepted on most providers) |

## SSH or HTTPS

| Topic | SSH | HTTPS |
| ----- | --- | ----- |
| Secret on the network | No. The private key signs a challenge | Yes. The token is sent inside TLS on each request |
| Expiry | Keys do not expire, except SSH certificates | Most tokens expire (30 days to 1 year) |
| Scope | One key gives the full access of the account | Fine-grained tokens can limit repositories and permissions |
| Firewalls | Port 22 is often blocked. Port 443 alternatives exist | Port 443 works almost everywhere, also through proxies |
| Hardware protection | FIDO2 security keys (`ed25519-sk`) | Only through OAuth helpers and the provider login |
| Same secret for the API | No | Yes. A token also works with the provider REST API |

## Methods

| Method | Transport | Pros | Cons | Use for |
| ------ | --------- | ---- | ---- | ------- |
| [SSH key in an agent](ssh.md) | SSH | No secret on the network, works with every provider | Key file on disk, no expiry, full account access | Daily work on a personal machine |
| [FIDO2 security key](ssh.md#fido2-security-keys) | SSH | The private key cannot leave the device, touch needed | Device must be present, not on Bitbucket Cloud | High security accounts |
| [Password manager agent](ssh.md#ssh-agents-from-password-managers) | SSH | Keys encrypted and synced, approval prompt | Needs a desktop app | Many machines, one key store |
| [Personal access token](https.md) | HTTPS | Expiry and scopes, works behind proxies | A bearer secret, must be stored | Machines where port 22 is closed |
| [OS keystore helper](credential-helpers.md#platform-helpers) | HTTPS | Token encrypted at rest | You create and rotate the token by hand | Desktop with a keyring |
| [Git Credential Manager](credential-helpers.md#git-credential-manager) | HTTPS | OAuth login in the browser, no token to copy, MFA | Large binary, needs a keyring or GPG on Linux | Desktop users of GitHub, GitLab, Bitbucket, Azure Repos |
| [git-credential-oauth](credential-helpers.md#git-credential-oauth) | HTTPS | Small, OAuth tokens only, stores nothing | Needs a storage helper next to it | Light OAuth setup on Linux |
| [Provider CLI helper](credential-helpers.md#provider-clis) | HTTPS | Reuses the `gh` or `glab` login | One provider only | People that already use `gh` or `glab` |
| [Token in the URL or `store`](https.md#ways-to-pass-the-token) | HTTPS | Simple | Plain text on disk | Throwaway machines only |
| [Deploy keys and tokens](ci-automation.md) | Both | Not tied to a person, one repository | No expiry by default, one key per repository | Read access from servers and CI |
| [CI job tokens and app tokens](ci-automation.md#short-lived-tokens) | HTTPS | Short-lived, created per job | Provider specific | Pipelines |
| [SSH certificates](enterprise.md#ssh-certificate-authorities) | SSH | Short-lived, central control | Enterprise tier, you run a CA | Large organizations |

## Decision guide

1. If you work on your own machine and port 22 is open, use an SSH key in an agent.
2. If you need hardware protection on GitHub or GitLab, use a FIDO2 security key.
3. If port 22 is blocked, use SSH over port 443 or HTTPS with Git Credential Manager.
4. If a pipeline needs access, use the CI job token or a GitHub App token, not a personal token.
5. If a server needs read access to one repository, use a deploy key or a deploy token.
6. If you have two accounts on one provider, read [multiple accounts](multiple-accounts.md).

## Manage the remote URL

```shell
git config --get remote.origin.url                                         # show the current URL
git remote set-url origin git@provider.com:organization/repository.git     # switch to SSH
git remote set-url origin https://provider.com/organization/repository.git # switch to HTTPS
git remote add upstream https://provider.com/organization/repository.git   # add a new remote
```

To use SSH for every HTTPS URL of a provider, rewrite the URL in the global configuration:

```shell
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

## Pages in this section

- [SSH](ssh.md): keys, agents, port 443, known hosts, FIDO2 keys
- [HTTPS tokens](https.md): token types per provider and how to pass them
- [Credential helpers](credential-helpers.md): cache, store, keyrings, GCM, OAuth helpers
- [Multiple accounts](multiple-accounts.md): one machine, two identities
- [CI and automation](ci-automation.md): deploy keys, deploy tokens, job tokens
- [Enterprise](enterprise.md): SSH certificate authorities, Azure Repos with Entra ID

## Links

- [Git credentials](https://git-scm.com/docs/gitcredentials)
- [GitHub: About authentication](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
- [GitLab: Use SSH keys](https://docs.gitlab.com/user/ssh/)
- [Bitbucket Cloud: Access tokens](https://support.atlassian.com/bitbucket-cloud/docs/using-access-tokens/)
