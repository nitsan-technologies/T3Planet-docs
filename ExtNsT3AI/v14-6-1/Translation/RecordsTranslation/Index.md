---
title: "Records Translation (v14.6.1)"
description: "Translate TYPO3 records such as news, categories, or your own TCA tables with the Translate with T3AI button in the record form."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "Records Translation"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

Translates any TCA record, for example categories, news, or records of your own extensions. Only fields with `l10n_mode` `prefixLangTitle` are translated, see [Extend Records Translation](/en/latest/ExtNsT3AI/v14-6-1/Translation/ExtendRecordsTranslation/Index).

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmral3lv90xpgqmhxzmi2p048?embed_v=2&utm_source=embed" loading="lazy" title="Records TCA Translation" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## Translate a record

1. Open the **List** module and select the folder or page with the records.
2. Create the translation of the record with the TYPO3 localization.
3. In the form of the translated record, click **Translate with T3AI** and choose the provider.
4. Check the translated fields and save.

The dropdown lists the providers enabled for translation, for example **Deepl**, **Google**, **ChatGPT**, **Gemini**, **Claude**, **Mistral**, or **Translate with T3Planet Credits**.

<Tip>
In the **List** module, the selector above the record list creates the translation of the page or folder itself with T3AI.
</Tip>

### Earlier walkthrough

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmfqgjyt10v3v130usjypjaae?embed_v=2&utm_source=embed" loading="lazy" title="Records Translation" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

**Related:** [AI Translation card](/en/latest/ExtNsT3AI/v14-6-1/Configuration/AIFeatures/Index#ai-translation) · [Permissions](/en/latest/ExtNsT3AI/v14-6-1/Configuration/Permissions/Index) · [Agent: Translate a record](/en/latest/ExtNsT3AI/v14-6-1/AskAiAgent/Tools/Index#translation)
