# AI QA Manager for n8n (Jira + Claude)

A daily n8n workflow that reads your open Jira bugs, has Claude rate the risk and pick what to do,
and emails the right people an HTML report. Built with Claude.

![Workflow run](assets/workflow-run.gif)

## What it does

Every morning at 9:00 it:

1. Pulls every open **Bug** from one Jira project.
2. Sends them all to **Claude** in a single call. Claude returns a fixed JSON decision: overall risk,
   one of four actions, a summary, the top risks and an HTML bug table.
3. Routes on that action with a **Switch**:

| Action | When | Email goes to |
|---|---|---|
| `urgent_alert` | Any blocker, or a bug about production, payments, login, security or data loss | Team + manager |
| `manager_email` | Two or more High/Highest priority bugs | Manager |
| `daily_report` | Normal bugs (also the fallback for anything unexpected) | Team |
| `all_clear` | Only duplicates or trivial cosmetic issues | Team |

4. Sends the report with **Gmail**. If Jira has no open bugs, it skips the AI and sends a short
   "No open bugs" email instead.

## Nodes

```
Daily 9 AM Trigger
 → Workflow Settings      Set: Jira project key, Jira site URL, team + manager emails
 → Get Open Jira Bugs     Jira Software, Issue > Get Many (Always Output Data on)
 → Build Bug List         Code: all bugs → one item { bugCount, bugs[] }
 → Any Bugs Found?        IF bugCount > 0
     ├─ false → Send No Open Bugs Email (Gmail)
     └─ true  → Claude - Analyze and Decide
                  Basic LLM Chain + Anthropic Chat Model (Claude Sonnet)
                  + Structured Output Parser (JSON schema)
                → Route by AI Decision (Switch, 4 outputs + fallback)
                → Urgent Alert / Manager Summary / Daily Report / All Clear (Set: subject, recipients)
                → Build HTML Email (Code)
                → Send Report Email (Gmail)
```

Jira, Claude and both Gmail nodes retry 3 times, 5 seconds apart. The workflow time zone is
`America/New_York`; change it in **Workflow settings**.

## Import it

1. Download [`workflow/ai-qa-manager.json`](workflow/ai-qa-manager.json).
2. In n8n: **Workflows → Add workflow → ⋯ → Import from File** (or paste the JSON onto the canvas).

Requires an n8n version with the AI (LangChain) nodes: Basic LLM Chain, Anthropic Chat Model and
Structured Output Parser.

## Set it up

1. **Workflow Settings** node: replace the placeholders.
   - `jiraProjectKey`: e.g. `QA` if your issues look like `QA-101`
   - `jiraBaseUrl`: `https://your-domain.atlassian.net`
   - `teamEmail`, `managerEmail`
2. **Credentials** (n8n → Credentials → Add), then pick each one in its node:
   - **Jira Software Cloud API**: site URL, your Atlassian email and an
     [API token](https://id.atlassian.com/manage-profile/security/api-tokens) → *Get Open Jira Bugs*
   - **Anthropic**: an API key from the [Anthropic Console](https://console.anthropic.com) → *Claude Sonnet*
   - **Gmail OAuth2** → *Send Report Email* and *Send No Open Bugs Email*
3. Create a test bug in Jira (e.g. "Login fails for valid users"), click **Execute workflow** and check
   your inbox. It should arrive as a Critical alert.
4. Activate the workflow.

The model is set to `claude-sonnet-5-5` in the *Claude Sonnet* node. Switch it to a Haiku model to cut cost.

## Build it yourself with Claude

[`PROMPT.md`](PROMPT.md) is the prompt that has Claude build this workflow for you on your own n8n,
through an n8n MCP server. [`workflow/ai-qa-manager.sdk.ts`](workflow/ai-qa-manager.sdk.ts) is the
n8n Workflow SDK source the workflow was generated from.

![Build steps](assets/build-steps.gif)

## No secrets in this repo

The workflow holds no API keys, tokens or real email addresses. Credentials live only in your n8n
instance. Gitleaks runs on every push (`.github/workflows/secret-scan.yml`) and can run as a
pre-commit hook: `pip install pre-commit && pre-commit install`.
