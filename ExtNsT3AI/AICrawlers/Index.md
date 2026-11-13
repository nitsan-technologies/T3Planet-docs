---
title: "AI Crawlers: llms.txt, Markdown & robots.txt"
description: "Publish your TYPO3 site for AI crawlers with T3AI 14.7.0: configure the site set, enable llms.txt, llms-full.txt and Markdown pages, review bot activity, and control crawler access with robots.txt."
keywords:
  - "TYPO3"
  - "T3AI"
  - "llms.txt"
  - "AI Crawlers"
  - "robots.txt"
sidebarTitle: "AI Crawlers"
---

AI assistants like ChatGPT, Claude and Perplexity read websites to answer questions. **AI Crawlers** helps them read your site correctly, and lets you decide which of them may read it at all.

## Frontend capabilities

- **llms.txt** – a short "table of contents" of your site for AI tools, at `/llms.txt`.
- **llms-full.txt** – the text of your pages in one file.
- **Markdown pages** – a clean text-only version of each page, easy for AI to read.
- **Activity** – a list of which AI bots visited which pages.
- **Control** – allow or block each AI bot.

Open it: **AI Universe > AI Assistant**, click your home page in the page tree, then the tab **AI Crawlers**. It has four sub-tabs: **Setup**, **Published pages**, **Activity** and **Control**.

![AI Crawlers tab with Setup, Published pages, Activity and Control](./images/ai-assistant-tab-ai-crawlers.webp)

## Setup

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hqk9g0qfhqmuzfqavfqoq?utm_source=link" loading="lazy" title="Access AI Assistant and Review Crawler Settings" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

**Setup** is a checklist. Each step says *Not yet* until it is done:

1. **Add the site set** – a ready-made settings package for AI Crawlers.
2. **Turn it on** in the site settings.
3. **Check it from the outside** – open `/llms.txt` in your browser.
4. **Register the maintenance Scheduler task (recommended)** – schedule automatic cleanup of old crawler logs and updates to activity aggregates. Click **Open Scheduler**. This task is not required for the frontend features below to work.

### Turn it on

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hfjhx0pc5qmuzm5g89hr8?utm_source=link" loading="lazy" title="Configure AI Crawler Access and Site Sets" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. On **Setup**, click the button to edit the site sets.
2. Add **AI Crawlers (llms.txt / Markdown)**. Click **Save**.
3. Open the site **Settings**, category **AI Crawlers**.
4. Turn on the settings you want (see the table).
5. Click **Save**. Then clear the cache (lightning icon at the top > **Flush all caches**).

| Setting | When on | When off |
|---|---|---|
| **AI Crawlers** (main switch) | All AI Crawlers features below can work | Nothing is published for AI tools; the other switches have no effect |
| **llms.txt** | `/llms.txt` lists your important pages | `/llms.txt` shows "not found" |
| **llms-full.txt** | `/llms-full.txt` holds the text of your pages | Not available |
| **Markdown per-page** | Each page also exists as a text-only version (address ends in `.md`) | No text-only pages |
| **Markdown content negotiation** | AI tools that ask for "text only" automatically get the text version | They get the normal web page |
| **Crawler request logging** | Visits from AI bots are recorded in **Activity** | **Activity** stays empty |
| **Anonymise stored IP addresses** | Visitor IP addresses are shortened before they are stored (better for privacy) | Full IP addresses are stored |
| **Crawler control** | You can allow or block each bot in **Control** and write `robots.txt` | The **Control** tab cannot change anything |

## Frontend output and published pages

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hyf7a0r62qmuzwtc95tn8?utm_source=link" loading="lazy" title="Review AI Crawler Publishing and llms.txt Pages in AI Assistant" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Click **Published pages**. You see which pages are included and which are not.
2. Click **llms.txt** to open the file.
3. In a page row, click **Open** to see the text-only version, or **Edit** to change the page.

These outputs are generated for the public frontend when the corresponding site settings are enabled. No Scheduler run is required to publish them.

## Activity

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3i5yy70rbtqmuz2ayqrd75?utm_source=link" loading="lazy" title="Review and Export AI Crawler Activity" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Click **Activity**. You see which AI bots visited which pages, and when.
2. Choose **From** and **To** dates.
3. Click **Export CSV** to download the list as a spreadsheet.

### Test that Activity records bot visits

You can pretend to be an AI bot to check that visits are recorded.

1. Make sure **llms.txt** and **Crawler request logging** are on (see [Turn it on](#turn-it-on)).
2. Open a terminal (command window) on your computer or the server.
3. Type this command. Replace the address with **your own site address**:

   ```bash
   curl -A 'GPTBot' -sI https://your-site.example/ai/llms.txt
   ```

   On a local DDEV test site, the address looks like `https://your-project.ddev.site/ai/llms.txt`.
4. Go back to **AI Crawlers > Activity** and reload the page. You see a visit from **GPTBot**.

<Note>
`-A 'GPTBot'` makes the visit look like it comes from GPTBot (ChatGPT's bot). Try `ClaudeBot` or `PerplexityBot` too. `-sI` only asks for a short reply, so nothing is downloaded. No entry? Check that both settings are on, clear the cache and try again.
</Note>

## Control

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3ifbnr0rm7qmuziyi7x4op?utm_source=link" loading="lazy" title="Manage AI Crawler Access and robots.txt in AI Assistant" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Click **Control**. Each AI bot company is listed.
2. For each one, choose **allow** or **deny** (block).
3. Click **Write robots.txt**. `robots.txt` is the file that tells bots what they may read.
4. Changed your mind? Click **Restore previous** to go back to the last saved version.

| Choice | What happens |
|---|---|
| **Allow** | The bot may read your site. Your content can appear in its answers |
| **Deny** | `robots.txt` asks the bot to stay away. Well-behaved bots respect this |

## Good to know

- 14.6.1 had a setting *Block AI Scraping/Crawling*. It is replaced by **Control**.
- The SEO report checks **AI crawler access** and **llms.txt**. Turning on AI Crawlers helps you pass these checks.
- Basic AI Crawlers features do not require a Scheduler task. Schedule [AI Crawlers maintenance](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#ai-crawlers) to clean up old visit logs and refresh activity aggregates automatically.

<AccordionGroup>
<Accordion title="For developers / admins">
- Instead of Site Settings you can use the TypoScript constants of the same name.
- Text-only (Markdown) pages need the PHP package `league/html-to-markdown` (installed with Composer).
- Files are served at `/llms.txt` and `/.well-known/llms.txt`. The Markdown suffix is set with `crawlers.markdown.suffix` (default `.md`); clients can also send `Accept: text/markdown`.
- Log retention: `crawlers.log.retentionDays` (default 7). Optional bot list URL: `crawlers.operatorListUrl`.

| Scheduler task | Command | Needed? |
|---|---|---|
| T3AI Crawlers maintenance | `t3ai:crawlers:maintain` | Recommended daily. Deletes old visit logs and rebuilds Activity. With `--summaries` it also writes missing page summaries (uses AI credits). `--site=<identifier>` limits it to one site |
| T3AI Crawlers: Rebuild activity | `t3ai:crawlers:aggregate` | Optional |
| T3AI Crawlers: Rebuild llms.txt cache | `t3ai:crawlers:build` | Optional |
| T3AI Crawlers: Purge logs | `t3ai:crawlers:purge` | Optional |
| T3AI Crawlers: Refresh operators | `t3ai:crawlers:refresh-operators` | Optional |
| T3AI Crawlers: Fill summaries | `t3ai:crawlers:summaries` | Optional, uses AI credits |

Settings card: [AI Crawlers card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#ai-crawlers).
</Accordion>
</AccordionGroup>
