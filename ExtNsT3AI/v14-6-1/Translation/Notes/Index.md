---
title: "Notes (v14.6.1)"
description: "General Translation requirements and limitations for TCA, Mask, FlexForm, and related configuration."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "Translation"
sidebarTitle: "Notes"
---

<Warning>
This page documents the legacy **T3AI 14.6.1** (with AI Foundation 2.0.x before 2.0.6). For the current version see [T3AI 14.7.0](/en/latest/ExtNsT3AI/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index).
</Warning>

<Note>
Translation is supported only for **TCA-based fields**. Fields are considered translatable when the `l10n_mode` is set to `prefixLangTitle`. This functionality is implemented via a DataHandler hook, which applies exclusively to TCA records (not FlexForm fields).

For **Mask elements**, ensure that the option **Copy with prefix [prefixLangTitle]** is enabled for each field that should be translated. Without this configuration, the fields will be ignored during the translation process.

![MaskElement_L10NConfigurtion](../images/MaskElement_L10NConfigurtion.webp)
</Note>

<Note>
**FlexForm translation** is supported only when using the **Standard FlexForm Structure**. Custom or non-standard FlexForm configurations may not be processed correctly.

For more details, refer to the TYPO3 official documentation: [Standard FlexForm Structure](https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/ApiOverview/FlexForms/Index.html)

Additionally, **Flux-based content elements** support translation only **after the content element has been created and saved at least once**.
</Note>

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmmj3g9hy27jqzdh1s0clods6?embed_v=2&utm_source=embed" loading="lazy" title="T3AI - Flux Element Translation" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>


<Note>
**Note:** This feature is available in **T3AI 14.5.0 and all later tags**.

**DCE & FlexForm Translation:** Translate DCE and other FlexForm fields using the **sheet-aware field mapper**. Enabling **“Map to TCA” is not required**.
</Note>


<Warning>
By default, TYPO3 prefixes translated headlines with a label such as **Translate to: [Language]**.
This comes from TYPO3's `TCEMAIN.translateToMessage` setting, not from T3AI.

If you do not want this prefix in translated titles, disable it globally on the **root page**:

1. Open the TYPO3 Backend.
2. Select the **root page** of the website.
3. Open **Page Properties**.
4. Go to the **Resources** tab.
5. In the **Page TSconfig** field, add:

```typoscript
TCEMAIN {
    translateToMessage =
}
```

6. Save the Page Properties.

Create a new translation and confirm that the **Translate to: [Language]** prefix is no longer added to the headline. This configuration at the root page level applies to all pages below it.
</Warning>

## FlexForm field keys to skip from AI translation (comma-separated)


<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmoclot811hxfs2tq5kqtysxw?embed_v=2&utm_source=embed" loading="lazy" title="FlexForm field keys to skip Demo" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

Define **FlexForm field keys to skip from AI translation** to exclude specific fields from being translated.

Enter a comma-separated list of FlexForm field keys that should be ignored during the AI translation process.

**How it works:**

- The system reads the configured field keys.
- During translation, matching FlexForm fields are skipped.
- All other fields are translated normally by the AI.




Related setup for custom TCA tables: [Extend Records Translation](/en/latest/ExtNsT3AI/v14-6-1/Translation/ExtendRecordsTranslation/Index).

**Related:** [AI Translation card](/en/latest/ExtNsT3AI/v14-6-1/Configuration/AIFeatures/Index#ai-translation) (FlexForm field keys to skip)
