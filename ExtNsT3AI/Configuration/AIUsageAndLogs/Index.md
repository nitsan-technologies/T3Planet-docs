---
title: "AI Usage, AI Logs & AI Label"
description: "Monitor T3AI 14.7.0: AI Usage request log with tokens and cost, AI Logs for errors and changes, the AI Foundation Dashboard, and AI Label for EU AI Act disclosure."
keywords:
  - "TYPO3"
  - "T3AI"
  - "AI Usage"
  - "AI Logs"
  - "AI Label"
sidebarTitle: "AI Usage, Logs & Label"
---

See what your AI use costs, what went wrong, and which content was made with AI.

## AI Usage

1. Open **AI Universe > AI Foundation**.
2. At the right of the tab row, open the **AI Usage** menu and click **AI Usage**.
3. You see every AI request: when, which service, which feature, how many "tokens" (pieces of text the AI read and wrote) and the cost.
4. Use the filters to narrow the list. **Reset** clears them.
5. Click **CSV** to download the list as a spreadsheet.

![AI Usage](./images/ai-usage.webp)

A failed request shows the reason, for example *rate limit* (too many requests in a short time).

## AI Logs

1. In the **AI Usage** menu, click **AI Logs**.
2. You see messages from all AI features: information, warnings and errors.
3. Filter by area (for example Scheduler or SEO) and by level.

![AI Logs](./images/ai-logs.webp)

Old log entries are deleted automatically after 90 days, if the clean-up job runs. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#maintenance-and-cleanup).

## Dashboard

**AI Foundation > Dashboard** gives you a quick health check:

- **Setup Checklist** – what is still missing.
- Provider status – **Active** (working) or **Needs attention**.
- Costs, number of requests and how many succeeded.
- Background tasks ([Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index)).

![AI Foundation Dashboard](./images/af-dashboard.webp)

More: [AI Foundation Dashboard](/en/latest/ExtNsT3AF/Configuration/Dashboard/Index).

## AI Label

EU law (AI Act, Article 50) asks you to be open about content made with AI. **AI Label** helps you with that.

1. Open **AI Foundation > AI Label**.
2. New AI content appears as **Awaiting review**.
3. Check it and click to **confirm** it.
4. If labelling is turned on in **Settings**, visitors see a small "made with AI" note.

![AI Label overview](./images/ai-label.webp)

| Label setting | When on | When off |
|---|---|---|
| Show label in the frontend | Visitors see that the content was made with AI | The label is only stored in the backend |

The tiles show **Confirmed**, **Awaiting review**, **Labelled in frontend** and **Not labelled**. Details: [AI Label in AI Foundation](/en/latest/ExtNsT3AF/Configuration/AILabel/Index).

## Good to know

- In 14.6.1, usage and logs were in the AI Assistant. Now they are in AI Foundation.
