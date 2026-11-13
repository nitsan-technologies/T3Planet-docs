---
title: "Introduction"
description: "What T3AI 14.7.0 (AI Assistant) does for TYPO3 editors and admins, how it works with AI Foundation 2.0.6, and the main ideas: scan, see, fix with the AI Agent, approve."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Introduction"
sidebarTitle: "Introduction"
---

**T3AI** (called **AI Assistant** in TYPO3) helps you write, improve and translate your website with AI. It works together with **AI Foundation**, where the settings live.

## Two places, two jobs

| Where | Who | What for |
|---|---|---|
| **AI Universe > AI Foundation** | Admins | Set up once: AI services, features, access, background jobs |
| **AI Universe > AI Assistant** | Editors | Daily work, in four tabs: SEO & AI answers, Translation, Pages, AI Crawlers |

![AI Universe menu with AI Foundation and AI Assistant](./images/new-16-ai-universe.webp)

## How it works

1. **Check.** T3AI checks your pages in the background. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index).
2. **See.** Scores and problems appear on each [page](/en/latest/ExtNsT3AI/PageModule/Index) and in the AI Assistant tabs.
3. **Fix.** Click **Fix**, **Translate** or **Start**. The [AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index) prepares the change.
4. **Approve.** Pick what you like and click **Apply**. Nothing is saved before that.

## What you can do

- Check every page for Google, readability and AI tools, and fix problems → [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index)
- Improve SEO texts on **many pages at once** → [Mass Optimize SEO](/en/latest/ExtNsT3AI/MassSEO/Index)
- See **which pages need translating**, and translate them → [Translation](/en/latest/ExtNsT3AI/Translation/Index)
- **Create pages, blog posts, news and whole sections** → [Pages](/en/latest/ExtNsT3AI/Pages/Index)
- Help ChatGPT & co. read your site, and decide which AI bots may → [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index)
- Write and improve text in the editor → [Content & RTE](/en/latest/ExtNsT3AI/Content/Index)
- **Create images** or find stock photos → [Images](/en/latest/ExtNsT3AI/Media/Index)

Coming from 14.6.1? Read [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).

<AccordionGroup>
<Accordion title="For developers / admins">
Extension keys: `ns_t3ai` (AI Assistant) and `ns_t3af` (AI Foundation). AI Foundation holds providers, settings, permissions, prompts, logs and the AI Agent.
</Accordion>
</AccordionGroup>
