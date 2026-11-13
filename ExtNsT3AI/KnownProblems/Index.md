---
title: "Known limitations"
description: "Known limitations of T3AI 14.7.0 and what to do about them."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Known problems"
sidebarTitle: "Known limitations"
---

Things that work differently than you might expect, and what to do.

| Situation | What to do |
|---|---|
| Reports are empty on a new site | Your pages have not been checked yet. Click **Rescan**, or add the [Site scan](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#site-scan) background job |
| The Translation tab shows nothing | Your site needs at least two languages. Add one in Site Management > Sites |
| **Write a news article** does not work | It needs the News extension. Install it, or turn the card off in the [Pages card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#pages) |
| An image source is missing | Image sources only appear after you add their key in the [Media (images) card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#media-images) |
| You want to allow only one button, not a whole tab | Access is set per tab. Use separate editor groups per area. See [Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index) |

Something else? Contact [Support](/en/latest/ExtNsT3AI/Support).
