# Content skills and other commands

## Create content

These bundled skills help Claude create documents, designs and code for specific subjects.

| Command                   | Description                                                                         |
|---------------------------|-------------------------------------------------------------------------------------|
| `/artifacts`              | List your artifacts and the shared artifacts. Attach one to the session, open it or copy its link |
| `/artifact-capabilities`  | Skill. Load the reference of runtime capabilities for an artifact, for example connectors or file downloads |
| `/artifact-diagramming`   | Skill. Load the guidance to draw diagrams in artifacts as inline SVG                |
| `/slides [brief]`         | Skill. Make a presentation as a Claude Slides artifact                              |
| `/design [brief]`         | Skill. Draft UI mockups, screen flows or posters as a Claude Design artifact        |
| `/dataviz [request]`      | Skill. Design guidance for charts, graphs and dashboards                            |
| `/claude-api [subcommand]`| Skill. Load the Claude API and Managed Agents reference for the language of your project |
| `/workflow-authoring`     | Skill. Load the reference to write dynamic workflow scripts                         |

The `/claude-api` subcommands are `migrate`, `upgrade`, `managed-agents-onboard`, `prompt-audit`, `cost-optimize`, `build-eval`, `hillclimb` and `preserved-thinking-migration`.

## Fun

| Command     | Description                                       |
|-------------|---------------------------------------------------|
| `/radio`    | Open the Claude FM lo-fi radio in your browser    |
| `/stickers` | Order Claude Code stickers                        |

## Removed commands

| Command        | Replacement                                                       |
|----------------|-------------------------------------------------------------------|
| `/pr-comments` | Removed in v2.1.91. Ask Claude to show the PR comments            |
| `/vim`         | Removed in v2.1.92. Use `/config` and then Editor mode            |
| `/ultraplan`   | Removed. Use plan mode                                            |
