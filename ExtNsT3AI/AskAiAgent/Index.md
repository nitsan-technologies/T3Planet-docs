---
title: "Ask AI Agent"
description: "Use the AI Agent in T3AI 14.7.0: open it from the top bar, page tree, Page module or any Fix button, write requests, review preview cards, Apply or Undo, and manage conversations."
keywords:
  - "TYPO3"
  - "T3AI"
  - "AI Agent"
sidebarTitle: "Ask AI Agent"
---

The **AI Agent** is a chat helper in the TYPO3 backend. Tell it what you need in normal words. **It prepares the change; you approve it.** Nothing is saved until you click **Apply**.

## Open the agent

| Where | How |
|---|---|
| Top bar | Click **Ask AI Agent**, or press **Ctrl+Shift+K** (Mac: **Cmd+Shift+K**) |
| Page module | **+ Ask AI Agent** in the AI Assistant strip |
| Page tree | Right-click a page > **Ask AI Agent about this page** |
| Reports | **Fix**, **Fix all**, a Translation cell, or **Start** on Pages |

![AI Agent panel](./images/ai-agent-panel.webp)

## Use it

1. The panel opens on the right. The top line shows where you are (module, language, page).
2. Click a suggestion (for example *Summarize this page*) or type your own request.
3. Optional: choose a different AI for this chat.
4. Click **send**. The agent may ask you a question.
5. Check the preview. Pick the version you like. Untick parts you don't want.
6. Click **Apply** or **Apply selected**.
7. Made a mistake? Click **Undo**.
8. Close the panel. Anything you did not apply is thrown away.

## Requests that work well

- *Rewrite the meta description of this page, max 155 characters.*
- *Translate this page into German.*
- *Create a subpage "Opening hours" with a text block.*
- *Create a page tree under this page: an overview page "Kerala" with four subpages.*
- *Fix all SEO problems on this page.*

## Example: create a page tree

The editor selected the page **Destinations** in the page tree, opened the agent and typed:

> *Create a page tree under this page: an overview page "Kerala" with four subpages: Best time to visit, Getting there, Where to stay and Top sights.*

![Ask AI Agent example: the request is typed, the agent drafts the page tree, and Apply selected creates the pages](./images/ask-ai-agent-example.gif)

1. The agent shows a preview of the new page tree. Nothing is created yet.

   ![AI Agent preview of the drafted page tree with Apply selected and Discard](./images/ask-ai-agent-example-proposal.webp)

2. After **Apply selected**, the card shows **Changes applied** and lists the new pages. Use **Open page** to check them, or **Undo** to remove them again.

   ![AI Agent after Apply, listing the created pages with Open page and Undo](./images/ask-ai-agent-example-applied.webp)

## Good to know

- If the page is already live, you see a warning before changes are applied.
- Switch between chats for **This page** and **All pages**, or click **Start a conversation**.
- Old chats are deleted after a while (see [Schedulers](/en/latest/ExtNsT3AI/Configuration/SchedulerAndCLI/Index#maintenance-and-cleanup)).
- Type `/` and an old 14.6.1 card name (for example `/Mass SEO`) to find that tool.
- Settings (where changes are saved, how long chats are kept): [AI Agent card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#ai-agent).

More: [AI Foundation > Ask AI Agent](/en/latest/ExtNsT3AF/AskAiAgent/Index).
