# Review and ship changes

These commands review the changes before you commit or merge them.

## Review the code

| Command | Aliases | Description |
|---------|---------|-------------|
| `/diff` | | Show the changes in the working tree, including the edits from Claude |
| `/code-review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [--max-findings n\|all\|default] [pr#\|branch\|path]` | `/review` | Skill. Find correctness bugs in the current diff, or in a PR, branch or path |
| `/ultrareview [PR or branch]` | | Run a deep multi-agent review in a cloud sandbox. Same as `/code-review ultra` |
| `/simplify [target]` | | Skill. Four agents look for reuse, simplification, efficiency and abstraction level, then apply the fixes. It does not look for bugs |
| `/security-review` | | Find security problems in the diff between your branch and the default branch of `origin` |

### `/code-review` options

| Option            | Description                                                         |
|-------------------|---------------------------------------------------------------------|
| `low` to `max`    | Effort level. With no level, Claude Code uses the last level that you typed |
| `ultra`           | Run the deep review in the cloud                                    |
| `--fix`           | Apply the findings to the working tree                              |
| `--comment`       | Post the findings on the GitHub PR or the GitLab merge request      |
| `--max-findings`  | Set the maximum number of findings                                  |

Examples:

```shell
/code-review
/code-review high 1234
/code-review medium --fix
```

## Run the application

| Command               | Description                                                                         |
|-----------------------|-------------------------------------------------------------------------------------|
| `/run`                | Skill. Start and use the app of the project to see a change working                 |
| `/verify`             | Skill. Build and run the app to make sure that a change does what it must do        |
| `/run-skill-generator`| Skill. Write a project skill that teaches `/run` and `/verify` how to build and start the app |

## Pull requests in the cloud

| Command               | Description                                                                         |
|-----------------------|-------------------------------------------------------------------------------------|
| `/autofix-pr [prompt]`| Start a cloud session that pushes fixes for CI failures and review comments on the PR of the current branch |
