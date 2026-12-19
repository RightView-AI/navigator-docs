---
sidebar_position: 1
description: "Email a chat answer to a PI for verification and bring the verified answer back to chat."
keywords: ["send to PI", "verify answer", "email", "verified answer", "medical monitor", "inbox", "notifications", "PI response"]
---

# Send answers to a PI

You can send a chat answer to a **Principal Investigator (PI)** or another study contact by email. The contact verifies the answer. The verified answer then comes back into your chat.

## Before you send

1. Make sure the contact is registered for the study. See [PI contacts](/contacts/pi-contacts).
2. Make sure the correct study is selected in the sidebar's **Active study** picker.
3. Wait until the chat answer is complete.

## Send an answer to a contact

1. Below the chat answer, click **Ask a Contact**.
2. In the **Contact** list, select the contact (the first entry is **Choose Contact**).
3. Optional: type a note in **Context (optional)**.
4. Click **Ask a Contact**.

The button changes to **Asked**. Click it again to see when and to whom you sent it. Click **View in Inbox** to open the item in **Notifications**.

The **Contact** list shows only the contacts registered for the study of the answer. Rightview does not send to a contact that is not registered for the study.

If the list is empty, the panel shows **No contacts for** and the study ID. Click **Manage contacts** to add a contact, or ask a site administrator.

If the send fails, the panel shows an error such as **Could not send. Try again.** Click **Ask a Contact** again.

Rightview sends the email from **research@rightview.ai**. If your account has a name, the "From" line shows it, for example *"Jane Doe (Your Site) via Rightview"*. The contact can see who sent the question.

:::tip Low-confidence answers
If an answer is not fully supported by your documents, a note shows below it. Click **Not what you needed? Ask a contact** to send it to a contact.
:::

## Get the contact's answer

When the contact answers, the button changes to **Answered**. The answer shows below the chat message with a label and the name of the contact:

| Label | Meaning |
| --- | --- |
| **Verified response** | The contact signed the answer in the app. Or the contact answered by email, and Rightview confirmed the sending email domain. |
| **Response** | The contact answered by email, and Rightview could not confirm the sending domain. The answer is not verified. |

Point at the label to read what Rightview checked.

The answer also shows as a card with the same label on the **Study Docs** page. For an email answer, the card says **Email response from** and the name of the contact. See [Manage Study Docs](/collections/manage-collections).

## Track in Notifications

1. In the sidebar, click **Notifications**.
2. Use the filters to find an item, for example **Escalations** and **Pending** or **Answered**.
3. Click a card to open it. The card shows the question, the context, and the response of the contact.
4. Click **Open conversation** to go back to the chat.

## Medical monitor inbox

Medical monitors use **My PI Inbox**. It shows the questions that site staff sent to them.

To answer, open the question, type the answer, and sign it:

- **With your password** - type your password and click **Submit answer**.
- **With SSO** - if you sign in to Rightview through your organization's single sign-on, click **Sign with SSO**. Your organization confirms that it is you. If your site requires SSO, the password field does not show.

An answer signed through OpenID Connect shows as a **Verified response**. An answer signed through SAML shows as a **Response**, because the organization's provider can reuse an earlier sign-in.
