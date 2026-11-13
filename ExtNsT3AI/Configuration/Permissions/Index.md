---
title: "Permissions"
description: "Give TYPO3 editor groups access to T3AI 14.7.0 features with the AI Permissions wizard in AI Foundation 2.0.6: module access, feature areas, record permissions, guardrails, and what changed from per-card permissions."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Permissions"
sidebarTitle: "Permissions"
---

Decide which editors may use which AI features. You do this per TYPO3 user group (for example "Editors" or "Translators").

## Set up a group

1. Open **AI Universe > AI Foundation > AI Permissions**.
2. The tab **Groups & Permissions** lists your backend user groups.
3. Click a group. Or click **+ Add Backend Usergroup** for a new one.
4. A wizard with **5 steps** opens. Click **Next** after each step.
5. In step 5, check everything and click **Save**.

![AI Permissions wizard, step 1 Modules](./images/permissions-wizard.webp)

### Step 1: Modules

| Module | When on | When off |
|---|---|---|
| **AI Assistant** | The group sees the AI Assistant (SEO, Translation, Pages, AI Crawlers) | The group does not see it |
| AI Foundation screens (AI Providers, AI Features, AI Usage, AI Prompts, Scheduler & CLI, AI Context, AI Logs, MCP Server, MCP Tools) | The group can open these setup screens | Hidden. Recommended for normal editors |

### Step 2: Features

| Feature | When on | When off |
|---|---|---|
| **SEO** | Tab **SEO & AI answers**, **Fix** buttons, Mass Optimize SEO | Hidden or *You don't have access to this AI feature* |
| **Translation** | Tab **Translation**, translate buttons, Mass Translation | No AI translation |
| **Pages** | Tab **Pages**, create pages with AI | Cannot create pages with AI |
| **AI Crawlers** | Tab **AI Crawlers** | Hidden |
| **Media** | **Generate or find image** button | No AI images or stock photos |

### Step 3: Records

Choose which kinds of records (pages, content, news…) and which fields the AI may change for this group. Not ticked = the AI may not change it.

### Step 4: Limits (optional)

| Limit | When set | When empty |
|---|---|---|
| **Monthly credit cap** | The group stops using AI when this amount is reached in a month | No monthly limit |
| **Daily request cap** | Maximum AI requests per day | No daily limit |
| **Allowed providers** / model | The group may only use these AI services | All providers |
| **Bulk page limit** | Mass actions handle at most this many pages at once | No limit |
| **AI Agent read-only** | The agent can answer questions but not change anything | The agent may draft changes |
| **Mask personal data** | Names, e-mails and similar data are hidden before text goes to the AI | Text is sent as it is |
| **Workspace** | Changes must go to a draft workspace first | Changes may go live |

### Step 5: Review

Check the summary and click **Save**.

## See all groups at once

Click the tab **Permission Matrix**. It shows every group and every feature in one table.

![Permission Matrix](./images/permission-matrix.webp)

## Good to know

- Access is set per **tab** (SEO, Translation…), not per single button.
- Normal TYPO3 rights still apply. An editor who may not edit a page cannot change it with AI either.
- Example groups: *Content editor*, *SEO editor*, *Translator*, *No AI*.
- **After an upgrade from 14.6.1**, check every group once. Old permissions do not open the new tabs until the upgrade wizard has run (see below).

<AccordionGroup>
<Accordion title="For developers / admins">
In 14.6.1 there were about 65 card permissions (for example `tx_t3ai_seo:metaDescription`). In 14.7.0 they are grouped into feature areas. Run the upgrade wizard **T3AI: migrate legacy card permissions to feature capabilities** (Admin Tools > Upgrade > Upgrade Wizard) or:

```bash
vendor/bin/typo3 upgrade:run nst3aiMigrateLegacyPermissions
```

A group that had one card of a tab gets the whole tab. Further limits: scheduler batch limit, blocked agent tools, logging policy and log retention. See the [Upgrade guide](/en/latest/ExtNsT3AI/UpgradeGuide/Index).
</Accordion>
</AccordionGroup>
