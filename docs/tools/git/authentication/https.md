# HTTPS authentication with tokens

Over HTTPS, git sends a username and a password with HTTP Basic authentication. The main providers do not accept the account password for git. You create a token and use it as the password.

## Token types per provider

### GitHub

| Token | Username | Notes |
| ----- | -------- | ----- |
| Fine-grained PAT (personal access token) | Any value | Recommended. One owner, selected repositories, selected permissions. Maximum 50 tokens |
| Classic PAT | Any value | Broad scopes. Still needed for some cases (see below) |

Create tokens at `Settings > Developer settings > Personal access tokens`. A fine-grained PAT expires after 30 days by default. Organizations can set a maximum lifetime and require approval. GitHub removes any PAT that is not used for one year.

Fine-grained PATs cannot yet do these operations, so use a classic PAT for them:

- Push to a repository where you are an outside collaborator
- Push to a public repository where you are not a member
- Access several organizations with one token

### GitLab

| Token | Username | Notes |
| ----- | -------- | ----- |
| Personal access token | Your username | Scopes `read_repository` and `write_repository` |
| Project access token | Any non-blank value | Bound to a bot user of the project |
| Group access token | Any non-blank value | All projects of the group |

Create the personal token at `Edit profile > Access tokens`. The default and maximum lifetime is 365 days. An administrator of a self-managed instance can change the maximum.

### Bitbucket Cloud

App passwords are removed. Creation stopped on 2025-09-09, and the last app passwords stopped working on 2026-07-28. Use one of these tokens:

| Token | Username | Notes |
| ----- | -------- | ----- |
| API token with scopes | Your Bitbucket username, or `x-bitbucket-api-token-auth` | Scopes `read:repository:bitbucket` and `write:repository:bitbucket`. It expires |
| Repository, project or workspace access token | `x-token-auth` | Not tied to a person. Good for automation |

The Atlassian account email is the username for the REST API only, not for git.

If git still sends an old app password, the server answers HTTP 410. Git erases a stored credential only on HTTP 401, so remove the old entry from your credential helper by hand.

### Azure DevOps

A PAT works with any username, including an empty one. For people, Microsoft recommends Entra ID login through Git Credential Manager. If you need a PAT, use an organization-scoped PAT. Global PATs are being retired. See [Enterprise](enterprise.md#azure-repos-with-entra-id).

## Ways to pass the token

### Prompt and credential helper

If no credential is stored, git asks for the username and the password in the terminal. Paste the token as the password. A [credential helper](credential-helpers.md) can then store it.

Pros: the token is not in the repository configuration.
Cons: without a helper, git asks on every fetch and push.

### Token in the remote URL

```shell
git remote set-url origin https://<username>:<token>@provider.com/<organization>/<repository>.git
```

Pros: no extra setup.
Cons: the token is stored in plain text in `.git/config`. It shows in `git remote -v`, in shell history and in the process list. Copies of the repository carry it.

Do not use this method on shared machines or in CI logs.

### .netrc

Git uses libcurl for HTTPS, and libcurl reads `~/.netrc`. Make the file readable only by you:

```txt
machine gitlab.com
login <username>
password <token>
```

```shell
chmod 600 ~/.netrc
```

Pros: other HTTPS tools (curl, pip) read the same file.
Cons: plain text on disk, and libcurl does not refuse a file with wrong permissions. The git contrib helper `git-credential-netrc` can read a GPG-encrypted `~/.netrc.gpg` instead.

### Askpass program

Git asks an external program for the password in this order:

1. `GIT_ASKPASS` environment variable
2. `core.askPass` configuration
3. `SSH_ASKPASS` environment variable
4. The terminal

Set `GIT_TERMINAL_PROMPT=0` to make git fail instead of waiting for terminal input. This is useful in scripts and CI.

## Links

- [GitHub: Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [GitLab: Personal access tokens](https://docs.gitlab.com/user/profile/personal_access_tokens/)
- [GitLab: Project access tokens](https://docs.gitlab.com/user/project/settings/project_access_tokens/)
- [Bitbucket Cloud: API tokens](https://support.atlassian.com/bitbucket-cloud/docs/using-api-tokens/)
- [Bitbucket Cloud: Access tokens](https://support.atlassian.com/bitbucket-cloud/docs/using-access-tokens/)
- [Azure DevOps: Personal access tokens](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)
- [libcurl: CURLOPT_NETRC](https://curl.se/libcurl/c/CURLOPT_NETRC.html)
