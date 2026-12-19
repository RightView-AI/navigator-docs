---
sidebar_position: 1
title: Users & site capacity
description: "Invite teammates, give users modules, and check your site's usage against its plan limits."
keywords: ["invite user", "study access", "which studies", "add user", "new teammate", "seats", "licenses", "plan limits", "usage", "modules", "site admin"]
---

# Users & site capacity

Site administrators can invite new teammates and see how their site's usage compares to its plan limits, without waiting on a platform administrator.

## Invite a teammate

1. Open **Users** in the sidebar, on the **Site users** tab.
2. Click **Invite user**.
3. Enter the new teammate's **Email** (required) and **Name** (optional).
4. Under **Which studies can they see?**, choose one option:
   - **All studies** - the user sees every study at your site. A study that you later share with specific people only does not include them automatically.
   - **Studies I choose** - search by study or sponsor and tick each study the user needs.
5. Click **Invite**.

The new teammate receives an email with a sign-in link. Each row in the list shows the person's role and when they last signed in, or **Never logged in**. They're added with the standard **User** role and no modules; contact **support@rightview.ai** to assign a different role. To give them modules, see [Give a user modules](#give-a-user-modules).

## Change which studies a user sees

Each row in **Site users** shows the studies the user sees, for example **Sees: all studies** or **Sees: 3 of 12 studies**. To change it, click **Edit** next to that line. The **Study access** dialog opens. Change the studies and save.

Site administrators and administrators always see every study at the site, so their rows have no **Edit**. A medical monitor sees only the studies an administrator assigned.

## Give a user modules

A user sees **Visits**, **Finance**, and their tabs only when the site has the module and the user has it too.

1. Open **Users** in the sidebar, on the **Site users** tab.
2. Find the user. Use the switches under their name: **Source QC**, **Patients**, **Schedule of Assessments**, **Finance**, **Pre-screening**, and **Passive capture**. Only modules that your site has show.
3. Turn a switch on or off. The change saves right away and applies on the user's next request. **Passive capture** needs **Finance**: turning on **Passive capture** also turns on **Finance**, and turning off **Finance** also turns off **Passive capture**.

Administrators and site administrators always get every module of the site, so their rows say **All site modules (role)**. You cannot give a module that your site does not have. A Rightview platform administrator turns modules on for a site. To add a module to your site, contact your Rightview representative. Only a platform administrator changes modules for sponsor administrators and platform administrators.

## Site capacity

Capacity meters show usage against your site's plan limits:

| Meter | Where it shows |
| --- | --- |
| **Users** | **Users** page, **Site users** tab |
| **Studies** | **Create New Study** dialog |
| **Documents** | **Add document** in **Study Docs**, for the selected study |
| **Source documents** | **Source QC** |

- If your site is at its user limit, **Invite user** is disabled. Rightview shows who to contact for more capacity.
- If a study or your site is at a limit, the upload or create action is blocked. A message tells you who to contact.

## Export site data

On the **Site users** tab, click **Export site data** to download your site's documents, protocols, and chat history as a JSON file.

## Related guides

- [Restrict study and document access](/collections/manage-collections#restrict-study-and-document-access)
- [Roles & Permissions](/reference/roles-and-permissions)
- [Insights and Audit Log](/admin/site-settings)
