# Integrations

These commands connect Claude Code to other tools: MCP servers, IDEs, GitHub, Slack, the browser, other devices and the cloud.

## MCP servers

| Command | Description |
|---------|-------------|
| `/mcp [reconnect (<server>\|all)\|enable\|disable [<server>\|all]]` | Manage the MCP server connections and OAuth. With no argument, open the interactive list. `reconnect all` tries again all servers that failed |

See also [Manage MCP servers](../manage-mcp.md).

## IDE and browser

| Command                    | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| `/ide`                     | Manage the IDE integrations and show their status                           |
| `/chrome`                  | Configure Claude in Chrome                                                  |
| `/claude-in-chrome [task]` | Skill. Claude does a task in your browser, for example test a page or read console logs |

## GitHub and Slack

| Command               | Description                                                                         |
|-----------------------|-------------------------------------------------------------------------------------|
| `/install-github-app` | Install the Claude GitHub App on a repository. Optionally set up the GitHub Actions workflows and secrets. Only github.com |
| `/install-slack-app`  | Install the Claude Slack app. A browser opens for the OAuth flow                    |
| `/autofix-pr [prompt]`| Start a cloud session that watches the PR of the current branch and pushes fixes for CI failures and review comments. It requires the `gh` CLI |
| `/web-setup`          | Connect your GitHub account for cloud sessions with your local `gh` credentials     |

## Other devices and the cloud

| Command           | Aliases          | Description                                                                 |
|-------------------|------------------|-----------------------------------------------------------------------------|
| `/remote-control` | `/rc`            | Make this session available from claude.ai, so you can continue it from a different device |
| `/teleport`       | `/tp`            | Get a cloud session into this terminal: the branch and the conversation     |
| `/remote-env`     |                  | Choose the default cloud environment for the cloud sessions that you start from the CLI |
| `/desktop`        | `/app`           | Continue this session in the Claude Code Desktop app. macOS or x64 Windows only |
| `/mobile`         | `/ios`, `/android` | Show a QR code to download the Claude mobile app                          |

## Plugins and skills

| Command                     | Description                                                                 |
|-----------------------------|-----------------------------------------------------------------------------|
| `/plugin [subcommand]`      | Manage plugins. Subcommands include `list`, `install`, `enable` and `disable` |
| `/reload-plugins [--force]` | Reload the active plugins without a restart. If the reload makes the prompt cache invalid, Claude Code skips it unless you add `--force` |
| `/plugin-authoring`         | Load the reference that Claude uses to write a mod (a plugin of function hooks) |
| `/skills`                   | List the available skills. `t` sorts by token count, `Space` changes the visibility of a skill |
| `/reload-skills`            | Scan the skill directories again to load new or changed skills              |

## Claude Design

| Command              | Description                                                                         |
|----------------------|-------------------------------------------------------------------------------------|
| `/design-login`      | Authorize design system access for `/design-sync` with your claude.ai account       |
| `/design-sync [hint]`| Skill. Convert the React design system of your repo and upload it to Claude Design   |
