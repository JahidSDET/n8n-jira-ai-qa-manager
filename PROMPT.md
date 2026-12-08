# Prompt: build the AI QA Manager (Jira Defect Intelligence) workflow in n8n

Paste everything inside the box below into Claude. It assumes Claude has the n8n-skills installed and an n8n MCP server connected to your n8n instance. Change the values in the "My settings" block first, or leave the placeholders and fill them in inside n8n later.

```text
You have the n8n skills and an n8n MCP server connected to my n8n instance. Use them to build, validate and save a workflow for me. Before writing anything, check which MCP tools you have, read the workflow SDK / node reference they offer, and look up each node type so the parameters match my n8n version. Do not guess node parameters.

Workflow name: "AI QA Manager - Jira Defect Intelligence (Claude)"

Goal: every morning, pull the open bugs from one Jira project, have Claude judge the overall risk and pick one action, and email the right people an HTML report.

My settings (put these in a Set node so I can change them in one place):
- jiraProjectKey: YOUR_PROJECT_KEY
- jiraBaseUrl: https://YOUR_DOMAIN.atlassian.net
- teamEmail: team@example.com
- managerEmail: manager@example.com

Build these nodes, in this order:

1. "Daily 9 AM Trigger": Schedule Trigger, every day at 09:00.
2. "Workflow Settings": Set node holding the four settings above, nothing else.
3. "Get Open Jira Bugs": Jira Software node, Issue > Get Many, Jira Cloud, Return All on.
   JQL: project = {{ $json.jiraProjectKey }} AND issuetype = Bug AND status NOT IN (Done, Closed, Resolved) ORDER BY updated DESC
   Fields: summary,status,priority,assignee,labels,created,updated
   Turn on "Always Output Data" in the node settings, so the workflow keeps going when Jira returns zero bugs.
4. "Build Bug List": Code node (run once for all items). Drop empty items, flatten each issue to
   { key, summary, status, priority, assignee (displayName or "Unassigned"), labels, created, updated, url }
   where url = jiraBaseUrl + "/browse/" + key, and return ONE item: { bugCount, bugs[] }.
   All bugs must go to the AI in a single call, not one call per bug.
5. "Any Bugs Found?": IF node, bugCount > 0.
   - False branch: "Send No Open Bugs Email", a Gmail node that sends a short "No open bugs were found in Jira today" HTML email to teamEmail.
6. True branch: "Claude - Analyze and Decide": Basic LLM Chain with
   - an Anthropic Chat Model sub-node ("Claude Sonnet", use the current Claude Sonnet model id)
   - a Structured Output Parser sub-node ("QA Decision Format") with this JSON schema, all fields required:
     overallRisk: enum Critical | High | Medium | Low
     recommendedAction: enum urgent_alert | manager_email | daily_report | all_clear
     summary: string (2-3 sentence executive summary)
     topRisks: array of strings
     reasoning: string
     htmlReport: string (HTML fragment, no html/body tags)
   - User prompt: "Analyze these {{ $json.bugCount }} open Jira bugs and decide the next action." followed by the bugs as pretty-printed JSON.
   - System message: You are an AI QA Manager reviewing daily Jira defect health. Apply these rules in order:
     a. Any blocker, or any bug about production, payments, login/authentication, security or data loss: urgent_alert, Critical.
     b. Otherwise, two or more High/Highest priority bugs: manager_email, High.
     c. Otherwise, normal bugs: daily_report, Medium or Low.
     d. Only duplicates or trivial cosmetic issues: all_clear, Low.
     Write htmlReport with inline styles: a short intro, a table of the bugs (key linked to its url, summary, priority, status, assignee) and a list of the top risks.
7. "Route by AI Decision": Switch node on {{ $json.output.recommendedAction }} with four outputs (urgent_alert, manager_email, daily_report, all_clear) plus a fallback output for anything else.
8. One Set node per route, each keeping the other fields and adding subject and sendTo:
   - "Urgent Alert Email": subject "Critical Jira Defect Alert - Immediate Attention Required", sendTo team + manager
   - "Manager Summary Email": subject "High Risk Jira Defect Summary", sendTo manager
   - "Daily Report Email": subject "Daily Jira Defect Status Report", sendTo team (the fallback output also goes here)
   - "All Clear Email": subject "Daily Jira Report - All Clear", sendTo team
9. "Build HTML Email": Code node (run once for each item). Wrap the result in a simple HTML email: the subject as a heading, risk level, summary, top risks as a list, then htmlReport. For all_clear, just say no critical or high-risk defects were found. Return { sendTo, subject, html }.
10. "Send Report Email": Gmail node, send message, HTML email type, To/Subject/Message from the previous node, attribution off.

Rules:
- Never put API keys, tokens, passwords or real email addresses in the workflow. Create credential placeholders only (Jira Software Cloud API, Anthropic, Gmail OAuth2); I will add the real credentials in the n8n UI.
- Add a sticky note next to Workflow Settings listing the setup steps.
- Validate the workflow with the MCP validation tools and fix every error before saving. Leave it inactive.
- If you can, test both paths with pinned sample data: one run with a login bug (should route to urgent_alert) and one with no bugs (should send the "No open bugs" email).
- When done, give me the workflow link and a short checklist of what I still need to set up in n8n.
```

## What to do after Claude builds it

1. Open the workflow in n8n and replace the four values in **Workflow Settings**.
2. Add three credentials in n8n (Credentials > Add): Jira Software Cloud API (site URL, your Atlassian email, an API token), Anthropic (API key), Gmail OAuth2.
3. Pick each credential in the Jira, Claude and Gmail nodes.
4. Create a test bug in Jira, click **Execute workflow**, check your inbox, then activate it.
