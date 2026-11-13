---
title: "Images: Generate or find image"
description: "Generate AI images (OpenAI Image, Stability AI) or find stock photos (Unsplash, Pexels, Pixabay, Openverse) with T3AI 14.7.0 from the File list or any image field."
keywords:
  - "TYPO3"
  - "T3AI"
  - "AI image"
  - "Stock photos"
sidebarTitle: "Images"
---

Create an image with AI, or find a free stock photo, without leaving TYPO3. One button does both: **Generate or find image**.

## Before you start

Your admin turns on at least one image source in **AI Foundation > AI Features > Media (images)**. See the [Media (images) card](/en/latest/ExtNsT3AI/Configuration/AIFeatures/Index#media-images). Without one, you see *No image source is configured*.

## Create an image with AI

1. Open **Media** (File list) and click a folder.
2. Click **Generate or find image** at the top.
3. Choose the AI under **Select Your AI model** (for example OpenAI Image).
4. In **Prompt**, describe the image. Example: *A sunny garden with a wooden bench, photo style*.
5. Choose a **Style** (for example Realistic or Painting), the **Number of Images** and the **Size**.
6. Click **Generate Images**. Wait about 30–40 seconds.
7. Click the image you want. It is saved in the folder, with a description.

![Generate or find image modal in the File list](./images/filelist-image-modal.webp)

**Cancel** closes the window and saves nothing.

## Find a free stock photo

1. In the same window, choose a photo library (Unsplash, Pexels, Pixabay or Openverse).
2. Type a search word and search.
3. Click a photo. It is saved in the folder, with the photographer's credit.

## Add an image to a page or content element

1. Open the page or content element.
2. Next to the image field, click **Generate or find image**.
3. Create or find the image as above.
4. The image is added to the field. Click **Save**.

## Good to know

- Images need a description for blind visitors and Google ("alt text"). Ask the [AI Agent](/en/latest/ExtNsT3AI/AskAiAgent/Index): *Write alt text for the images on this page*. The [SEO report](/en/latest/ExtNsT3AI/SEO/Index) shows which are missing.
- Mark AI images with [AI Label](/en/latest/ExtNsT3AI/Configuration/AIUsageAndLogs/Index#ai-label).
- In 14.6.1 there was a Media tab and a menu with seven sources. Now there is one button. The old label was *Generate AI Image with T3AI*.
