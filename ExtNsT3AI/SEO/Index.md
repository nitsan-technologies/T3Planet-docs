---
title: "SEO & AI answers"
description: "Read the T3AI 14.7.0 SEO & AI answers report: scan scores, SEO, Readability and AI answers checks, Fix and Fix all with the AI Agent, View all pages, and applying meta title, description, keyword and Open Graph variants."
keywords:
  - "TYPO3"
  - "T3AI"
  - "SEO"
  - "AEO"
  - "GEO"
sidebarTitle: "SEO & AI answers"
---

Find out how easy a page is to find in Google **and** in AI tools like ChatGPT, Perplexity or Google's AI answers. Then let the AI fix what is missing.

## Before you start

- AI is set up: [AI providers](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index).
- Your pages have been checked once ([Site scan](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan)). If not, you see *No scan yet*. Click **Rescan**.
- You have the **SEO** permission ([Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index)).

## Read the report

1. Open **AI Universe > AI Assistant**.
2. Click a page in the page tree.
3. Click the tab **SEO & AI answers**.

![SEO & AI answers tab](./images/ai-assistant-tab-seo-ai-answers.webp)

At the top you see when the page was last checked (**Scanned**) and when it will be checked next (**Next scan**). Click **Rescan** to check it again now.

The checks come in three groups. Each group has a score out of 100. Aim for **80 or more**.

| Group | What it checks (examples) |
|---|---|
| **SEO** | Does the page have a good title and description? Links? A main keyword? Can Google find it? |
| **Readability** | One main heading? Short sentences and paragraphs? Images with a description (alt text)? |
| **AI answers** | May AI tools read the page? Does it have lists, an FAQ, sources, a recent date? |

A grey *Provisional* box shows extra tips. It does not change the score.

## Fix problems with the AI Agent

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3cu1w40glkqmuzsdue9pyb?utm_source=link" loading="lazy" title="SEO & AI answers - Ask ai agent" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Click **Fix** next to one problem. Or **Fix all** for every problem. Or **Ask AI Agent**.
2. The AI Agent opens. Add a wish if you like, for example *Keep the brand name at the start*.
3. Click **send**.
4. The agent shows a few versions for each field (Meta Title, Meta Description, Keywords, social media title and text).
5. Click the version you like in each field.
6. Click **Apply selected**. Only now is the page changed.
7. The problem now shows **Changes applied**. Close the agent.
8. To check, edit the page and look at the tabs **SEO**, **Social Media** and **Metadata**.

## Example: the home page

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3c2zlg0f09qmuzwj4hftry?utm_source=link" loading="lazy" title="Apply AI-Suggested SEO Fixes to Home Page" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## Fix many pages at once

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3cz6f50gtkqmuzadm6ezar?utm_source=link" loading="lazy" title="SEO & AI answers - View All Pages" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. On **SEO & AI answers**, click **View all pages**.
2. Tick the pages you want (or the top box for all).
3. Click the button to send them to the AI Agent.
4. Choose the **AI model**.
5. Click **send** and check the suggestions for each page.
6. Apply the ones you want.

For many pages in the background, use [Mass Optimize SEO](/en/latest/ExtNsT3AI/MassSEO/Index).

## Good to know

- Nothing changes on your page until you click **Apply** or **Apply selected**.
- To pass the AI checks **AI crawler access** and **llms.txt**, turn on [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index).
- Which SEO tools are on, and how many suggestions you get: [SEO & AI answers card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#seo-and-ai-answers).
- 14.6.1 had nine separate SEO cards (One-Click SEO, SEO Meta…). Now there is one report with **Fix** buttons. See [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index#seo).

<AccordionGroup>
<Accordion title="For developers / admins">
All checks: **SEO** (10) – Canonical URL, Content length, External links, Focus keyphrase, Indexability, Internal links, Open Graph, URL slug, Meta description, SEO title. **Readability** (8) – H1 heading, Heading order, Images have alt text, Paragraph length, Passive voice, Reading ease, Sentence length, Subheadings. **AI answers** (8) – AI crawler access, Citations / sources, Content freshness, FAQ section, Lists & tables, llms.txt, Question-style headings, Schema + author. Provisional: answer-first summary, named entities. Scores come from the stored site scan (`t3af:scan:site`).
</Accordion>
</AccordionGroup>
