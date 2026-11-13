---
title: "Prompts"
description: "Manage the AI prompts used by T3AI 14.7.0 in AI Foundation > AI Prompts: add your own prompt, fill in each field, and use saved prompts as starters for the AI Agent."
keywords:
  - "TYPO3"
  - "T3AI"
  - "Prompts"
sidebarTitle: "Prompts"
---

A **prompt** is the instruction T3AI sends to the AI. T3AI ships with built-in prompts for every feature. You can add your own prompts to get results that fit your site better.

## Why use saved prompts

- **Write it once, reuse it.** A good instruction is saved and does not have to be typed again.
- **Same result for every editor.** Everyone on the site uses the same tested wording, so pages come out in the same structure.
- **Shared with the team.** Prompts are stored per site. Every editor with access to that site sees them.
- **One click to start.** A prompt in the **Pages** category becomes a starter card on the [Pages tab](/en/latest/ExtNsT3AI/Pages/Index). **Start** opens the [AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index) with the prompt already filled in.
- **Brand voice added automatically.** The site's [AI Context](/en/latest/ExtNsT3AF/Configuration/AIContext/Index) profile is applied when the prompt runs, so the prompt itself can stay short.

## Find your prompts

1. Open **AI Universe > AI Foundation** and click the **AI Prompts** tab.
2. Select the site's root page in the page tree. Prompts are stored per site.
3. The overview shows one card per category: **SEO**, **Pages**, **Content**, **Translation**, **Media**, **AI Crawlers** and **RTE AI**.
4. Click **Manage Prompts** on a card to see its prompts.

![AI Prompts overview with one card per prompt category](./images/prompts-overview.webp)

In the list, **Type** shows **System** for built-in prompts and **Custom** for your own. Only custom prompts can be edited or deleted.

## Add a prompt

1. Click **Manage Prompts** on the category, for example **Pages Prompts**.
2. Click **+ Add Prompt**. The **New Prompt** panel opens on the right.
3. Enter a **Prompt Title**.
4. Select the **Scope** and the **Prompt Type**.
5. Check **Required variables**. Each variable must appear in your text in square brackets, for example `[Context]`.
6. Write the **Prompt Text**.
7. Click **Save Prompt**. The prompt appears in the list with the type **Custom**.

![Adding a prompt: title, scope, prompt type and prompt text are filled in, then saved](./images/prompts-add-prompt.gif)

### Fields

| Field | What to enter |
|---|---|
| **Category** | Only shown when you click **Add Prompt** on the overview. The category the prompt belongs to, for example **Pages Prompts**. |
| **Prompt Title** | Required. A short name. In **Pages**, it becomes the title of the starter card. |
| **Scope** | The area the prompt is used in, for example **Pages**. It must match the category. |
| **Prompt Type** | The task the prompt is for, for example **Ai Page Tree** or **Blog Content**. The list depends on the scope. |
| **Required variables** | Shown after you select a Prompt Type. Include each variable in your text in square brackets, for example `[Content]`. The prompt cannot be saved without them. |
| **Built-in default prompt** | Read only. The prompt T3AI uses for this type. Use it as a model for your own text. |
| **AI Context** | Read only. The brand profile that is added to the prompt automatically. Click **Manage in AI Context** to change it. |
| **Prompt Text** | Required. Your instruction to the AI. In **Pages** prompts, words in curly brackets such as `{destination}` are asked when an editor clicks **Start**. |

![New Prompt panel with all fields filled in](./images/prompts-add-form.webp)

![The saved custom prompt in the Pages Prompts list](./images/prompts-saved-in-list.webp)

## Example: a reusable page tree

A travel site often needs the same section for each new destination. The editor saves this prompt once:

| Field | Value |
|---|---|
| Category | **Pages Prompts** |
| Prompt Title | `Destination guide` |
| Scope | **Pages** |
| Prompt Type | **Ai Page Tree** |
| Prompt Text | `Create a page tree for a [Context] website about {destination}. Add one overview page and four subpages: Best time to visit, Getting there, Where to stay and Top sights. Create all pages as hidden drafts.` |

**To use it:**

1. Select the parent page in the page tree and open **AI Universe > AI Assistant > Pages**.
2. The prompt is shown as a starter card marked **Custom prompt** and **From your prompt library**. Click **Start**.

   ![Custom starter card on the Pages tab](./images/prompts-pages-starter.webp)

3. Enter a value for each placeholder, for example `Kerala`, and click **Continue**. Click **Skip** to fill it in later in the AI Agent.

   ![Dialog asking for the destination placeholder](./images/prompts-fill-placeholder.webp)

4. The AI Agent opens with the finished request and drafts the page tree: an overview page **Kerala** with four subpages. Nothing is created yet.
5. Click **Apply selected** to create the pages, or **Discard**.

![AI Agent showing the drafted page tree with Apply selected and Discard](./images/prompts-agent-result.webp)

The next destination takes one click and one word.

## Good to know

- Your own prompts are kept when T3AI is updated.
- Prompts in **RTE AI** appear in the **T3AI Prompts** menu of the text editor ([Content & RTE](/en/latest/ExtNsT3AI/Content/Index)).
- For SEO fields, a custom SEO prompt can be selected as the default prompt for that field (for example **Default AI prompt for meta description**). Otherwise the built-in prompt is used.
- Your brand and tone of voice belong in **AI Context**, not in each prompt: [AI Context](/en/latest/ExtNsT3AF/Configuration/AIContext/Index).
- Saved prompts are not listed in the AI Agent's `/` menu. That menu lists tools.
