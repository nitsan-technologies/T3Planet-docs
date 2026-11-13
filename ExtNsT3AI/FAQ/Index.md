---
title: "FAQ"
description: "Common questions about T3AI 14.7.0: empty reports, where old features went, why the Media tab is gone, credits, permissions and AI Crawlers."
keywords:
  - "TYPO3"
  - "T3AI"
  - "FAQ"
sidebarTitle: "FAQ"
---

Quick answers to common questions.

<AccordionGroup>
<Accordion title="The reports say 'No scan yet'. What do I do?">
Your pages have not been checked yet. Click **Rescan**, or ask your admin to add the **T3AI: Site scan** background task. See [Schedulers & CLI](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan).
</Accordion>
<Accordion title="Where is the Media tab / my favourite card from 14.6.1?">
See [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index). Images are now in **Generate or find image** ([Images](/en/latest/ExtNsT3AI/Media/Index)).
</Accordion>
<Accordion title="Does the AI change my site without asking?">
No. The AI Agent only drafts. Changes are saved when you click **Apply** / **Apply selected**. Background jobs (Mass Translation, Mass Optimize SEO) only handle pages you added to their list.
</Accordion>
<Accordion title="The Translation tab is empty.">
Your site has only one language, or no scan ran yet. Add a language in Site Management > Sites and run the scan.
</Accordion>
<Accordion title="An editor can't see AI buttons.">
Give the group the matching feature in **AI Foundation > AI Permissions**. See [Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index).
</Accordion>
<Accordion title="Do I need my own API key?">
No. You can use **T3Planet Credits** instead. See [AI providers & credits](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index).
</Accordion>
<Accordion title="/llms.txt returns 404.">
Turn on **AI Crawlers** and **llms.txt** in the site settings, then clear the cache. See [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index).
</Accordion>
<Accordion title="I don't see the AI buttons in CKEditor.">
Ask your admin to turn on the T3AI editor buttons (one line of setup). See [Content & RTE](/en/latest/ExtNsT3AI/Content/Index).
</Accordion>
<Accordion title="Pages stay 'Pending' after Translate N missing.">
The background job **T3AF: Bulk Translate (queue)** is not running. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#bulk-translate).
</Accordion>
<Accordion title="I see 'Select a site first'.">
Click a page of your website in the page tree on the left.
</Accordion>
<Accordion title="Where is the documentation for 14.6.1?">
In the [v14.6.1 section](/en/latest/ExtNsT3AI/v14-6-1/Index).
</Accordion>
</AccordionGroup>
