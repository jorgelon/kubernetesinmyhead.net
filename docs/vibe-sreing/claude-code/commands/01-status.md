# See the status

These commands show the state of the session, the context window and your plan usage.

## Session and client status

| Command          | Aliases | Description                                                                                  |
|------------------|---------|----------------------------------------------------------------------------------------------|
| `/status`        |         | Open the Settings interface on the Status tab: version, model, account and connectivity. It works while Claude responds |
| `/help`          |         | Show help and the available commands                                                         |
| `/release-notes` |         | Show the changelog in a version picker. The notes do not go into the conversation            |
| `/recap`         |         | Generate a one-line summary of the current session                                           |
| `/diff`          |         | Show the changes in the working tree, including the edits from Claude                        |

## Context window

| Command                         | Description                                                                         |
|---------------------------------|-------------------------------------------------------------------------------------|
| `/context [all]`                | Show the context usage as a colored grid, with suggestions. `all` expands the per-item list |
| `/autocompact [auto\|<tokens>]` | Set how full the context gets before the automatic compaction, for example `500k`   |
| `/skill-doctor`                 | Show the context cost of each skill and how often you use it                        |

## Usage, costs and plan

| Command               | Aliases           | Description                                                                 |
|-----------------------|-------------------|-----------------------------------------------------------------------------|
| `/usage`              | `/cost`, `/stats` | Show session cost, plan usage limits and activity stats. `/stats` opens the Stats tab |
| `/insights`           |                   | Generate an HTML report about your recent sessions on this machine         |
| `/team-onboarding`    |                   | Generate an onboarding guide for a teammate from your last 30 days of usage |
| `/rate-limit-options` |                   | When a usage limit blocks you, show the options: wait, add credits or upgrade |
| `/usage-credits`      |                   | Configure usage credits, or ask your admin for credits. Old name: `/extra-usage` |
| `/upgrade`            |                   | Open the upgrade page to change to a higher plan                           |
| `/passes`             |                   | If your account is eligible, share a free week of Claude Code with friends |

## Learn the features

| Command    | Description                                                    |
|------------|----------------------------------------------------------------|
| `/powerup` | Learn the Claude Code features with short interactive lessons |
