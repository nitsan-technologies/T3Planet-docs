---
title: "Language Glossary (v14.6.1)"
description: "Define source terms and target-language replacements for consistent AI translations."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "Language Glossary"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

The **Glossary** feature lets you define source terms and their target-language replacements for AI translations.
This keeps terminology consistent across pages and languages.


<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmttyhrun13nbqmgzw4bkjqz0?embed_v=2&utm_source=embed" loading="lazy" title="Language Glossary Demo" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>


<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmran3ygl11dgqmhx8kbvjcfc?embed_v=2&utm_source=embed" loading="lazy" title="Language Glossary" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>
Open it from **AI Assistant → Translation → Manage Glossary**.

**How to Add Glossary Terms:**

1. Open **AI Assistant** and go to the **Translation** tab.
2. Click **Manage Glossary**.
3. Enter the source term (for example, **"TYPO3 Developer"**).
4. Enter the target term for the selected language (for example, **"TYPO3 Agency"**).
5. Select the **Target language** (for example, German `[de]`).
6. Click **Save** to store the glossary entry.

When you translate a page with an AI provider (for example, ChatGPT), matching terms are applied using your glossary entries for that language.

**Additional Options:**

- Set glossary terms per language so translations automatically use the correct replacement.

**Related:** [Permissions](/en/latest/ExtNsT3AI/v14-6-1/Configuration/Permissions/Index) (Translation Glossary) · [Agent: glossary tools](/en/latest/ExtNsT3AI/v14-6-1/AskAiAgent/Tools/Index#glossary) · [Scheduler & CLI](/en/latest/ExtNsT3AI/v14-6-1/Configuration/SchedulerAndCLI/Index) (`t3af:glossary:list`)
