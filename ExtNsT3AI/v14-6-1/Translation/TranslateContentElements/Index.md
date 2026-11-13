---
title: "Translate Content Elements (v14.6.1)"
description: "Translate or re-translate a single TYPO3 content element with T3AI from the content element form."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "Translate Content Elements"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

Translates one content element instead of the whole page.

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmfpe68xb2k5k1d3ndubefrlw?embed_v=2&utm_source=embed" loading="lazy" title="Translate Content Elements" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## Translate a content element

1. Edit the content element in the default language.
2. In the form header, click **Translate with T3AI**.
3. Select the **AI Provider** and the target language, then click **Translate Record**.

**Result:** The translation of the element in the target language.

## Re-translate a translated element

Edit the translated element and choose a provider in the **Translate with T3AI** dropdown in the form header, for example **Deepl** or **ChatGPT**. T3AI replaces the text with a new translation of the original.

To translate a page with all its elements at once, use [One-Click Page Translations](/en/latest/ExtNsT3AI/v14-6-1/Translation/OneClickPageTranslations/Index).

**Related:** [AI Translation card](/en/latest/ExtNsT3AI/v14-6-1/Configuration/AIFeatures/Index#ai-translation) · [Permissions](/en/latest/ExtNsT3AI/v14-6-1/Configuration/Permissions/Index) · [Agent: Translate content](/en/latest/ExtNsT3AI/v14-6-1/AskAiAgent/Tools/Index#translation)
