---
sidebar_position: 1
description: "See the billable work Rightview finds in source records, and build and approve the billing rules that price it."
keywords: ["finance", "billing", "billable", "billing rules", "budget", "CTA", "patients", "passive capture", "invoice capture", "export", "money", "unbilled"]
---

# Finance: billable items and billing rules

**Finance** shows the billable work that Rightview finds for one study. Rightview reads patient source documents in Source QC and the pages that [passive capture](/extension/passive-capture) saves. It matches each item to the study's billing rules. The rules give the amount.

## Who can use Finance

Finance is an optional module. A Site Admin gives it to each user in **Users**. Medical monitors and sponsor administrators do not see it.

All Finance users can build billing rules, match items, mark items, and move items to the correct study. Only Site Admins can change draft rules, approve rules, and export reports. See [Roles and permissions](/reference/roles-and-permissions).

## Open Finance

1. Select a study in the **Active study** picker.
2. Click **Finance** in the sidebar.

Finance opens on the **Patients** tab. The **Billing rules** tab is next to it.

## See billable items

The **Patients** tab lists each patient with billable items, most recently updated first. Each row shows the patient number, the last update, and the **Confirmed**, **Possible**, and **Billable** amounts. Work that belongs to the study, not to a patient, shows in rows by category, such as **Start-up** or **Amendments**.

A line above the list says when the CTMS billing data was last updated, or why there is none.

### Find patients

Click the arrows in a column header to sort. To make the list shorter, use these controls:

- **Search patient number**
- **Categories**
- The source filter (**All sources** or **Passive capture**)
- **Billed or paid**
- The service dates **From** and **To**
- **New since**
- **Has possible items** and **Flagged**

Only the dates and the source filter change the totals. A line under the totals says which dates they cover. Items with no date stay in every date range.

### Read the items

Click a row to see the totals and each item: its date, its billing rule, its amount, and its status.

- **Confirmed** - counted in the total.
- **Possible** - counted in the total, but the source or the rule match needs a check.
- **Bundled**, **No rule**, **Not billable** - not counted.

An amount can show as a range, for example $100 to $400, when some matched rules are not certain. When Source QC and passive capture record the same work, Finance counts it one time.

Each item shows the date it was added and the date it became Confirmed. **New** marks an item added since you last opened that patient. Sort the items by **date** or **amount**. Filter them by status, billing rule, or service date.

Click **Source QC, page N** or **Evidence** under an item to see the page it came from. For a passive capture item, the **Page text** tab shows the saved text, and you can search it. Click **All patients** to go back.

### Record what your site did

1. Tick one or more items.
2. Click **Mark as billed** or **Mark as paid**.
3. Pick the date and click **Save**.

The item shows the mark, the date, and who set it. **Clear billed or paid** removes the mark. A mark does not change the status or the totals. Rightview does not make or send invoices.

You can also do these actions:

- **Add note** - put a note on an item.
- **Flag** - mark an item for review. A flag needs a note.
- **Assign a rule** - shows on an item with **No rule** or with an uncertain rule match. Pick a billing rule. The totals change. **Remove assigned rule** undoes it.

**Invoiced** on an item means that a saved invoice line matches it. Click it to open the line.

### Fix the study of a captured item

- **Change study** - click it on a passive capture item, choose the correct study, and click **Move**.
- **Pages that need a study** - shows above the list when Rightview cannot tell the study of a saved page. Click **This study** or **Not this study**.

## Build billing rules

1. Upload the CTA or budget to the study.
2. On the **Billing rules** tab, click **Build rules from budget** (or **Rebuild from budget**).
3. Tick the files to read. Rightview ticks the likely files for you.
4. If a file is not in Study Docs, use **Missing a file?**. Pick the **Document type…** (**CTA**, **Site budget**, or **Budget amendment**) and click **Upload**. The file can be PDF, Word, Excel, or CSV, up to 32 MB.
5. Click **Build rules**. The dialog shows each step while it builds.

Rightview saves a draft. The rules show **Built from** with the files they came from. Draft rules give amounts before approval. A rebuild keeps the totals for rules that stay the same.

### Change and approve the rules

A Site Admin can change a draft before approval. Click **Add rule**, or use the pencil and bin icons on a rule. Approved rules are read-only until a new draft.

**Approve rules** first shows the changes since the last approved version. **Version history** shows the added, removed, and changed rules of each version, and who edited them.

### Rules that end

A rule can have an end date from the contract. A rule that ends soon shows **Ends in N days**. A rule that ended shows **Ended**. Work done on or after the end date no longer matches the rule.

Each Finance user of the study gets a notification and an email up to 30 days before a rule ends. To keep billing the work, renew or amend the contract, then rebuild the rules.

After you change the rules, click **Match items to rules** to match the study's items again. New items are matched without this step. The screen then shows how many items are new since you last opened each patient, and how the totals changed. **Open the summary in chat** opens the full summary.

## Export a report

Site Admins can export from the **Billing rules** tab:

1. Pick a **From** and **To** date. Leave one empty for no limit.
2. Click **Export report** for the items, or **Export summary** for the totals.

## If Finance does not load

If Finance cannot load, it shows an error with **Try again**. The error does not mean that the study has no data.

## Saved invoice lines

Finance does not list invoice lines on its tabs. To see the lines saved with **Invoice capture** in the [Chrome side panel](/extension/chrome-extension), click **View in Finance** after you save them. You can also click an invoice card in the **Finance** section of **Study Docs**. The list is read only. Click **Finance** (with the back arrow) to return, or **Study Docs** if you came from there.

## Related guides

- [Passive capture](/extension/passive-capture)
- [Chrome side-panel extension](/extension/chrome-extension)
- [Roles and permissions](/reference/roles-and-permissions)
