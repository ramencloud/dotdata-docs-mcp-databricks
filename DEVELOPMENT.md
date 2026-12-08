# Development

This page describes how changes reach `main` in this repository: which branches run CI, where CI gets its credentials, and which rulesets protect the branches. It is for maintainers of the Databricks App wrapper. It does not cover deploying the app to a Databricks workspace.

## Branches

The repository is public, so CI credentials must not reach code that anyone with write access can push. Pull requests to `main` come from three kinds of branches:

| Branch | Who can create and push it | CI runs |
|---|---|---|
| `bot/**` | The pull request bot (`ramencloud-ff-pull-request-bot`) only. It opens the bumps of `dotdata-docs-mcp`, for example `bot/bump/main/dotdata-docs-mcp`. | Yes |
| `ramencloud/**` | Members of the `dd-eng-core` team only. Use this prefix for every human change, for example `ramencloud/FF-1234-short-slug`. | Yes |
| Any other branch | Anyone with write access. | No, so a pull request from such a branch cannot merge |

## CI

The `CI` workflow (`.github/workflows/ci.yml`) has one job, `smoke`. The job installs `requirements.txt` with pip on Python 3.11 from the dotdata package index, as Databricks Apps does, and imports `main.py`.

The job reads the index credentials from the `dotdata-index` environment:

- The environment admits only `main`, `bot/**/*` and `ramencloud/**/*`. Jobs from other branches fail at the environment gate.
- The environment holds the secrets `DOTDATA_DOWNLOADS_USERNAME` and `DOTDATA_DOWNLOADS_PASSWORD`.

The workflow runs on `push`, not on `pull_request`. GitHub checks a `pull_request` job against the environment with the ref `refs/pull/<n>/merge`, which the environment does not admit. A required check matches the commit SHA, so the push run of a pull request's head commit satisfies the `smoke` check of that pull request.

## Rulesets

The JSON files in `.github/rulesets/` hold the rulesets of this repository. GitHub does not read them from the repository: a repository admin imports each file under **Settings → Rules → Rulesets → New ruleset → Import a ruleset**. Change a file in the same pull request as the ruleset it describes.

| File | Branches | Rules | Bypass |
|---|---|---|---|
| `main.json` | default branch | pull request with squash merge only, linear history, required check `smoke`, no deletion or force push | repository admins |
| `bot-branches.json` | `bot/**/*` | restrict creations and updates | pull request bot App (ID 5326761) |
| `ramencloud-branches.json` | `ramencloud/**/*` | restrict creations and updates | `dd-eng-core` team |

`main` requires no approving review. Bumps from the pull request bot merge automatically: the approver bot approves the pull request and turns on auto-merge with a squash merge.
