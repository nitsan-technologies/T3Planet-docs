---
title: "Extend Records Translation (v14.6.1)"
description: "Configure TCA l10n_mode prefixLangTitle so ns_t3ai can translate specific record fields."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "Extend Records Translation"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

T3AI translates only the record fields whose `l10n_mode` is `prefixLangTitle`. It detects them with a DataHandler hook.

To make T3AI translate fields of your own table, set `l10n_mode` in a TCA override, one line per field:

`<extension_key>/Configuration/TCA/Overrides/<table_name>.php`

```php
$GLOBALS['TCA']['<table_name>']['columns']['<field_name>']['l10n_mode'] = 'prefixLangTitle';
$GLOBALS['TCA']['<table_name>']['columns']['<other_field_name>']['l10n_mode'] = 'prefixLangTitle';
```

**Related:** [AI Translation card](/en/latest/ExtNsT3AI/v14-6-1/Configuration/AIFeatures/Index#ai-translation) · [Records Translation](/en/latest/ExtNsT3AI/v14-6-1/Translation/RecordsTranslation/Index)
