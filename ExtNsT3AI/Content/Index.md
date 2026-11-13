---
title: "Content & RTE"
description: "Write and rewrite TYPO3 content with T3AI 14.7.0: RTE Copilot, T3AI Prompts and Translator in CKEditor, content and news rewriters, and the AI buttons in content element forms."
keywords:
  - "TYPO3"
  - "T3AI"
  - "RTE"
  - "CKEditor"
  - "Rewriter"
sidebarTitle: "Content & RTE"
---

Write and improve text with AI right where you edit it: in the text editor and in content elements. The AI Assistant has no separate Content tab.

## Improve text in the editor (RTE Copilot)

1. Edit a text content element.
2. In the editor toolbar you see **T3AI Prompts**, **T3AI Translator** and **T3AI Copilot**.
3. **Select** the text you want to change.
4. Click **T3AI Copilot** and pick an action, for example **Improve**, **Summarize** or **Shorter**. Or pick a ready-made instruction from **T3AI Prompts**.
5. Only the selected text is replaced.
6. Not happy? Press **Ctrl+Z** (Mac: **Cmd+Z**) to undo.

![CKEditor with T3AI toolbar buttons](./images/rte-toolbar.webp)

![RTE Copilot popup on selected text](./images/rte-copilot-popup.webp)

**T3AI Translator** translates the selected text into another language.

## Buttons in a content element

1. Open a content element.
2. Use the **T3AI** menu at the top:

| Button | What it does |
|---|---|
| **Re-Generate Content with T3AI** | Writes the text again. You see a preview and click to accept or cancel |
| **Translate with T3AI** | Translates this element into another language of your site |
| Tab **AI Label** | Marks the element as made with AI. See [AI Label](/en/latest/ExtNsT3AI/Configuration/AIUsageAndLogs/Index#ai-label) |

![Content element form with the T3AI menu](./images/ce-t3ai-menu.webp)

### AI suggestions for one field

1. Click the small AI icon next to a text field.
2. **AI Suggestions** opens. Describe what you want.
3. Click to generate, then pick a suggestion.
4. Click **Save**.

![AI Suggestions dialog for a content element field](./images/ce-field-ai-suggestions-modal.webp)

The AI icon is only there when **TCA Records – Generate AI Fields** is on in [General Settings](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#general-settings).

## Ask the AI Agent

1. In **Content > Layout**, click **Ask AI Agent**.
2. Type what you need, for example *Add a content element with our opening hours* or *Make the intro shorter and friendlier*.
3. Click **send** and check the preview.
4. Click **Apply**.

## Good to know

- The default writing style and length are in the [Content (RTE / Agent) card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#content-rte-and-agent).
- The editor remembers your last AI changes (3 by default; set **RTE History Count** in General Settings).
- Nothing selected? A hint asks you to select text first.
- 14.6.1 had a Content tab and Content / News / Blog Rewriter cards. They are replaced by the tools on this page.

<AccordionGroup>
<Accordion title="For developers / admins">
The T3AI toolbar buttons need the RTE preset `nst3ai`. Add this to the **Page TSconfig** of the root page (page properties > Resources):

```typoscript
RTE.default.preset = nst3ai
```
</Accordion>
</AccordionGroup>
