---
title: "System Requirements"
description: "Requirements to install, configure and use T3AI: TYPO3 13.4 or 14.3+ and PHP 8.2 or higher, with AI Foundation."
keywords:
  - "TYPO3"
  - "T3Planet"
  - "T3AI"
  - "System Requirements"
sidebarTitle: "System Requirements"
---

What your website needs before you can use T3AI. Your developer or hosting company can check this for you.

- **TYPO3 13.4** or **TYPO3 14.3 or newer**
- **PHP 8.2** or newer (8.3 recommended)
- **AI Foundation 2.0.6** or newer
- A T3Planet license
- An AI service: **T3Planet Credits** or your own key. See [AI providers](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index)

## For some features

| Feature | You also need |
|---|---|
| Reports (SEO & AI answers, Translation, Pages) | The TYPO3 Scheduler, started regularly by the server. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index) |
| Translation overview | At least **two languages** on your site |
| Write a news article | The News extension |
| AI buttons in the text editor | A small setup step. See [Content & RTE](/en/latest/ExtNsT3AI/Content/Index) |
| Text-only pages for AI Crawlers | An extra PHP package. See [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index) |

<AccordionGroup>
<Accordion title="For developers / admins">
Required TYPO3 extensions: EXT:backend, EXT:filelist, EXT:dashboard, EXT:fluid, EXT:seo, EXT:scheduler, EXT:ns_t3af (2.0.6+), EXT:ns_license. Optional: EXT:news. Markdown pages need `league/html-to-markdown` (Composer). The scheduler needs a cron job running `vendor/bin/typo3 scheduler:run`. RTE Copilot needs the RTE preset `nst3ai`.
</Accordion>
</AccordionGroup>
