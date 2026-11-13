---
title: "Mass Optimize SEO"
description: "Queue many TYPO3 pages for AI SEO metadata in T3AI 14.7.0: filter pages, Add to Queue, Remove, and let the Mass SEO Optimization scheduler task fill meta title, description, keywords and Open Graph."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Mass SEO"
sidebarTitle: "Mass Optimize SEO"
---

Let the AI write SEO texts (title, description, keywords, social media texts) for many pages at once. It works in the background, so you can keep working.

<div className="t3-embed"><iframe src="https://app.supademo.com/embed/cmw3dolcb0ilaqmuzrwamhw0i?utm_source=link" loading="lazy" title="SEO & AI answers - Mass SEO Optimize" allow="clipboard-write; fullscreen" frameBorder="0" webkitallowfullscreen="true" mozallowfullscreen="true" allowfullscreen></iframe></div>

## Steps

1. Open **AI Universe > AI Assistant**.
2. Click your home page in the page tree, then the tab **SEO & AI answers**.
3. Click **Mass Optimize SEO**.
4. Narrow the list if you like:
   - **Page Title** – type part of a page title or address.
   - **All Types** – the kind of page.
   - **Page visible** – visible or hidden pages.
   - **Items Per Page** – how many rows you see.
5. Click **Search**. (**Reset** clears the filters.)
6. Tick the pages you want.
7. Click **Add to Queue**. You see: *N page(s) added to the Mass SEO queue.*
8. Changed your mind? Click **Remove** in a row.

## Good to know

- **Add to Queue** puts pages on a waiting list. The background job **T3AF: Mass SEO Optimization** then does the work. Without that job nothing happens. See [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#mass-seo-optimization).
- A page is only included when **Allow Mass SEO Optimization?** is on in its page properties (tab **AI Assistant**). Off = the page is skipped.
- Each page uses AI credits.
- In 14.6.1, this was two screens (*Mass SEO* and *Manage Mass SEO Queue*). Now it is one.

<AccordionGroup>
<Accordion title="For developers / admins">
The queue is processed by `t3af:bulk:seo-optimize`. In the task you can set fields, limit, provider and a dry run. Test without saving:

```bash
vendor/bin/typo3 t3af:bulk:seo-optimize --fields=metaTitle,metaDescription --limit=20 --dry-run
```
</Accordion>
</AccordionGroup>

Related: [SEO & AI answers](/en/latest/ExtNsT3AI/SEO/Index)
