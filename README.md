# Try Cassis from your own agent

[Website](https://getcassis.com) · [Documentation](https://docs.getcassis.com) · [Contact](https://getcassis.com/contact/)

Cassis is the data context layer that improves with use. Your agent asks Cassis; Cassis answers from definitions that live in a Git repository you own, and stops instead of guessing when a definition is missing.

This walkthrough uses Stallora, a fictional pan-European marketplace: about 37,000 sellers and 1.2M orders on our Snowflake. Nothing touches your own data.

## 1. Ask from your agent (2 minutes)

Sign up at [app.getcassis.com](https://app.getcassis.com). You get your own copy of the Stallora project.

Add Cassis to your agent as an MCP server:

```
https://app.getcassis.com/mcp/
```

In Claude: **Settings → Connectors → Add custom connector**, paste the URL, sign in to Cassis, then approve the connection on the consent page. Any MCP client works the same way; one that cannot open a browser (a Slack bot, an n8n agent) sends an API key as a bearer token instead.

Then ask:

> What is our on-time delivery rate?

A direct answer. `on_time_delivery_rate` is defined in the context, so every agent gets the same number.

> Which sellers are at risk?

**Your agent stops and asks.** Nobody at Stallora has defined "at risk", so Cassis returns the readings it could mean instead of picking one.

> A seller is at risk when it has at least 5 delivered orders and either an on-time delivery rate below 85% or an average review score below 3. A null rate or score never trips its criterion. How many are there?

Your agent sends that definition as the answer to the pending clarification in the same Cassis chat. Cassis returns the count, with your rule. But the rule now lives in this one conversation. The next person gets the same stop, or invents another threshold. Part 2 makes it shared.

## 2. Make it stick (10 minutes)

You need Python 3.10+ and an agent that can edit files and run commands (Claude Code, Cursor, Codex…).

Press **Use this template** at the top of this page, create your repository and clone it. [`cassis/`](cassis) holds the context: six [domains](cassis/domains) as Markdown; [tables](cassis/tables/STALLORA), [joins](cassis/joins.yml) and [metrics](cassis/metrics) as YAML; and [`AGENTS.md`](cassis/AGENTS.md), the guide your agent reads before editing.

In the app, under **Settings → API keys**, create a key. Then:

```bash
cp .env.example .env      # put your key in CASSIS_API_KEY
set -a; . ./.env; set +a
pip install -U "cassis-cli~=4.0"
cassis projects list      # copy the Stallora sandbox project id
cassis context pull --project <id>
git switch -c feat/at-risk-sellers
```

Review the root `AGENTS.md` section that points coding agents to the context design guide. `pull` records the project in `cassis/project.yml`, so later commands need no `--project`. An agent with a shell uses the CLI for context work and the MCP server for questions and feedback. `issues list` and `issues show` both accept `--json` for output it can save to a file.

Now work with your agent, in your clone:

> List the open Cassis issues with `cassis issues list`, then show me the at-risk one with `cassis issues show`.

Your sandbox comes with issues from a fictional team's recent questions. The at-risk issue is the gap you just hit. On your own project, the issues come from your team's questions.

> Add the at-risk definition as a metric, following `cassis/AGENTS.md`. Then prove it answers with `cassis context test -q "How many sellers are at risk?"`. Check the generated SQL against the definition before saving it as a guard with `--save-case --issue <issue-id>`.

Your agent writes `cassis/metrics/at_risk_sellers.yml` and links it from the sellers domain. `context test` asks the question against your local files, before anything is published. The saved guard waits for the issue to be resolved before its entry check runs.

> Run `cassis verify`, review and commit the context files, then publish with `cassis context upload`.

`verify` runs formatting, validation against the warehouse schema and the eval suite. `upload` requires the context files to match a Git commit and publishes that commit to your sandbox. If you want review before publication, follow part 3 instead of uploading here.

Back in your agent, **in a new chat** (each chat stays on the version it started with):

> Which sellers are at risk?

A direct answer, from the shared metric. Every agent connected to this project now gets it.

Confirm the published commit with `cassis status`, then close the at-risk issue with `cassis issues resolve <issue-id> --published`. This direct upload has no pull request description. Follow the command printed by `resolve` to watch the check of the saved case.

## 3. Ship it through review (optional)

On a real team, a context change goes through a pull request like code. This repository is wired for it:

1. In your repository settings, add `CASSIS_API_KEY` as an Actions secret and `CASSIS_PROJECT_ID` as an Actions variable.
2. Commit your change on a branch and open a pull request. Put `Resolves <issue-id>` in its description for each issue the change fixes. [`ontology.yml`](.github/workflows/ontology.yml) validates the change and runs the eval cases the change affects (`cassis eval run --changed`).
3. Merge. [`publish.yml`](.github/workflows/publish.yml) publishes the new version. The upload reads the merged pull request description and resolves matching issues on publication. Confirm the commit with `cassis status` and inspect the checks with `cassis issues show <issue-id>`. If the description was unavailable, resolve the issue manually once you verify the fix is live.

With the Cassis GitHub App connected instead, remove `publish.yml` to avoid two publishers. The App also closes issues named by `Resolves <issue-id>` when it publishes the fix.

## Your data next

See your own agent answer from your metrics and definitions. [Try it on your data](https://getcassis.com/contact/).

## Limits

- The sandbox runs on our Snowflake, and Cassis executes the SQL there. Connecting your own warehouse is not self-serve yet.
- Each signup carries a small inference credit. [Contact us](https://getcassis.com/contact/) if you run out.
