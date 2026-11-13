---
title: "Page module: insights strip & Ask AI Agent"
description: "Use T3AI 14.7.0 where editors work every day: the AI Assistant insights strip in the Page module, SERP Snippet preview, the page tree item Ask AI Agent about this page, and the T3AI menu in page properties."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Page module"
  - "Insights"
sidebarTitle: "Page module & page tools"
---

See how good a page is, and fix it, right where you edit it. No need to open another module.

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3g2x6s0n3fqmuz78brcqp7?utm_source=link" loading="lazy" title="Page level AI Assistance" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## See a page's scores

1. Open **Content > Layout**.
2. Click a page in the page tree.
3. Below the page title you see the **AI Assistant** strip.

![Page module with the AI Assistant insights strip](./images/insights-strip.webp)

| You see | What it means |
|---|---|
| **No scan yet** | The page has not been checked. Click **Rescan** in the full report, or see [Site scan](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan) |
| Scores | **Page score** (out of 100), **SEO** (found in Google?), **Readability** (easy to read?) and **AI answers** (ready to be quoted by ChatGPT & co.?) |
| Translations row | Missing languages, with a button like **Translate German**. See [Translation](/en/latest/ExtNsT3AI/Translation/Index#translate-from-the-page-module) |
| **Open full report** | Opens the full [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index) report |
| **+ Ask AI Agent** | Opens the [AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index) for this page |
| **Hide details** | Makes the strip smaller. It stays small until you open it again |

## Preview the Google result

1. In **Content > Layout**, click the page.
2. Click **SERP Snippet**.
3. See how the title and description look in Google.
4. Close the preview.

Desktop or mobile preview? Set it in the [SEO card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#seo-and-ai-answers).

## Ask the AI about a page

1. Right-click a page in the page tree.
2. Click **Ask AI Agent about this page**.
3. Type a request, for example *Summarize this page*, and click **send**.

![Page tree context menu with Ask AI Agent about this page](./images/new-61-pagetree-contextmenu.webp)

## In the page properties

When you edit a page, the **T3AI** menu at the top offers **Translate with T3AI**. The SEO tools are now in the insights strip and the SEO & AI answers report.

![Page properties with the T3AI docheader menu open](./images/new-90-page-edit-t3ai-menu.webp)

The tab **AI Assistant** in the page properties has these switches:

![Page properties tab AI Assistant](./images/new-90-page-edit-ai-tab.webp)

| Switch | When on | When off |
|---|---|---|
| **Allow Mass-Translate?** | The page can be translated in a mass translation | It is skipped |
| **Allow Auto-Translate?** | Translations update automatically each time you save | Translations only change when you ask |
| **Allow Re-Translation?** | Outdated translations can be translated again | Existing translations are left alone |
| **Activate All Content Elements?** | Translated content is shown on the website right away | Translated content stays hidden until you show it |
| **Allow Recursive Mass-Translate?** | Mass translation also includes the subpages | Only this page |
| **Allow Mass SEO Optimization?** | The page can be included in Mass Optimize SEO | It is skipped |

## Good to know

- On each SEO field (title, description…) you can open **AI suggestions**. You get several options (5 by default). Pick one, then click **Save**. Nothing is saved before that.
- In 14.6.1 there was an **AI Assistant** button and several right-click menus. They are replaced by the strip and **Ask AI Agent about this page**.

Related: [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index) · [Translation](/en/latest/ExtNsT3AI/Translation/Index) · [Ask AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index)
