---
sidebar_position: 1
description: "See the billable work Rightview finds in source records, and build and approve the billing rules that price it."
keywords: ["finance", "billing", "billable", "billing rules", "budget", "CTA", "patients", "passive capture", "invoice capture", "export", "money", "unbilled"]
---

# Finance: billable items and billing rules

**Finance** shows the billable work that Rightview finds for one study. Rightview reads patient source documents in Source QC and the pages that [passive capture](/extension/passive-capture) saves. It matches each item to the study's approved billing rules. The rules give the amount.

## Who can use Finance

Finance is an optional module. A Site Admin gives it to each user in **Users**. Medical monitors and sponsor administrators do not see it.

All Finance users can build billing rules, match items, and move items to the correct study. Only Site Admins can approve rules and export reports. See [Roles and permissions](/reference/roles-and-permissions).

## Open Finance

1. Select a study in the **Study collection** picker.
2. Click **Finance** in the sidebar.

Finance opens on the **Patients** tab. The **Billing rules** tab is next to it.

## See billable items

The **Patients** tab lists each patient with billable items, and the **Confirmed** and **Possible** amounts. Work that belongs to the study, not to a patient, shows in rows by category, such as **Start-up** or **Amendments**.

Use **Search patient number**, the source filter (**All sources** or **Passive capture**), the show filter, and **Has possible items** to make the list shorter.

Click a row to see each item, its billing rule, its amount, and its status:

- **Confirmed** - counted in the total.
- **Possible** - counted in the total, but needs evidence that is not in the source yet.
- **Bundled**, **No rule**, **Not billable** - not counted.

Click **Source QC, page N** or **Captured page** under an item to see the page it came from. Click **All patients** to go back.

### Fix the study of a captured item

- **Change study** - click it on a passive capture item, choose the correct study, and click **Move**.
- **Pages that need a study** - shows above the list when Rightview cannot tell the study of a saved page. Click **This study** or **Not this study**.

## Build billing rules

1. Upload the CTA or budget to the study.
2. On the **Billing rules** tab, click **Build rules from budget** (or **Rebuild from budget**).
3. Tick the files to read. Rightview ticks the likely files for you.
4. Click **Build rules**.

Rightview saves a draft. A Site Admin then clicks **Approve rules**. Amounts come only from approved rules.

After you change the rules, click **Match items to rules** to match the study's items again. New items are matched without this step.

## Export a report

Site Admins can export from the **Billing rules** tab:

1. Pick a **From** and **To** date. Leave one empty for no limit.
2. Click **Export report** for the items, or **Export summary** for the totals.

## Saved invoice lines

Finance does not list invoice lines on its tabs. To see the lines saved with **Invoice capture** in the [Chrome side panel](/extension/chrome-extension), click **View in Finance** after you save them. You can also click an invoice card in the **Finance** section of **Study Documents**. The list is read only. Click **Back to Finance** to return.

## Related guides

- [Passive capture](/extension/passive-capture)
- [Chrome side-panel extension](/extension/chrome-extension)
- [Roles and permissions](/reference/roles-and-permissions)
