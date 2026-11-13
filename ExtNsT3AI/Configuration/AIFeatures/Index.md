---
title: "AI Features cards"
description: "Configure every T3AI 14.7.0 feature in AI Foundation > AI Features: General Settings, SEO and AI answers, Translation, Pages, Content (RTE / Agent), Media (images), AI Agent, AI Crawlers and Access & Notifications, with Configuration Scope."
keywords:
  - "TYPO3"
  - "T3AI"
  - "AI Features"
  - "Settings"
sidebarTitle: "AI Features cards"
---

Here you switch T3AI features on or off and choose their defaults. One card per feature. Change something once, and every editor gets it.

![AI Features cards in AI Foundation](./images/af-tab-ai-features.webp)

## Change a setting

1. Open **AI Universe > AI Foundation**.
2. Click a page of your site in the page tree on the left.
3. Click the tab **AI Features**.
4. On a card, click **Configure**. A panel opens on the right.
5. Change the settings.
6. Click **Save Changes**. Or click **Cancel** to keep the old values.

<Tip>
**You see "Select a site first"?** Settings are saved per website. Click a page of your site in the page tree, and the cards appear.
</Tip>

### Configuration Scope (top of every panel)

| Setting | What it means |
|---|---|
| **Site** | The website these values are for. Pick a page of another site in the page tree to change that site. |
| **Default AI provider** | Which AI service this feature uses. **Inherit global** = use the default from [AI providers](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index). |
| **Brand Context profile** | Which brand description (name, tone of voice) is added to the AI's instructions. Empty = the default profile. |

## General Settings

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hgyiq0pfnqmuzn1dm6t9l?utm_source=link" loading="lazy" title="General Settings - AI Features" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | When on | When off |
|---|---|---|
| **Optimize AI-SEO** (on by default) | Editors see the AI SEO helpers on pages | No AI SEO helpers on pages |
| **Create AI-Page** (on) | Editors can create pages with AI (Pages tab) | The Pages starter cards are not available |
| **TCA Records – Generate AI Fields** (off) | A small AI button appears next to text fields in records. It writes a suggestion for that field | Fields have no AI button |
| **Exception Handling by OpenAI** (off) | When TYPO3 shows an error page in the backend, it also shows an AI explanation of the error | Normal TYPO3 error page only |
| **Enable System Log Solution** (off) | In **System > Log**, each error gets an **AI solution** link | No AI link in the log |

**RTE History Count** (default 3): how many of your last AI text changes in the editor you can step back through.

## SEO and AI answers

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hb0sb0p19qmuzbmdnvp2q?utm_source=link" loading="lazy" title="SEO & AI answers - AI Feature" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | When on | When off |
|---|---|---|
| **Optimize SEO** / **New SEO** | The AI can write SEO texts (title, description, keywords) | No AI SEO texts |
| **SEO Meta Data** | AI suggests meta title and description | Editors write them by hand |
| **Social Media Meta** | AI suggests the texts used when a page is shared on Facebook, LinkedIn… ("Open Graph") | Hand-written only |
| **SERP Snippet** | The **SERP Snippet** button shows how the page looks in Google results | Button hidden |
| **Content Analysis** / **SEO Page Score** | Pages get scores and tips | No scores for that part |
| **Enable Schema** | The AI adds "schema" — hidden labels that tell Google what the page is (article, FAQ, company…) | No schema is added |

Other options:

- **Default view of SERP Snippet** – show the Google preview as Desktop or Mobile.
- **Number of results** – how many suggestions you get per field (default 5).
- **With Page Content?** – when on, the AI reads the page text before it writes SEO texts. Better results, uses a bit more AI credit.

## Translation

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hdnzp0p5tqmuzhr9np7n8?utm_source=link" loading="lazy" title="Translation - AI Feature" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | When on | When off |
|---|---|---|
| **Language Translation** (on) | Translation tools are available | No AI translation anywhere |
| **Auto Page Translate** (off) | Each time you save a page in the main language, its translations are updated automatically | Translations change only when you ask |
| **Use DeepL Official Glossary** (on) | With DeepL, your glossary words are always translated your way | DeepL uses its own word choice |

Other options:

- **Default AI provider** – the service for translations, for example DeepL.
- **Default AI model for Auto-, Re- and Mass-Translate** – the AI used for background translations.
- **FlexForm field keys to skip** – technical fields that should never be translated (for example colours). Ask your developer before changing it.

## Pages

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hepzp0p7wqmuzvu64rik6?utm_source=link" loading="lazy" title="Pages - AI Feature" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | When on | When off |
|---|---|---|
| A page type switch (page, page tree, blog, news…) | That starter card is on the Pages tab | That card is hidden |

Other options: the **Brand Context profile**, the **Default AI provider**, the **default prompt** for each page type, and how many suggestions you get.

## Content RTE and Agent

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hirnu0pksqmuzcmqft5vm?utm_source=link" loading="lazy" title="Content (RTE / Agent) - AI Features" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | When on | When off |
|---|---|---|
| **Content Rewriter** | The AI can rewrite text in the editor | No AI rewrite for normal content |
| **News Content Rewriter** / **Blog Content Rewriter** | The same for news and blog texts | Not for those texts |
| **Content Elements (Create)** | The AI can add new content elements to a page | It can only change existing text |

Other options: the default **writing style** (for example friendly or formal) and **word count** for each type of text.

## Media images

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hjuvy0pruqmuzudd2btpa?utm_source=link" loading="lazy" title="Media - AI Features" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Click **Configure** on **Media (images)**.
2. Under *Enable/Disable Media Features*, turn on the image sources you want.
3. Open the tab of each source (**OpenAI Image**, **Stability AI**, **Unsplash**, **Openverse**, **Pixabay**, **Pexels**) and paste its key.
4. Set the folder for new images, the number of images and the size.
5. Click **Save Changes**.

| Setting | When on | When off |
|---|---|---|
| **OpenAI Image** / **Stability** | Editors can create new images with AI | No AI images from that service |
| **Unsplash**, **Pexels**, **Pixabay**, **Openverse** | Editors can search free stock photos there | That photo library is not offered |

If no source is on, the image window says *No image source is configured*.

## AI Agent

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3hssqs0qubqmuzjgee3izv?utm_source=link" loading="lazy" title="AI Agent - AI Features" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

| Setting | What it means |
|---|---|
| **Workspace** | Where the agent saves changes. **Live** = visible on the website right away. A draft workspace = changes wait until someone publishes them |
| **Conversation history** | How long old chats are kept |
| **Conversation scope** | Which chat opens: the one for **this page** or **all pages** |

## AI Crawlers

This card shows whether AI Crawlers is set up and links to the site settings. It also shows where page summaries come from (for example *Page field, then SEO, then AI*). Step by step: [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index).

![AI Crawlers card](./images/ai-crawlers-card.webp)

## Access and Notifications

![Access & Notifications panel](./images/access-notifications-card.webp)

| Setting | When on | When off |
|---|---|---|
| **Enable Basic Authentication Support** | T3AI can read pages that are protected by a password (common on test or staging sites). Enter the **username** and **password** | T3AI cannot read password-protected pages, so scans and AI Crawlers fail there |
| **E-mail notification** | You get an e-mail when the AI service stops working because the limit is reached ("quota") or the key is wrong ("authentication error") | You only notice when editors report errors |

## Good to know

- Settings are per website. With several sites, check each one.
- If a card shows only information and no fields, there is nothing to set for this site yet.
- Where an old 14.6.1 setting went: [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index#settings-old-extension-configuration).

<AccordionGroup>
<Accordion title="For developers / admins">
In 14.6.1 these settings were in *Admin Tools > Settings > Extension Configuration > ns_t3ai*. They are now stored per site root by AI Foundation. Feature cards can be added by other extensions; see [Custom feature cards](/en/latest/ExtNsT3AF/DeveloperGuide/CustomFeatureCards/Index).
</Accordion>
</AccordionGroup>
