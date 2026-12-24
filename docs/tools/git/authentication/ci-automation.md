# Authentication for CI and automation

Pipelines and servers must not use the token of a person. If that person leaves, the automation stops, and a leaked token gives access to everything the person can see. Use a credential that belongs to the repository, the project or the pipeline.

## Deploy keys and access keys (SSH)

A deploy key is an SSH public key that you add to one repository, not to a user.

| Provider | Name | Access | Notes |
| -------- | ---- | ------ | ----- |
| GitHub | Deploy key | Read only, or read and write | One repository per key. Keys do not expire |
| GitLab | Deploy key | Read only, or read and write | Tied to the user who adds it. Use a service account. Public deploy keys exist on self-managed instances only |
| Bitbucket Cloud | Access key | Read only | Repository or project level |

```shell
ssh-keygen -t ed25519 -N "" -C "deploy-<repository>" -f ./deploy_key
```

Pros: not tied to a person, limited to one repository.
Cons: no expiry, usually no passphrase, and one key per repository on GitHub.

## Deploy tokens and access tokens (HTTPS)

| Provider | Token | Username |
| -------- | ----- | -------- |
| GitLab | Deploy token (scope `read_repository`) | `gitlab+deploy-token-<n>` or a custom name |
| GitLab | Project or group access token | Any non-blank value |
| Bitbucket Cloud | Repository, project or workspace access token | `x-token-auth` |

A GitLab deploy token named `gitlab-deploy-token` is exposed to CI jobs as `CI_DEPLOY_USER` and `CI_DEPLOY_PASSWORD`.

Pros: not tied to a person, scopes and expiry are possible.
Cons: a long-lived secret that you must rotate.

## Short-lived tokens

### GitHub App installation token

A GitHub App gets an installation token that is valid for one hour. The app needs the `Contents` permission.

```shell
git clone https://x-access-token:<token>@github.com/<owner>/<repository>.git
```

Pros: short-lived, not tied to a person, works across repositories of the installation.
Cons: you need code or an action to create the token from the app private key.

### GITHUB_TOKEN in GitHub Actions

GitHub creates `GITHUB_TOKEN` for each job. At the end of the job, the token expires. The maximum is 6 hours on GitHub-hosted runners and 24 hours on self-hosted runners. Set its permissions with the `permissions:` key of the workflow. For other repositories, use a GitHub App token.

### CI_JOB_TOKEN in GitLab CI

```shell
git clone https://gitlab-ci-token:${CI_JOB_TOKEN}@gitlab.example.com/<group>/<project>.git
```

The job token is valid only while the job runs. To read another project, add the source project to the allowlist of the target project. Push is disabled by default. Enable `Allow Git push requests to the repository` in the project to use it. A push with the job token does not start a new pipeline.

Pros: no secret to store or rotate.
Cons: limited to the same GitLab instance, and the allowlist needs maintenance.

## Pass tokens safely in scripts

1. Set `GIT_TERMINAL_PROMPT=0` so that git fails instead of waiting for input.
2. Do not put the token in the remote URL, because the URL is written to `.git/config` and to logs.
3. Do not pass the token with `git -c`. Other users can read the arguments in `/proc/<pid>/cmdline`.
4. Use `--config-env` to read a configuration value from an environment variable instead.
5. Prefer a credential helper over `http.extraHeader`. The git documentation advises against `http.extraHeader` for credentials.

This helper reads the token from an environment variable and never writes it to disk:

```shell
export GIT_TOKEN=<token>
git -c credential.helper='!f() { test "$1" = get && echo "username=x-access-token" && echo "password=${GIT_TOKEN}"; }; f' \
  clone https://github.com/<owner>/<repository>.git
```

The command line contains only the variable name, not the token.

## Links

- [GitHub: Managing deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [GitHub: Authenticating as a GitHub App installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)
- [GitHub: GITHUB_TOKEN](https://docs.github.com/en/actions/concepts/security/github_token)
- [GitLab: Deploy keys](https://docs.gitlab.com/user/project/deploy_keys/)
- [GitLab: Deploy tokens](https://docs.gitlab.com/user/project/deploy_tokens/)
- [GitLab: CI/CD job token](https://docs.gitlab.com/ci/jobs/ci_job_token/)
- [Bitbucket Cloud: Access tokens](https://support.atlassian.com/bitbucket-cloud/docs/using-access-tokens/)
- [Git: Read a value from an environment variable](https://git-scm.com/docs/git#Documentation/git.txt---config-envltnamegtltenvvargt)
