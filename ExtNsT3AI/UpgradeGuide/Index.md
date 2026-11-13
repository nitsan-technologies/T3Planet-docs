---
title: "Upgrade guide to T3AI 14.7.0"
description: "How to upgrade from T3AI 14.6.x to T3AI 14.7.0 with AI Foundation 2.0.6, including updating the extensions, migrating editor permissions, checking scheduled tasks and testing the upgrade."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Upgrade"
  - "Migration"
  - "14.7.0"
sidebarTitle: "Upgrade guide to 14.7.0"
---

This guide explains how to upgrade an existing site from T3AI **14.6.x** to **14.7.0**. Allow about one hour, plus time for testing.

The upgrade has five main steps:

1. Update T3AI and AI Foundation.
2. Convert editor permissions to the new format.
3. Inform editors where features have moved.
4. Check scheduled background tasks.
5. Test the site, and roll back if needed.

<Warning>
**14.7.0 is a big update.** The old screen full of feature cards is gone. T3AI now has **four tabs**: **SEO & AI answers**, **Translation**, **Pages** and **AI Crawlers**. Editor access changed too. Make a backup first, and try the update on a test copy of your site.
</Warning>

## Who this is for

- Sites on **14.6.x** (or an earlier 14.x) with **TYPO3 13.4 or 14.3+**.
- New installation? Use [Installation & first setup](/en/latest/ExtNsT3AI/Installation/Index) instead.

This release contains **AI Assistant 14.7.0** and **AI Foundation 2.0.6**.

## Step 1: Update the extensions

1. Your developer updates the extensions (see the developer section at the end).
2. Clear all caches: **Admin Tools > Maintenance > Flush TYPO3 and PHP Cache**.
3. If **Analyze Database Structure** (same screen) suggests changes, apply them.

Without Composer: update **AI Foundation to 2.0.6** first, then **T3AI to 14.7.0** in the Extension Manager. See [Update Version](/en/latest/License/UpdateVersion/Index).

## Step 2: Update editor access (required)

In 14.6, editors were allowed single *cards*. In 14.7.0, they are allowed whole *tabs*. Until you do this step, editors see **no T3AI tabs**.

1. Open **Admin Tools > Upgrade > Upgrade Wizard**.
2. Find **T3AI: migrate legacy card permissions to feature capabilities**.
3. Click **Execute**.

What it does:

- Every editor group gets the new tab that matches its old cards.
- A group that had **one** card of a tab now gets the **whole tab**. So editors may see a bit more than before.
- Nothing old is deleted. You can run it again safely.

Then check each group in **AI Foundation > AI Permissions**: does it have the right tabs (**SEO**, **Translation**, **Pages**, **AI Crawlers**, and **Media** for images)? See [Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index).

## Step 3: Tell your editors what moved

Send them [Old feature → new place](/en/latest/ExtNsT3AI/Configuration/WhereToFindIt/Index) and [What changed in 14.7.0](/en/latest/ExtNsT3AI/WhatsNew/Index). The short version:

| They used… | Now |
|---|---|
| Mass SEO / Mass Translation cards | **SEO & AI answers** and **Translation** tabs |
| AI Page / News / Blog cards | **Pages** tab and **Ask AI Agent** |
| AI Images | **Generate or find image** button on image fields and in the File list |
| Glossary | A side panel on the **Translation** tab |
| llms.txt / crawlers | **AI Crawlers** tab |

**Tip:** in **Ask AI Agent**, type `/` and an old card name (for example `/Mass SEO`). It still finds the right tool.

## Step 4: Check the background jobs

1. Open **AI Foundation > Scheduler & CLI**.
2. Check that your **Mass SEO** and **Mass Translation** tasks are still **Enabled**. They did not change.
3. Add **T3AI: Site scan** (every night), so the reports fill.
4. Using AI Crawlers? Add the **AI Crawlers** site set and the task **T3AI Crawlers maintenance** (daily). To test it, see [Test that Activity records bot visits](/en/latest/ExtNsT3AI/AICrawlers/Index#test-that-activity-records-bot-visits).

In the Page module, the new **insights strip** (with SERP Snippet and Fix buttons) replaces several old T3AI buttons. All tasks: [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index).

## Step 5: Quick test (10 minutes)

- [ ] Open the AI Assistant. It opens on **SEO & AI answers**.
- [ ] Click **Rescan** on a page. Click **Fix**: the AI Agent opens.
- [ ] On **Translation**, translate one missing page.
- [ ] On **Pages**, try one starter card.
- [ ] If you use it: **AI Crawlers > Setup > Check from outside**.
- [ ] Log in as a normal editor: only the allowed tabs are visible.

## If something goes wrong

| Problem | What to do |
|---|---|
| Editors see no T3AI tabs | Do Step 2, then check the group |
| Reports say **No scan yet** | Click **Rescan**, or add the Site scan task |
| **Generate or find image** is missing | Give the group the **Media** permission |
| An old link opens a different screen | Expected: old links open the new tabs |
| `/llms.txt` shows "not found" | Turn on AI Crawlers in the site settings. See [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index) |

## Going back

If your team needs more time, your developer can go back to 14.6. You lose the 14.7.0 fixes. The 14.6 manual is in the [v14.6.1 section](/en/latest/ExtNsT3AI/v14-6-1/Index).

<AccordionGroup>
<Accordion title="For developers / admins">
**Update**

```bash
composer require "nitsan/ns-t3ai:^14.7"
vendor/bin/typo3 cache:flush
```

This needs `nitsan/ns-t3af:^2.0` (Composer installs 2.0.6) and TYPO3 `^13.4 || ^14.3`.

**Permission wizard on the command line**

```bash
vendor/bin/typo3 upgrade:run nst3aiMigrateLegacyPermissions
```

Old card permissions (`tx_t3ai_seo:...`) become tab permissions (`T3Ai:*`). Old keys are kept.

**Queues and crawlers**: queue commands are unchanged (`t3af:bulk:seo-optimize`, `t3af:bulk:translate`, `t3af:bulk:retranslate`). Site scan: `t3af:scan:site`. Crawlers: `t3ai:crawlers:maintain`.

**llms.txt / Markdown URLs**: served at `/llms.txt` and `/.well-known/llms.txt`; Markdown with the suffix from `crawlers.markdown.suffix` (default `.md`) or `Accept: text/markdown`. If you used other URLs before, update links and flush caches.

**Card groups / accordions (IRRE children)**: for AI translation of child fields, those fields need a suitable `l10n_mode` in TCA (Bootstrap Package often uses `prefixLangTitle`).

**"[Translate to …:]" prefix**: switch it off with Page TSconfig `TCEMAIN.translateToMessage`. T3AI also removes it when applying translations.

**Old links**: `opentab=Content/Media/Dashboard` now open the new tabs.

**Rollback**

```bash
composer require "nitsan/ns-t3ai:^14.6"
```
</Accordion>
</AccordionGroup>
