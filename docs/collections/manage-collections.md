---
sidebar_position: 2
description: "Manage studies on the Study Docs page: cards, versions, rename, delete, restrict access, and personal documents."
keywords: ["study docs", "study documents", "collection", "version history", "protocol", "rename", "delete", "CTMS", "access control", "restrict", "permissions", "confidential", "private", "personal document", "who can see", "share"]
---

# Manage Study Docs

The **Study Docs** page shows the documents, verified answers, and artifacts for the active study, in folders.

## Open the Study Docs page

Click **Study Docs** in the sidebar. The study name at the top shows the active study. To change it, click the name and select another study. Type in the filter box to find a study by ID or sponsor.

## The Active study picker

The study you select here is also the study in the sidebar's **Active study** picker. The picker sets the study for every item in the **Active study** group: chat, **Notifications**, **Study Docs**, **Visits**, **Source QC**, and **Finance**. Change it in one place and all views change.

:::tip Refresh keeps your place
The page address includes the current view (for example `?view=collections`), so a refresh or a shared link opens the same view.
:::

When you return to the Rightview tab or window, the document list refreshes. A page you saved with **Save page** in the Chrome extension then shows without a page refresh.

## Find an item

Type in **Search this study…** to filter by title or label, or click a filter chip:

- **All**
- **Documents** - files uploaded to this study.
- **ISF / TMF** - regulatory records, such as IRB approvals, consent forms, CVs, training records, and logs. The document type decides this.
- **Knowledge** - verified answers and AI-curated notes.
- **Artifacts**
- **Site-wide** - documents for every study at your site.

A line under the chips says what the selected chip holds.

## Folders and views

Items are in folders with the same names as the chips. Click a folder name to close or open it.

Select **Cards view** or **List view**. In the list, sort by **Name**, **Type**, **Version**, **Date**, **Owner**, or **Visibility**. Rightview keeps your choice of view in this browser.

## Read the cards

Each card has a colored label:

- **Document type** (for example **Protocol Document** or **Lab Manual**) - a shared study document.
- **Personal** - only you can see it. See [Personal documents](#personal-documents).
- **Confidential** - sealed from site administrators. See [Confidential documents](#confidential-documents).
- **Verified response** or **Response** - a contact's answer to a question. **Verified response** means the contact signed the answer in the app, or sent it by email from a confirmed email domain. The card says **Answered by** or **Email response from** and the contact's name.
- **Artifact** - a saved artifact. See [Save and share artifacts](/artifacts/save-and-share).
- **Site-wide** - a document for all studies at your site.

Each card also shows who can see it: **Just me**, **Everyone in this study**, **Confidential**, or **Everyone at my site**. An artifact shows who it is shared with.

Click a card to open it. A document opens in the viewer. A contact answer or an artifact opens in a dialog.

A contact answer shows the question, the answer, who answered and when, and the sources cited in the chat. **Open chat** shows if you can open that chat.

## Shortcuts to other records

The page also has shortcuts to records that live in other views. A shortcut opens the record in its own view, and you cannot change a record from it. The search box finds shortcuts.

| Shortcut | Where it shows | What you need | Opens |
| --- | --- | --- | --- |
| **Schedule of Assessments** card | Above the documents | A saved schedule and the **Schedule of Assessments** module | **Visits → Schedule of Assessments** |
| **Patient source documents** | Below the documents | The **Source QC** module | **Source QC** |
| **Finance** section | Below the documents | The **Finance** module | The **Billing rules** tab, or **Saved invoice lines** for an invoice card |

- The Schedule of Assessments card shows **Draft** or **Approved**, the version, and the save date.
- A patient source document card shows the subject and visit, or the file name if there is no link, and a badge: **Analyzing…**, **Failed**, **Pass**, **Issues found**, or **Complete**.
- The Finance section starts with the **Billing rules** card (**Approved** or **Draft**, number of rules, save date). An **Invoice** card follows for each saved invoice. It shows how the lines came in (**File import**, **CTMS sync**, or **Screen capture**), the number of lines, the total, and the date of the last update.

A section shows its first row. Click **Show all** or **Collapse**, and **Load more** for the next cards. After a shortcut opens a record, click **Study Docs** (with the back arrow) at the top to go back.

## Card actions

Click the **...** menu on a card. The actions depend on your role and the item.

| Item | Actions |
| --- | --- |
| Document | **Download**, **Amend**, **Rename**, **Manage access**, **Version history** (only when it has more than one version), **Delete** |
| Contact answer | **Delete** (site administrators and administrators) |
| Artifact | **Download PDF**, **Download Word**, **Download Excel** (only when the artifact has a table), **Print**. The creator also sees **Edit**, **Share**, and **Delete**. |
| Site-wide document | **Download**. Site administrators and administrators also see **Choose studies** and **Delete**. |

Sponsor-managed documents have no **Amend**, **Rename**, or **Delete**. Only the sponsor can change them. On a personal document, you see **Download**, and **Delete** if you uploaded it. On a confidential document, members see **Manage access** and **Delete**, and there is no **Download**.

**Delete** asks you to confirm before it removes a document, a contact answer, or an artifact. You cannot undo it. When you delete the current version of a document, Rightview also deletes its earlier versions. The dialog says so.

A document opens in a preview. PDFs, images, Word (.docx), Markdown, and CSV files show in the preview. A text file (.txt) has **Download** only.

## Document versions

When you amend a shared document, Rightview keeps the earlier version. A document with more than one version shows **Version N** on its card.

1. Click the **...** menu on the card, then **Version history**.
2. The list shows each version with its date and who uploaded it. The newest is marked **Current**.
3. Click **Open** to read an earlier version. Its preview says **Older version**.

Earlier versions are read-only. Chat searches only the current version of each document. A citation from an earlier version says **Older version**.

## Rename a document

Site administrators, site editors, and administrators can rename a shared study document. Click the **...** menu on the card, then **Rename**. Type the new name, keeping the same file extension (for example `.pdf`), and click **Rename**. The new name applies to every version. The file itself does not change. You cannot rename a personal or confidential document.

## Create a study (site administrators)

Click **New Study** at the top right, or click the study name and select **+ Create New**. Then follow [Create a new study](/collections/upload-documents#create-a-new-study).

## Rename a study (site administrators)

1. Select the study and click **Manage**. The **Study settings** dialog opens on the **Study Settings** tab.
2. Change the **Protocol ID** or **Sponsor name**, then click **Save**.

The new name shows everywhere, including chat and artifacts. Choose the final protocol ID carefully.

## Link a study to a CTMS study (site administrators)

If your site has a CTMS, link each Rightview study to its CTMS study. **Patients**, **Finance**, chat, and protocol access then read the study you link. The two names can differ.

1. Select the study and click **Manage** to open **Study Settings**.
2. In **CTMS study**, read the current link: **Not linked**, **Linked to** a study, or **Marked as not in the CTMS**.
3. Click **Use this study** on a **Suggested CTMS study**, or pick a study from the list. Pick **Not in the CTMS** if the study has none.
4. Click **Save link**.

A CTMS study can link to one Rightview study only. A CTMS study that another Rightview study uses shows that study's name, and you cannot pick it. To remove a link, click **Clear link**. When you change or clear a link, Rightview marks the billing rows from the old study for review in Finance.

With no link, Rightview reads the CTMS study that has the same name as the Rightview study. If another Rightview study already reads that CTMS study by name, Rightview warns you before you save. Click **Link anyway** or **Cancel**. The other study shows no data until you link it to its own study. **Patients** and **Finance** show a notice for an unlinked study. Site administrators see **Link it in Study settings**, and other users see **Ask a site admin to link it in Study settings.**

## Limit extension page suggestions (site administrators)

The Chrome extension can suggest a view on the page you open, for example **Run Source QC** on a source document. By default it can suggest on every page. You can limit suggestions for a study to your site's own systems, for example the EHR, the EDC, and the CTMS. The extension then does not read other pages for suggestions.

1. Click **Extension settings** in the sidebar and pick the study.
2. In **Extension page suggestions**, type one web address on each line, for example `https://ehr.example-hospital.org/`.
3. To allow PDFs and pages that users open from their computer, select **Local files**.
4. Click **Save**.

Rules for each address:

- It must start with `http://` or `https://`. A path is optional, and an address with a path covers the pages under it. For example, `https://edc.example.com/study/123/` covers `.../study/123/visits` but not `.../study/1234`.
- To cover a domain and all its subdomains, start the host with `*.`, for example `https://*.example-hospital.org/`. You cannot use `*` anywhere else.
- Type a port only when the system does not use the standard port, for example `https://ctms.example.org:8443/`. Type an IP address in full, for example `http://10.0.0.5/`.
- `www.` does not change which pages an address covers, except after `*.`. `http` and `https` cover the same pages, unless the address has a port. If you leave out `http://` or `https://`, Rightview adds `https://`, except for an address with a port.
- You can add up to 25 addresses. Rightview addresses are not allowed.

Rightview checks each address when you click **Save**. If one is not valid, it shows a message and saves nothing. It then shows the addresses in a standard form, without duplicates. To suggest on every page again, delete all addresses and click **Save**. With an empty list, [passive capture](/extension/passive-capture) saves no pages for the study.

The list applies to the study a user picks in the side panel, and needs extension version 1.9.0 or later. Each change is recorded in the audit log with the old and new list. Captures that users start themselves are not limited: **Use current tab**, **Save page**, Source QC, **EDC check**, Pre-screening, and Invoice capture.

## Turn the AI curator on or off (site administrators)

The AI curator learns from chats in a study. It is off by default, and a site administrator turns it on for each study. After a chat turn, it saves facts that a study document or a contact answer states. Each fact is an **AI-curated** entry that later answers can cite. It never saves a fact that only a user stated.

To change it, select the study, click **Manage**, open **Study Settings**, and turn the **AI curator** switch on or off. When it is off, the curator adds no new entries and chat stops using the existing ones. Rightview does not delete them, and they stay in the **Knowledge** filter.

## Delete a study (site administrators)

1. Click **Manage**, then the **Delete** tab.
2. Click **Delete this study**, type the protocol ID, and click **Permanently delete study**.

This deletes the study and all its Study Docs. You cannot undo it.

## Upload status

While a new study uploads, the page shows **Uploading document 1 of 3. Documents show here as each one finishes.** The new study stays selected. A progress message also shows on every page. See [Follow upload progress](/collections/upload-documents#follow-upload-progress). The **Active study** picker shows the status next to the study, for example **Uploading 45%** or **Upload failed**.

## Failed uploads

If the last upload to a study failed, a message above the cards starts with **Last upload to this study failed:** and gives the reason. Click **Dismiss** to remove it. Site administrators also see a warning mark next to the study in the study list.

## Best practices

1. Keep document types accurate. Chat citations show these labels.
2. Amend documents promptly, so staff know which version is current.
3. Use one study per protocol. Do not split a protocol across studies.

## Restrict study and document access

Site administrators can limit who can use a study's Study Docs and who can see a document in it. Use this when a protocol has sensitive appendices, or when only some staff must use some files. Site administrators can always see all studies at their site.

### Set study access

1. Select the study and click **Manage**. The **Study settings** dialog opens on **Study Settings**.
2. Under **Study Docs access**, choose **All site users** or **Specific users only** and select the users.
3. Click **Save access**.

Users who are not on the list do not see the study in chat or in study lists. The rule applies to every document unless a document has its own rule. You can also set access when you create a study, or when you [invite a user](/admin/site-capacity-and-users#invite-a-teammate). See [Create a new study](/collections/upload-documents#create-a-new-study).

### Set document access

1. On the document card, click the **...** menu, then **Manage access**.
2. Choose **All site users** to use the study rule, or **Specific users only** to set a different list.
3. Click **Save access**.

### Confidential documents

A confidential document is sealed from site administrators. Only the uploader, the members the uploader adds, and platform administrators can see it or ask about it in chat. Use it for files such as a clinical trial agreement or a budget. This is stronger than document access, because a site administrator can see and change document access.

To upload one:

1. On **Study Docs**, click **Upload** and add the files.
2. Under **Who can see this?**, select **Confidential**. Only Private Editors and platform administrators see this choice.
3. Under **Members**, type a name or email address and pick each member. Each must be an active user at your site. You always keep access.
4. Click **Next: Name Files →**, type a document type for each file, and click **Upload**.

The card shows a **Confidential** label. See [Roles and permissions](/reference/roles-and-permissions).

#### Change who can see a confidential document

The uploader, other members, and platform administrators can change the members. Click the **...** menu on the card, then **Manage access**. Select the people who must see the document, clear the others, and click **Save access**. You always keep access. There is no **All site users** option, because the document must stay sealed from site administrators.

### Tips

- Restrict the **study** when a small team must use the full protocol.
- Restrict a **document** when one manual or appendix must stay private in an open study.
- After you change access, tell affected users to refresh the app.

## Personal documents

A **personal document** is a file that you upload to a study for your own use, such as working notes, a draft, or a reference copy. Rightview reads it when it answers your questions in chat. Only you can see it, and it never goes into anyone else's chat answers. Other site users, medical monitors, sponsors, and site administrators cannot see it. Platform (Rightview) administrators can see it only for support.

You cannot share a personal document. If a team needs a file, upload a shared document and [restrict its access](#restrict-study-and-document-access).

### Upload a personal document

From the **Study Docs** page:

1. Click **Upload** and add the file.
2. Under **Who can see this?**, select **Just me**.
3. Click **Next: Name Files →**, type a document type (for example `my notes`), and click **Upload**.

From chat:

1. Select the study in the **Active study** picker. The **+** button left of the message box shows only when a study is selected.
2. Click **+**. The **Add a personal document** panel opens.
3. Add the file, type a document type, and click **Upload**.

A status line above the message box shows the progress, then **Added** with the file name. If the upload fails, it shows the reason. A progress message also shows in the corner of every page. See [Follow upload progress](/collections/upload-documents#follow-upload-progress). A personal document always belongs to one study.

### Replace or delete a personal document

To replace one, upload a new personal document with the **same document type**. It replaces only your personal document of that type, not the shared document or other users' personal documents.

To delete one, click the **...** menu on the card with the **Personal** label, then **Delete**. This frees one of your personal document slots in that study.

### Limits

Personal documents accept the [same file formats as shared uploads](/collections/upload-documents#supported-file-types). By default each file can be up to 5 MB, and you can have 5 personal documents per study. Your site can have a different number of personal documents. Put larger files, or content the team needs, in a shared document. A shared document can be up to 100 MB. See [File size limit](/collections/upload-documents#file-size-limit).

## Related guides

- [Upload documents](/collections/upload-documents)
- [Roles and permissions](/reference/roles-and-permissions)
