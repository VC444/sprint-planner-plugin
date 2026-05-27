# sprint-planner

A Claude Code plugin that analyzes a Jira ticket against the current repository and surfaces ambiguities and technical risks **before** sprint planning — the issues you'd otherwise hit mid-sprint.

## What it does

Given a ticket ID, it works through a fixed set of phases:

1. **Fetch** the ticket via the Atlassian MCP (title, description, acceptance criteria, comments, linked tickets).
2. **Ambiguity detection** — concrete, two-way-interpretable gaps in the ticket itself.
3. **Code scoping** — locates the files, functions, and services most likely affected.
4. **Risk analysis** — concurrency, migrations, API contracts, performance, backward compat, test gaps, error handling, hidden coupling — each backed by file/line evidence.
5. **Recent context check** — `git log` on affected files to flag conflict zones with in-flight work.
6. **Output** — a single scannable Markdown report.

It is strictly read-only: it never posts to Jira and never estimates story points.

## Requirements

- The **Atlassian MCP server** must be configured so the ticket can be fetched.
- Run it from inside the **repository** the ticket touches (it analyzes the current working directory's code and git history).

## Usage

```
/sprint-plan PROJ-1234
```

## Install

Add this directory as a plugin via your plugin marketplace, or point Claude Code at the local path. The manifest lives in `.claude-plugin/plugin.json` and the command in `commands/sprint-plan.md`.
