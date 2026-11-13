---
title: "Old feature → new place (14.6.1 to 14.7.0)"
description: "Every T3AI 14.6.1 feature and setting, and how it works in 14.7.0: kept, renamed, moved, merged, or removed, with links to the new pages."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Migration"
  - "14.7.0"
sidebarTitle: "Old feature → new place"
---

Use this page when you know a feature from **T3AI 14.6.1** and want to find it in **14.7.0**. Status words:

- **Kept** – same place, same name.
- **Renamed** – same feature, new label.
- **Moved** – same feature, different screen.
- **Merged** – now part of a report or a single tool.
- **Removed** – no longer available; the table names the alternative.

## AI Assistant module

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| AI Assistant **dashboard** with tabs Pages · Translation · SEO · Content · Media · AI Usage · AI Foundation | Changed | Tabs are now **SEO & AI answers · Translation · Pages · AI Crawlers** (four tabs, no Content tab), with links to AI Usage, AI Logs and AI Foundation. Each tab first shows a status bar: last scan, next scan, AI provider, Scheduler. See [SEO](/en/latest/ExtNsT3AI/SEO/Index). |
| **Media** tab (DALL-E, Stability, MidJourney, Unsplash, Openverse, Pixabay, Pexels cards) | Removed → Moved | Use **Generate or find image** in **Media > File list** or on any image field. See [Images](/en/latest/ExtNsT3AI/Media/Index). |
| **AI Usage** tab | Moved | Now in **AI Foundation > AI Usage** (link stays in the tab row). See [AI Usage & Logs](/en/latest/ExtNsT3AI/Configuration/AIUsageAndLogs/Index). |
| **Content** tab (8 cards) | Removed | No Content tab. Use the RTE AI buttons, the T3AI menu in the content element form, or **Ask AI Agent**. See [Content & RTE](/en/latest/ExtNsT3AI/Content/Index). |

## Pages

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| Page (Simple) / Page (Advanced) | Merged | Starter card **Create a page** or **Create a service page**, or type into **Or describe it**. The agent drafts; you **Apply selected**. [Pages](/en/latest/ExtNsT3AI/Pages/Index) |
| Page Tree | Renamed | **Build a page tree** starter card. |
| Blog Tree | Renamed | **Build a blog section** starter card. |
| Blog (Simple/Advanced) | Merged | **Write a blog post** starter card. |
| News (Simple/Advanced) | Merged | **Write a news article** starter card (needs EXT:news). |
| Edit News with T3AI (Simple/Advanced) | Removed | Ask the agent in the news record or use the **News Content Rewriter**. **Translate** for news stays. |
| List of AI-created pages | New | **Created with AI recently** list on the Pages tab. |

## SEO

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| One-Click SEO, New SEO, SEO Meta, Social Media/OG cards | Merged | **SEO & AI answers** report → **Fix** / **Ask AI Agent**, pick variants per field, **Apply selected**. In page properties the **T3AI** menu still offers *Optimize SEO* and *New SEO*. [SEO](/en/latest/ExtNsT3AI/SEO/Index) |
| SERP Snippet card | Moved | **SERP Snippet** button in the Page module and the **T3AI** menu of page properties. |
| Content Analysis / SEO Page Score cards | Merged | Scores in the **SEO & AI answers** report (SEO, Readability, AI answers) and the insights strip. Still available in the T3AI menu of page properties. |
| Schema Markup card | Kept (page properties) | **T3AI > Schema Markup** in page properties; the AI answers checks also report missing schema. |
| Mass SEO wizard + Manage Mass SEO Queue | Renamed | **Mass Optimize SEO** (button on the SEO tab), with filter, **Add to Queue** and **Remove**. Processed by the **Mass SEO Optimization** Scheduler task. [Mass Optimize SEO](/en/latest/ExtNsT3AI/MassSEO/Index) |

## Translation

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| Translate Pages / One-click page translation | Merged | **Translation coverage** grid: click a *Missing* cell, or **Translate German** in the page module. [Translation](/en/latest/ExtNsT3AI/Translation/Index) |
| Mass Translation / Recursive Mass Translate | Kept (renamed screen) | **Translate N missing** per language, or **Mass Translation** queue; processed by the **Bulk Translate** task. |
| Re-Translate / Auto Re-Translate | Merged | Grid shows **Outdated** cells; re-translate from the cell, the **Languages** view, or the **Bulk Re-translate** task. Auto-translate on save is still a switch in the Translation card and page properties. |
| Auto Translate | Kept | **Auto Page Translate** in the Translation AI Features card + page property switch. |
| News / Records (TCA) translation | Kept | **Translate with T3AI** in the record form. |
| Activate Translated Content | Kept | Language comparison view of the Page module. |
| Manage Language Glossary / Manage DeepL Glossary pages | Moved | Glossary opens in a **drawer** from the Translation tab; DeepL Official Glossary is a switch in the Translation card. |

## Content & media

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| RTE Copilot, T3AI Prompts, T3AI Translator (CKEditor) | Kept | Same, with the `nst3ai` RTE preset. [Content & RTE](/en/latest/ExtNsT3AI/Content/Index) |
| Content / News / Blog Rewriter | Merged | Rewrite selected text with RTE Copilot / T3AI Prompts, or ask the AI Agent. Style and length in the **Content (RTE / Agent)** card. |
| File list **AI Assistant** dropdown (7 sources) | Merged | One button **Generate or find image** opening a modal. [Images](/en/latest/ExtNsT3AI/Media/Index) |
| Image field **Generate AI Image with T3AI** | Renamed | **Generate or find image**. |

## Backend entry points

| In 14.6.1 | Status | How it works in 14.7.0 |
|---|---|---|
| Docheader button **AI Assistant** in the Page module | Replaced | **Insights strip** under the page title. [Page module](/en/latest/ExtNsT3AI/PageModule/Index) |
| Page tree context menu with Pages/SEO/Content submenus (also on news) | Merged | One item: **Ask AI Agent about this page** (pages only). |
| No global AI chat | New | **Ask AI Agent** in the top bar (Ctrl/Cmd+Shift+K). |

## Settings (old extension configuration)

| In 14.6.1 (Admin Tools > Settings > Extension Configuration) | Now in 14.7.0 |
|---|---|
| API keys and models (OpenAI, Gemini, Claude, Mistral, DeepL, Google, Stability, MidJourney) | **AI Foundation > AI Providers** ([guide](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index)) |
| Default engine | Default provider in AI Providers, or **Default AI provider** in each AI Features card |
| Optimize SEO, AI page creation, TCA fields, exception handling, log solution, RTE history | **General Settings** card |
| SEO settings (SERP view, content type, result counts, schema, auto SEO) | **SEO & AI answers** card |
| Page features and prompts | **Pages** card |
| Content tone, type, word count | **Content (RTE / Agent)** card |
| Translation (auto translate, default model, FlexForm skip, DeepL glossary) | **Translation** card |
| AI image and stock photo keys | **Media (images)** card |
| Basic auth, notification e-mail | **Access & Notifications** card |
| Block AI crawling | **AI Crawlers** tab > **Control** (writes `robots.txt`) |
| T3AI logs | **AI Foundation > AI Usage** and **AI Logs** |
| Backend group custom options per card | **AI Foundation > AI Permissions** (fewer, broader capabilities) |

All cards are described on [AI Features cards](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index).

<Warning>
**Permissions are broader now.** In 14.6.1 a group could be allowed single cards (for example only *Meta Description*). In 14.7.0 access is granted per area (SEO, Translation, Pages, Content, Media). After upgrading, check each editor group in **AI Foundation > AI Permissions**. See [Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index).
</Warning>
