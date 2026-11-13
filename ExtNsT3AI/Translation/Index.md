---
title: "Translation"
description: "Translate TYPO3 sites with T3AI 14.7.0: the Translation coverage grid, Translate N missing, translating from the Page module with the AI Agent, Mass Translation queue, re-translation, glossary and record translation."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Translation"
  - "DeepL"
sidebarTitle: "Translation"
---

See at a glance which pages are translated, which are out of date, and which are missing. Click once, and the AI translates them.

## Before you start

- Your site has **at least two languages** (Site Management > Sites).
- AI or a translation service (DeepL, Google Translate) is set up: [AI providers](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index).
- Your pages have been checked once ([Site scan](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan)).
- You have the **Translation** permission.

## The Translation tab

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3gzpf10olvqmuz0ou376zo?utm_source=link" loading="lazy" title="Translation - Tab" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Open **AI Universe > AI Assistant**.
2. Click a page in the page tree, then the tab **Translation**.
3. For each language, a box shows how many pages are **current** (up to date), **outdated** (the original changed since) and **missing**.
4. To translate all missing pages of a language, click **Translate N missing**.
5. Or click one **Missing** or **Outdated** cell in the table.
6. Choose the translation service (for example *DeepL*) and confirm.
7. When done, the cell shows **current**.

![Translation coverage grid](./images/ai-assistant-tab-translation.webp)

Use the filters above the table to find pages. **Reset** clears them.

## Translate from the page

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3fibxo0m40qmuzte0m3t3a?utm_source=link" loading="lazy" title="Translation From Page" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

1. Open **Content > Layout** and click the page.
2. In the AI Assistant strip, open **Translations**. Missing languages are listed.
3. Click **Translate German** (or another language).
4. The AI Agent prepares the translation. Click **send**, then **Apply**.
5. Close the agent. Switch the language at the top to **German** to see the result.

## Translate many pages (Mass Translation)

1. Open **Mass Translation**.
2. Choose one or more target languages.
3. Click **Save**. The pages go on a waiting list as **Pending**.
4. The background job **T3AF: Bulk Translate (queue)** translates them. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#bulk-translate).
5. Failed pages show **Failed** with the reason. You can add them again.
6. Click **Back** to return to the Translation tab.

![Manage Mass Translation queue](./images/mass-translation-queue.webp)

<Warning>
Pages stay **Pending** until the Bulk Translate job runs.
</Warning>

## Glossary

The glossary makes sure certain words are always translated the same way (for example product names).

1. On the Translation tab, open the **Glossary**. It opens on the side.
2. Add a word and how it should be translated.
3. Save.

![Glossary drawer](./images/glossary-drawer.webp)

Using DeepL? Turn on **Use DeepL Official Glossary** in the [Translation card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#translation).

## Translate content elements and records

1. Open a content element or record (for example a news article).
2. Click **Translate with T3AI**.
3. Formatting and links are kept.

Containers are translated with everything inside them.

## Good to know

- **Outdated** means the original page changed after it was translated. Click the cell to translate it again.
- To keep translations up to date automatically, turn on **Auto Page Translate** in the [Translation card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#translation) and **Allow Auto-Translate?** in the page properties.
- To show translated content on the website, use **Activate Translated Content** in the language comparison view of the Page module.
- 14.6.1 had 11 translation cards. Now there is one table. See [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index#translation).

<AccordionGroup>
<Accordion title="For developers / admins">
Queue commands: `t3af:bulk:translate` (Mass Translation) and `t3af:bulk:retranslate` (re-translation of outdated pages). FlexForm fields that must not be translated are set in the Translation card (*FlexForm field keys to skip*).
</Accordion>
</AccordionGroup>
