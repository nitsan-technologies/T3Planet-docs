---
title: "What changed in T3AI 14.7.0"
description: "Key changes in T3AI 14.7.0 and AI Foundation 2.0.6 compared with T3AI 14.6.1."
keywords:
  - "TYPO3"
  - "T3AI"
  - "14.7.0"
  - "What's new"
sidebarTitle: "What changed in 14.7.0"
---

T3AI 14.7.0 introduces a redesigned and more flexible workflow centered on the **AI Agent**. InsteaIn T3AI 14.7.0, most AI tasks are handled by the **[AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index)**, an assistant built into the TYPO3 backend that understands the page you are working on and prepares changes on request.

In 14.6.1, each task had its own feature card, such as *One-Click SEO*, *Translate Pages* or *Page (Simple)*. You opened the card, filled in a form and generated the result.

In 14.7.0, you describe what you need to the AI Agent, or click **Fix**, **Translate** or **Start** on a report or page. The AI Agent prepares the change for you to review. **Nothing is saved until you click Apply.**

| | T3AI 14.6.1 | T3AI 14.7.0 |
|---|---|---|
| How you start a task | Open a separate feature card | Ask the AI Agent, or click **Fix**, **Translate** or **Start** |
| SEO and translation | Run a card for each task | Review the report, then fix the issues found |
| Creating pages | Fill in a page creation form | Choose a starter card or describe the page |
| Saving changes | Depends on the feature | Review the suggestion, then click **Apply** |

| **14.7.0** |
| AI Foundation (`EXT:ns_t3af`) | **2.0.6** (required) |

## Workflow overview

1. **Scan** – **T3AI: Site scan** (or the **Rescan** button) checks pages for SEO, readability, AI-answer readiness and translation coverage. Page creation and Ask AI Agent do not wait for this step.
2. **See** – scores appear in the page module ([insights strip](/en/latest/ExtNsT3AI/PageModule/Index)) and in **AI Assistant > [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index)** and **[Translation](/en/latest/ExtNsT3AI/Translation/Index)**.
3. **Fix** – click **Fix**, **Fix all**, **Translate** or a **Start** card. The [AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index) opens with the right context and drafts the change.
4. **Approve** – pick the variants you like and click **Apply** / **Apply selected**. Close the panel without applying and nothing changes.

## Redesigned navigation

The previous feature-card dashboard has been **removed**. T3AI opens on one of **four tabs**: **SEO & AI answers** (default), **Translation**, **Pages** and **AI Crawlers**. It remembers the tab you used last, and old links to the Content, Media or Dashboard screens open the new tabs. Typing an old card name after `/` in Ask AI Agent (for example `/Mass SEO`) still finds the right tool.

## What is new

| New | What it does | Read more |
|---|---|---|
| **Insights strip** in the Page module | Shows SEO, readability and AI-answer scores of the selected page, with **Open full report** and **+ Ask AI Agent** | [Page module](/en/latest/ExtNsT3AI/PageModule/Index) |
| **SEO & AI answers** report | Stored scan scores with checks grouped into SEO, Readability and AI answers; **Fix** / **Fix all** opens the agent | [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index) |
| **Translation coverage** grid | Pages × languages, each cell *current*, *outdated* or *missing*; **Translate N missing** per language | [Translation](/en/latest/ExtNsT3AI/Translation/Index) |
| **Pages** starter cards | *Create a page*, *Create a service page*, *Write a blog post*, *Write a news article*, *Build a page tree*, *Build a blog section*, or *Or describe it* | [Pages](/en/latest/ExtNsT3AI/Pages/Index) |
| **AI Crawlers** tab | Helps AI tools like ChatGPT read your site (`llms.txt` and text-only page versions), shows which AI bots visited, and lets you allow or block each bot | [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index) |
| **Site scan** background job | Checks site pages and stores scores for SEO & AI answers, Translation coverage, and Page module insights. Use **Rescan** for one page without waiting for the schedule | [Schedulers & CLI](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan) |
| **New Scheduler tasks for site scans and AI Crawlers** | **T3AI: Site scan** populates SEO and Translation reports on a timetable. **T3AI Crawlers maintenance** purges crawler logs and rebuilds Activity aggregates. Interactive AI features and basic AI Crawlers publishing do not require these tasks — see [Which features require the Scheduler?](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#which-features-require-the-scheduler) | [Schedulers & CLI](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#which-tasks-you-need) |
| **Generate or find image** | One modal for AI images and stock photos, in the File list and on image fields | [Images](/en/latest/ExtNsT3AI/Media/Index) |
| **AI Features cards** in AI Foundation | All T3AI settings, one card per feature, saved per website | [AI Features](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index) |
| **Ask AI Agent** everywhere | Top bar button (**Ctrl/Cmd+Shift+K**), page tree item *Ask AI Agent about this page*, and every Fix/Start button | [Ask AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index) |

## Relocated, consolidated, and removed features

- **Media tab removed** from AI Assistant. Images now come from the **Generate or find image** button in the File list and on image fields.
- **SEO cards** (SEO All Meta, Optimize SEO, New SEO, Content Analysis, Page Score, Schema) are **merged** into the **SEO & AI answers** tab (score cards + **Fix**). They were **removed from the T3AI menu in the page edit form**. **SERP Snippet** is now a button in the Page module insights strip.
- **Translation cards** (Translate Pages, Re-Translate, Auto Translate…) are **merged** into the **Translation coverage** grid; **Translate with T3AI** buttons in records and the translation wizard stay.
- **Page creation cards** (Page Simple/Advanced, Page Tree, Blog, News Simple/Advanced) are **replaced** by Pages starter cards that open the agent.
- **Page tree context menu**: the many T3AI items became **one** item, *Ask AI Agent about this page*.
- **Settings** moved to **AI Foundation** (providers, AI Features cards, permissions).
- **Edit News with T3AI (Simple/Advanced)** is **removed**. *Translate* for news stays.
- **Content / Dashboard card grids** are gone; content writing and rewriting runs through **Ask AI Agent**. The AI buttons in the text editor stay.
- **Glossary** moved into a side panel on the Translation tab.
- **Per-card permissions** became **tab permissions** (SEO, Translation, Pages, AI Crawlers, plus Media). An upgrade wizard converts them – see the [Upgrade guide](/en/latest/ExtNsT3AI/UpgradeGuide/Index).

The complete feature-by-feature table is on [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index).

## What did not change

- The **AI buttons in the text editor**.
- **Translate with T3AI** in records, translate-on-save and the translation tools in the Page module.
- **Generate or find image** on image fields and the File list (needs the Media permission).
- The page properties tab **AI Assistant** with *Allow Mass-Translate?*, *Allow Auto-Translate?*, *Allow Re-Translation?* and the other switches.
- Your AI providers, prompts and brand context in AI Foundation.
- The background jobs for Mass SEO and Mass Translation.

## Next steps

- Existing site: [Upgrade guide to 14.7.0](/en/latest/ExtNsT3AI/UpgradeGuide/Index)
- New site: [Installation & first setup](/en/latest/ExtNsT3AI/Installation/Index)
- Decide which background jobs you need: [Which features require the Scheduler?](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#which-features-require-the-scheduler)

<AccordionGroup>
<Accordion title="For developers / admins">
Extension keys: `ns_t3ai` 14.7.0 and `ns_t3af` 2.0.6. The site scan runs the command `t3af:scan:site`. Permissions changed from card keys (`tx_t3ai_*`) to tab permissions; see the [Upgrade guide](/en/latest/ExtNsT3AI/UpgradeGuide/Index).
</Accordion>
</AccordionGroup>
