---
description: "What passive capture saves in the Rightview Chrome extension, how a site admin turns it on, where results show, the Passive capture screen, and how to turn it off."
keywords: ["passive capture", "extension", "Chrome", "save pages", "capture this page", "experimental", "billable work", "finance", "privacy", "turn off", "turn on", "accept passive captures"]
---

# Passive capture (experimental)

Passive capture saves the pages you open while you work, so Rightview can find billable work your site may have missed. It is part of the [Rightview Chrome extension](/extension/chrome-extension). It needs the **Passive capture** and **Finance** modules. Medical monitors do not see it.

## Turn it on for a study (site administrators)

Passive capture is off for each study until a site administrator turns it on. A study saves no pages before that.

1. Click **Extension settings** in the sidebar and pick the study.
2. In **Extension page suggestions**, add at least one web address and click **Save**. A study with an empty list saves no pages. See [the address rules](/collections/manage-collections#limit-extension-page-suggestions-site-administrators).
3. Under **Passive capture**, turn on **Accept passive captures**.

**Copy a summary for your PI** copies a short text about passive capture.

In **Never capture these websites**, you can list websites that passive capture must never save, for example your CTMS. This list applies to every study at your site.

## Which pages are saved

- The extension saves only the pages on the addresses in the **Extension page suggestions** list of a study that accepts passive captures and that you can open.
- It never saves pages on the site's **Never capture these websites** list.
- It sends the page without password values or scripts, plus a screenshot.
- It saves up to 200 pages for each browser each day. Your site also has a daily limit. When the site reaches it, the screen says so, and capture starts again the next day.

Rightview reads the saved pages every 3 hours. Results show in [Finance](/finance/finance-desk): pick **Passive capture** in the source filter.

When a Finance item uses a page as evidence, Rightview keeps the page text and the screenshot with the item. Click the item's **Evidence** button, then the **Page text** tab, to read and search the text. For a page that no item uses, Rightview clears the text after it reads the page and deletes the screenshot.

## The Passive capture screen

In the side panel, click **More** (**...**) on the home screen, then **Passive capture**. The screen shows:

- **Save pages while I work** - your switch. It is on by default. The info icon says what is saved.
- **Capture this page** - save the open page now.
- **Saved from your browser** - the pages saved from your browser in the last few days, by day.

Filter the pages by **All**, **Waiting**, **Found work**, or **Nothing found**. Click a page to see when Rightview saved and read it, what it found, and the saved screenshot (**Show saved page**). **Change study** moves the items to a different study. **Choose study** shows on a page that needs a study.

A page that gave no items says why, for example **No billable work on this page.**

### Delete saved pages

Click a page, then **Delete**. To delete more than one page, tick the pages and click **Delete**. Rightview deletes the saved text and screenshot. You cannot undo it. Items that Finance already shows stay. You can delete only your own pages.

If capture cannot run, the screen says why. For example, it can say that a site administrator must add web addresses in **Extension settings**.

## Toolbar icon

While passive capture is on, the Rightview icon in the Chrome toolbar shows **ON**. **OFF** means that page suggestions and capture are paused. **!** means that you must sign in again to keep saving pages. Nothing shows on the page itself.

## Turn it off

- **For yourself:** on the **Passive capture** screen, turn off **Save pages while I work**. Pages already saved stay, and Rightview still reads them for Finance. **Capture this page** still saves the open page when you click it.
- **For a while:** right-click the toolbar icon and select **Pause page suggestions and capture**. The **Passive capture** screen then shows **Resume**.
- **For a study:** a site administrator opens **Extension settings**, picks the study, and turns off **Accept passive captures**.
