---
title: "Installation & first setup"
description: "Install T3AI 14.7.0 and AI Foundation 2.0.6 with Composer or the Extension Manager, then connect a provider with Quick Setup, schedule the site scan and give editors access."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Installation"
  - "Quick Setup"
sidebarTitle: "Installation & first setup"
---

Install T3AI and get it ready in about 15 minutes. You need admin rights. Upgrading from 14.6.1? Use the [Upgrade guide](/en/latest/ExtNsT3AI/UpgradeGuide/Index) instead.

## Step 1: Install the extensions

Your developer installs three extensions: **ns_license**, **AI Foundation 2.0.6** and **AI Assistant 14.7.0**. You can also install them from the T3Planet Shop or the Extension Manager. See [License Activation](/en/latest/License/LicenseActivation/Index).

Then open **Admin Tools > Maintenance > Analyze Database Structure** and click to apply all changes.

## Step 2: Run Quick Setup

1. Open **AI Universe > AI Foundation**.
2. Click **Quick Setup** (top right).
3. Follow the steps below. You can click **Skip step** and come back later.

**1. Welcome** – shows what will be set up.

![Quick Setup step 1 Welcome](./images/quick-setup-1.webp)

**2. AI Provider Mode** – choose how you pay for AI. **T3Planet Credits** = easy, no keys. **Your Own API Keys** = you use your own account with OpenAI, Mistral, Gemini…

![Quick Setup step 2 AI Provider Mode](./images/quick-setup-2.webp)

**3. Connect AI Provider** – only with your own keys: pick the company.

![Quick Setup step 3 Connect AI Provider](./images/quick-setup-3.webp)

**4. API Key & Model** – paste your key (the password from the AI company) and pick the AI version. The key is checked.

![Quick Setup step 4 API Key & Model](./images/quick-setup-4.webp)

**5. Activate AI Extensions** – switch on **AI Assistant**.

![Quick Setup step 5 Activate AI Extensions](./images/quick-setup-5.webp)

**6. Brand Context** – your company name, what you do, who your visitors are and your tone of voice. Every AI text uses this, so it sounds like you.

![Quick Setup step 6 Brand Context](./images/quick-setup-6.webp)

**7. MCP** – connects outside AI tools. Most sites click **Skip step**.

**8. Done** – a summary. You go to the **Dashboard**. Its **Setup Checklist** shows what is still missing. More about payment options: [AI providers & credits](/en/latest/ExtNsT3AI/Configuration/AIProviders/Index).

## Step 3: Start the background jobs

Without this, the reports say **No scan yet**.

1. Ask your host to start the TYPO3 Scheduler every 5 minutes (a "cron job").
2. Open **AI Foundation > Scheduler & CLI** and click **Add Scheduler Task**.
3. Add **T3AI: Site scan**, running every night.
4. To see results now, click **Rescan** on any AI Assistant tab.

Step by step: [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index).

## Step 4: Give editors access

Open **AI Foundation > AI Permissions** and set up each editor group. See [Permissions](/en/latest/ExtNsT3AI/Configuration/Permissions/Index).

## Step 5: Optional extras

- **Translations**: add a second language to your site (Site Management > Sites > Languages).
- **AI in the text editor**: see [Content & RTE](/en/latest/ExtNsT3AI/Content/Index).
- **AI Crawlers**: see [AI Crawlers](/en/latest/ExtNsT3AI/AICrawlers/Index).
- **Images**: add image sources in the [Media (images) card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#media-images).

## Check that it works

1. Open **AI Universe > AI Assistant**.
2. Click your home page in the page tree.
3. The status bar shows **AI provider OK**, the **Scheduler** as scheduled, and a **Scanned** date.

<AccordionGroup>
<Accordion title="For developers / admins">
**Composer**

```bash
composer require nitsan/ns-license nitsan/ns-t3af:^2.0.6 nitsan/ns-t3ai:^14.7.0
vendor/bin/typo3 extension:setup
vendor/bin/typo3 cache:flush
```

**Cron job and first scan**

```bash
*/5 * * * * /path/to/project/vendor/bin/typo3 scheduler:run
vendor/bin/typo3 t3af:scan:site --root=1
```

`--root` is the uid of your site root page. Create the scheduled task for `t3af:scan:site` in Scheduler & CLI with the same option.

**RTE Copilot**: add `RTE.default.preset = nst3ai` to the root page TSconfig.
</Accordion>
</AccordionGroup>
