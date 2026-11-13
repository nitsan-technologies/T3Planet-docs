---
title: "News Translation (v14.6.1)"
description: "Translate EXT:news records with T3AI: localize the news record, then fill the translation with the Translate with T3AI button in the record form."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "News Translation"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

Translates EXT:news records into other site languages.

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmrakzni30xkaqmhxdqvhvky7?embed_v=2&utm_source=embed" loading="lazy" title="News Translation" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## Translate a news record

1. Open the **List** module and select the news storage folder.
2. Create the translation of the news record with the TYPO3 localization (the language flag of the record).
3. In the form of the translated record, click **Translate with T3AI** and choose the provider, for example **Deepl**.
4. Check the translated texts and save.

<Note>
Set the news folder up as a news container: edit the folder's page properties, open the **Behaviour** tab, and set **Contains Plugin** to **News**.
</Note>

### Earlier walkthrough

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmfqgbidb0v1k130u4y4ewz6p?embed_v=2&utm_source=embed" loading="lazy" title="News Translation" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

**Related:** [AI Translation card](/en/latest/ExtNsT3AI/v14-6-1/Configuration/AIFeatures/Index#ai-translation) · [Permissions](/en/latest/ExtNsT3AI/v14-6-1/Configuration/Permissions/Index) · [Agent: Translate a news article](/en/latest/ExtNsT3AI/v14-6-1/AskAiAgent/Tools/Index#translation)
