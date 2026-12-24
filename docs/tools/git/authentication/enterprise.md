# Enterprise authentication options

## SSH certificate authorities

An SSH certificate is a public key that a certificate authority (CA) signed. The CA is a key pair that your organization controls. You upload the CA public key to the provider. Then any user certificate that the CA signed gives access, and you do not upload user keys.

| Provider | Availability | Rules |
| -------- | ------------ | ----- |
| GitHub | Enterprise Cloud, at organization or enterprise level | New CAs (since 2024-03-27) must issue certificates valid for less than 366 days |
| GitLab.com | Premium and Ultimate, top-level groups, enterprise users only | The certificate principal must include `git`. OpenSSH 10.3 and later rejects certificates without a principal |

Sign a user key with the CA:

```shell
# GitHub: the extension maps the certificate to a GitHub user
ssh-keygen -s ./ca -V +1d -I <key-id> -O extension:login@github.com=<github-username> ./user.pub

# GitLab: the principal must be git
ssh-keygen -s ./ca -V +1d -I you@example.com -n git ./user.pub
```

Make sure that you know these limits before you start:

- You cannot revoke one certificate. If you remove the CA, all its certificates stop working. Keep the validity short.
- If GitHub requires certificates, users clone with a special URL that contains the organization ID.
- If GitLab enforces SSH certificates for a group, regular users also lose HTTPS access with tokens.

Pros: short-lived credentials, central control, no user keys on the provider.
Cons: you must run and protect the CA, and you need an enterprise tier.

## Azure Repos with Entra ID

Azure DevOps accepts PATs, but Microsoft recommends Microsoft Entra ID tokens. Git Credential Manager logs in with Entra ID in the browser and refreshes the token.

```shell
git-credential-manager configure
git clone https://dev.azure.com/<organization>/<project>/_git/<repository>
```

For automation, use a service principal or a managed identity with an Entra ID token, not a PAT.

If you still use PATs, follow these rules:

1. Create organization-scoped PATs. Global PATs (valid for all organizations) are being retired.
2. Do not put a PAT in the remote URL.
3. Pass the PAT as the password. The username can be any value.

Pros: the same login and MFA policies as the rest of Microsoft 365, no long-lived secrets.
Cons: tied to Azure DevOps and to GCM for interactive use.

## Links

- [GitHub: About SSH certificate authorities](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-git-access-to-your-organizations-repositories/about-ssh-certificate-authorities)
- [GitLab: Manage group SSH certificates](https://docs.gitlab.com/user/group/ssh_certificates/)
- [Azure DevOps: Personal access tokens](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate)
- [Git Credential Manager: Azure Repos](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/azrepos-users-and-tokens.md)
