---
title: "AI providers, API keys & credits"
description: "Connect AI providers for T3AI 14.7.0 in AI Foundation 2.0.6: add a provider, test the connection, choose the default and a fallback, use DeepL or Google for translation, or use T3Planet Credits instead of own keys."
keywords:
  - "TYPO3"
  - "T3AI"
  - "AI Providers"
  - "API key"
  - "Credits"
sidebarTitle: "AI providers & credits"
---

Every AI feature needs an **AI provider**: the company whose AI does the work, for example OpenAI (ChatGPT), Mistral, Google Gemini or DeepL. Here you choose how you pay for AI and which providers T3AI may use.

## Choose how you pay

1. Open **AI Universe > AI Foundation**.
2. Click a page of your site in the page tree.
3. Click the tab **AI Providers**.
4. At the top, under **AI Provider Mode**, pick one option.

| Mode | When you pick it | When you don't |
|---|---|---|
| **T3Planet Credits** (recommended) | No setup. You buy credits from T3Planet, or click **Use a claim code**. All features work right away | You must add your own providers below |
| **Your Own API Keys** (advanced) | You use your own accounts with OpenAI, Mistral, DeepL… An **API key** is the password the AI company gives you. Keys are stored encrypted | Your own keys are not used |

More about credits: [T3Planet Credit System](/en/latest/ExtNsT3AF/T3Planet-Credit-System/Index).

![AI Providers with mode selection and provider list](./images/providers-list.webp)

## Add a provider

1. Click **+ New Provider**.
2. Type a short name, for example *OpenAI live*.
3. Under **Adapter type**, pick the company (OpenAI, Mistral, Gemini, Anthropic, DeepL Translate, Google Translate…).
4. Paste your **API key**.
5. Choose the **Model** (the AI version), for example `gpt-4o-mini`. If unsure, keep the suggested one.
6. Click **Save Provider**.
7. In the list, the column **Connection** shows **Connected**. Done.

![Add AI Provider panel](./images/provider-add.webp)

In the list you can also **test** a provider, **edit** it, make it the **default** (star icon) or **delete** it.

## Add a backup provider

You may see: **No fallback chain – requests will error if the default provider fails.** This means: if your main provider has a problem, AI features stop working.

1. Click **Add a fallback provider**.
2. Add a second provider.

| | What happens if the main provider fails |
|---|---|
| **With a backup** | T3AI uses the backup. Editors keep working |
| **Without a backup** | AI features show an error until the main provider works again |

## Use a different provider for one feature

Each card in [AI Features](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index) has **Default AI provider**. For example, choose DeepL for Translation only. **Inherit global** = use your default provider.

## Good to know

- **"Select a site first"?** Click a page of your site in the page tree.
- DeepL and Google Translate are providers too. Pick them in the [Translation card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#translation).
- **Credits used up?** Actions show a message with a link to buy more. Nothing is changed on your pages. See [AI Usage](/en/latest/ExtNsT3AI/Configuration/AIUsageAndLogs/Index).
- In 14.6.1, API keys were in the T3AI extension settings. Now they are here.

<AccordionGroup>
<Accordion title="For developers / admins">
- Each provider has an identifier (for example `my-openai-prod`), an optional embedding model, capabilities (chat, completion, embeddings, vision, streaming, tts) and a temperature.
- Available adapter types: OpenAI, Anthropic, Ollama, Azure OpenAI, Gemini, OpenRouter, Custom / Other, DeepL Translate, Google Translate, MidJourney, Stability AI, Hugging Face, Meta, Mistral, Open-responses.
- **Import** (next to *New Provider*) loads providers from another installation. The **Priority** column sets the order of the fallback chain.
- Details: [AI Foundation > AI Providers](/en/latest/ExtNsT3AF/Configuration/AIProviders/Index).
</Accordion>
</AccordionGroup>
