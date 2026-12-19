---
description: "What passive capture saves in the Rightview Chrome extension, how a site admin turns it on, where results show, the Passive capture tab, and how to turn it off."
keywords: ["passive capture", "extension", "Chrome", "save pages", "capture this page", "experimental", "billable work", "finance", "privacy", "turn off", "turn on", "accept passive captures"]
---

# Passive capture (experimental)

Passive capture saves the pages you open while you work, so Rightview can find billable work your site may have missed. It is part of the [Rightview Chrome extension](/extension/chrome-extension). It needs the **Passive capture** and **Finance** modules. Medical monitors do not see it.

## Turn it on for a study (site administrators)

Passive capture is off for each study until a site administrator turns it on. A study saves no pages before that.

1. Add at least one web address to the study's [Extension page suggestions](/collections/manage-collections#limit-extension-page-suggestions-site-administrators) list. A study with an empty list saves no pages.
2. Click **Manage** on the study, then open **Study Settings** > **Passive capture**.
3. Turn on **Accept passive captures**.
4. Optional: in **CTMS web address**, enter the address of your CTMS. The extension never saves pages under it.

## Which pages are saved

- The extension saves only the pages on the addresses in the **Extension page suggestions** list of a study that accepts passive captures and that you can open.
- It never saves pages under a study's **CTMS web address**.
- It sends the page without password values or scripts, plus a screenshot.
- It saves up to 200 pages for each browser each day. Your site also has a daily limit. When the site reaches it, the tab says so, and capture starts again the next day.

Rightview reads the saved pages every 3 hours. Results show in [Finance](/finance/finance-desk): pick **Passive capture** in the source filter.

When a Finance item uses a page as evidence, Rightview keeps the page text and the screenshot with the item. Click the item's **Evidence** button, then the **Page text** tab, to read and search the text. For a page that no item uses, Rightview clears the text after it reads the page and deletes the screenshot.

## The Passive capture tab

Open the **Passive capture** tab in the side panel. It shows:

- **Save pages while I work** - your switch. It is on by default.
- **Capture this page** - save the open page now.
- **Pages saved from your browser** - the pages saved for you in the last few days, with the time, the study, and a status such as **Waiting**, **Read**, **Nothing found**, or **Could not read**. A page that Rightview cannot match to a study shows **Needs a study**. Click a page to see its **Title**, **Address**, **Saved** and **Read** times, and **Items found**.

If capture cannot run, the tab says why. For example, **Capture is waiting for web addresses** means that a site administrator must add addresses for your study in **Study Settings**.

## Toolbar icon

While passive capture is on, the Rightview icon in the Chrome toolbar shows **ON**. **OFF** means that page suggestions and capture are paused. **!** means that you must sign in again to keep saving pages. Nothing shows on the page itself.

## Turn it off

- **For yourself:** on the **Passive capture** tab, turn off **Save pages while I work**. Pages already saved stay, and Rightview still reads them for Finance. **Capture this page** still saves the open page when you click it.
- **For a while:** right-click the toolbar icon and select **Pause page suggestions and capture**. The **Passive capture** tab then shows **Resume**.
- **For a study:** a site administrator opens **Manage** > **Study Settings** > **Passive capture** and turns off **Accept passive captures**.
