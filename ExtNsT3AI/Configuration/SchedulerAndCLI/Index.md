---
title: "Schedulers & CLI"
description: "All TYPO3 Scheduler tasks and console commands used by T3AI 14.7.0 and AI Foundation 2.0.6: what each task does, how to add it, recommended frequency, cron setup, the Scheduler & CLI overview, and troubleshooting."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Scheduler"
  - "CLI"
  - "Cron"
sidebarTitle: "Schedulers & CLI"
---

Some T3AI jobs are too large to run immediately, for example translating 50 pages at once. These jobs are added to a waiting list (a "queue"). The **Scheduler**, TYPO3's built-in task runner, then processes the list in the background.

Most T3AI features work **without** the Scheduler. You only need it for the cases below.

| Feature | Needs the Scheduler? | What happens without it |
|---|---|---|
| Mass Translation and Mass SEO | **Yes** | Pages are added to the queue but stay **Pending** and are never processed |
| SEO and Translation reports | **Optional** | Reports stay empty until you click **Rescan**. A scheduled **Site scan** keeps them up to date automatically |
| Ask AI Agent, Pages starters, record translation, images | **No** | Works normally |
| AI Crawlers (`llms.txt`, Markdown pages, bot logging) | **No** | Works normally. A maintenance task is recommended to delete old logs |

## How it works

1. Your server starts the TYPO3 Scheduler every few minutes. This is called a **cron job**. Your hosting company or developer sets it up once.
2. The Scheduler checks which tasks are due and runs them.
3. Each **task** does one job, for example *check all pages* or *translate the waiting pages*.
4. **AI Foundation > Scheduler & CLI** shows all AI tasks in one place.

If step 1 is missing, nothing runs. AI Assistant then says **Scheduler not scheduled**.

## Check the overview

1. Open **AI Universe > AI Foundation > Scheduler & CLI**.
2. At the top you see **Total Commands**, **Scheduled Tasks**, **Active Tasks** and **Failing Tasks**.
3. The list **Scheduled Tasks** shows each task with its next and last run and its **Status**.
4. Use the filter **All / Enabled / Disabled / Failing** to find problems.

![Scheduler & CLI overview in AI Foundation](./images/scheduler-cli.webp)

No tasks yet? You see *No AI Universe scheduler tasks found yet*. Click **Add Scheduler Task**.

## Add a task

1. In **Scheduler & CLI**, click **Add Scheduler Task**. (Or open **Administration > Scheduler** and click **+**.)
2. Open the category **T3af** and pick the task, for example **T3AI: Site scan**.
3. **Type**: choose **Recurring** (repeats automatically).
4. **Frequency**: how often it runs. `3600` = every hour. `0 2 * * *` = every night at 2:00.
5. Fill in any fields the task shows (for example the start page of your site).
6. For waiting-list tasks, untick **Allow parallel execution**.
7. Click **Save and close**. The task now shows **Enabled**.

![New task dialog with the T3af category](./images/scheduler-add.webp)

| Task setting | When on | When off |
|---|---|---|
| **Disable** (task) | The task never runs | The task runs on its timetable |
| **Allow parallel execution** | A new run may start while the last one is still busy. Can do the same page twice | A new run waits for the last one. Recommended for waiting lists |

## Which features require the Scheduler?

Not every T3AI feature depends on the Scheduler. Use this table to decide what to schedule.

| Feature / action | Scheduler required? | What runs the work |
|---|---|---|
| **Ask AI Agent**, Pages starters, Generate or find image, text-editor AI buttons, Translate with T3AI on records | **No** | Runs immediately in the backend |
| **SEO & AI answers** scores and checks | **No for a single page** / **Yes for the whole site on a timetable** | **Rescan** fills one page now. **T3AI: Site scan** keeps the site report populated |
| **Translation coverage** grid | **No for a single page** / **Yes for the whole site on a timetable** | Same as above: coverage uses stored scan page results; **Rescan** or **T3AI: Site scan** fills them |
| **Page module insights strip** | **No for a single page** / **Yes for recurring site scores** | Shows *No scan yet* until **Rescan** or **T3AI: Site scan** has run |
| **Pages** tab (create page, blog, news, page tree) | **No** | Opens the AI Agent; no scan data required |
| **Fix** / **Translate** for a small selection (up to 25 items) | **No** | Drafts in the AI Agent for review |
| **Translate N missing**, Mass Translation queue, Bulk Re-translate | **Yes** | **T3AF: Bulk Translate (queue)** / **T3AF: Bulk Re-translate (queue)** |
| **Mass Optimize SEO** / large **Fix selected** (more than 25 pages) | **Yes** | **T3AF: Mass SEO Optimization (queue)** |
| **AI Crawlers** `llms.txt`, Markdown pages, request logging, Control | **No** | Served and logged on request after the site set and settings are enabled |
| **AI Crawlers** log retention and Activity rollups over time | **Recommended** | **T3AI Crawlers maintenance** purges old logs and rebuilds Activity aggregates |
| AI Logs / Agent chat clean-up | **Recommended** | Console clean-up commands (see below) |

<Note>
**Pages** starter cards do not depend on Site scan. Site scan feeds **SEO & AI answers**, **Translation coverage**, and the **Page module insights** scores — not page creation.
</Note>

## Which tasks you need

| Task | What it does for you | Needed? | How often |
|---|---|---|---|
| <a id="site-scan"></a>**T3AI: Site scan** | Checks site pages and stores scores for **SEO & AI answers**, **Translation coverage**, and **Page module insights** | **Recommended for production.** Without a scan (scheduled or **Rescan**): *No scan yet* / empty coverage. Not required for Pages starters or Ask AI Agent | Every night |
| <a id="bulk-translate"></a>**T3AF: Bulk Translate (queue)** | Translates pages waiting in the Mass Translation list | If you use **Translate N missing** or Mass Translation | Every 5–15 minutes |
| **T3AF: Bulk Re-translate (queue)** | Updates translations that are out of date | If you use re-translation | Every 15–60 minutes |
| <a id="mass-seo-optimization"></a>**T3AF: Mass SEO Optimization (queue)** | Writes SEO texts for pages waiting in Mass Optimize SEO | If you use Mass Optimize SEO | Every 5–15 minutes |
| <a id="ai-crawlers"></a>**T3AI Crawlers maintenance** | Purges old crawler visit logs and rebuilds **Activity** aggregates (optional AI summaries with `--summaries`) | **Recommended** if you use AI Crawlers logging; not required for `llms.txt`, Markdown, or basic visit logging | Every day |
| Other *T3AI Crawlers* tasks | Extra jobs for AI Crawlers (see the developer section below) | Optional | – |

<Warning>
**Pages stay "Pending" without Bulk Translate.** *Translate N missing* only adds pages to the list. Nothing is translated until **T3AF: Bulk Translate (queue)** runs. The same is true for Mass Optimize SEO.
</Warning>

![TYPO3 Scheduler with T3af tasks](./images/scheduler.webp)

### <a id="maintenance-and-cleanup"></a>Clean-up jobs

| Job | What it does | Needed? |
|---|---|---|
| Clean AI logs | Deletes old entries in **AI Logs** (older than 90 days) | Recommended, daily |
| Clean AI Agent chats | Deletes old, unused AI Agent conversations | Recommended, daily |

Add them as a task of type *Execute console command* (see the developer section).

## Minimum setup

1. The cron job on the server (ask your host) — without it, no scheduled task runs.
2. **T3AI: Site scan** – every night, so SEO and Translation reports stay populated (you can still use **Rescan** for one page).
3. **Bulk Translate** / **Bulk Re-translate** and **Mass SEO Optimization** – every 5–15 minutes, only if you use those queues.
4. **T3AI Crawlers maintenance** – daily, if you use AI Crawlers logging and want log retention and Activity rollups kept tidy.
5. The two clean-up jobs – daily (recommended hygiene, not required to use AI features).

## Good to know

| You see | What to do |
|---|---|
| **No scan yet** | Add the Site scan task, or click **Rescan** on the page |
| **Scheduler not scheduled** | The cron job is missing. Ask your host |
| Task status **Failing** | Click the task to see the error. Then check **AI Logs** |
| The waiting list does not get shorter | Check the task is **Enabled** and *Allow parallel execution* is off |
| Many AI requests at night | Background jobs use AI credits. Run them less often |

After upgrading from 14.6: your old Mass SEO and Mass Translation tasks keep working. Add **T3AI Crawlers maintenance** if you use AI Crawlers. See the [Upgrade guide](/en/latest/ExtNsT3AI/UpgradeGuide/Index).

<AccordionGroup>
<Accordion title="For developers / admins">
**Cron job** (every 5 minutes, replace the paths):

```bash
# Composer installation
*/5 * * * * /usr/bin/php /var/www/project/vendor/bin/typo3 scheduler:run

# Non-Composer installation
*/5 * * * * /usr/bin/php /var/www/project/public/typo3/sysext/core/bin/typo3 scheduler:run
```

On a local DDEV test site: `ddev exec vendor/bin/typo3 scheduler:run`. On TYPO3 13, use the task *Execute console commands* and pick the command.

**Task commands**

| Task | Command | Notes |
|---|---|---|
| T3AI: Site scan | `t3af:scan:site` | `--root=1` for the site root |
| T3AF: Bulk Translate (queue) | `t3af:bulk:translate` | `--batch-size`, `--limit` |
| T3AF: Bulk Re-translate (queue) | `t3af:bulk:retranslate` | |
| T3AF: Mass SEO Optimization (queue) | `t3af:bulk:seo-optimize` | `--fields`, `--limit`, `--dry-run`, provider |
| T3AI Crawlers maintenance | `t3ai:crawlers:maintain` | Deletes logs older than `crawlers.log.retentionDays` (default 7), rebuilds Activity; `--summaries` fills summaries |
| T3AI Crawlers: Rebuild activity | `t3ai:crawlers:aggregate` | Optional, hourly |
| T3AI Crawlers: Rebuild llms.txt cache | `t3ai:crawlers:build` | Optional, after big content changes |
| T3AI Crawlers: Purge logs | `t3ai:crawlers:purge` | Optional, weekly |
| T3AI Crawlers: Refresh operators | `t3ai:crawlers:refresh-operators` | Needs `crawlers.operatorListUrl` |
| T3AI Crawlers: Fill summaries | `t3ai:crawlers:summaries` | Drafts only, uses AI credits |

**Console commands**

| Command | What it does | When |
|---|---|---|
| `t3af:ai-logs:cleanup` | Deletes AI log entries older than `--days` (default 90) | Daily |
| `t3af:agent:conversations:cleanup` | Cleans up old AI Agent conversations | Daily |
| `t3af:mcp:cleanup` | Removes expired MCP tokens and logs | Weekly, if MCP is used |
| `t3af:ailabel:audit` / `t3af:ailabel:export` | AI Label coverage check / export | Optional |
| `t3af:agent:index-tools` | Rebuilds the AI Agent tool index | After installing or updating extensions |
| `t3af:glossary:remove` | Deletes all glossary entries (`--yes` skips the question) | By hand only |
| `t3af:agent:eval`, `t3af:mcp:serve` | Agent test scenarios, MCP server over stdio | Developers only |

**Run by hand**

```bash
vendor/bin/typo3 list t3af
vendor/bin/typo3 list t3ai
vendor/bin/typo3 help t3af:scan:site
vendor/bin/typo3 t3af:scan:site --root=1
vendor/bin/typo3 t3af:bulk:translate --batch-size=10 --limit=10
vendor/bin/typo3 t3af:bulk:seo-optimize --fields=metaTitle,metaDescription --limit=20 --dry-run
vendor/bin/typo3 scheduler:run --task=<taskUid> -f
```

Non-Composer: replace `vendor/bin/typo3` with `php typo3/sysext/core/bin/typo3`.
</Accordion>
</AccordionGroup>

Related: [AI Usage, Logs & Label](/en/latest/ExtNsT3AI/Configuration/AIUsageAndLogs/Index) · [Translation](/en/latest/ExtNsT3AI/Translation/Index) · [Mass Optimize SEO](/en/latest/ExtNsT3AI/MassSEO/Index) · [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index)
