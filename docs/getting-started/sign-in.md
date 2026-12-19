---
sidebar_position: 1
description: "Sign in to Rightview with single sign-on (SSO), a sign-in link, or a password."
keywords: ["login", "log in", "sign in", "SSO", "single sign-on", "Okta", "Microsoft", "password", "magic link", "sign-in link", "forgot password", "reset password", "expired link", "session timeout", "locked out"]
---

# Sign in

Rightview has three sign-in methods: **single sign-on (SSO)** with your organization's account, a **sign-in link** by email, and a **password**. Your organization decides which methods you can use.

## Start with your work email

1. Open [sites.rightview.ai/login](https://sites.rightview.ai/login).
2. Enter your work email address.
3. Click **Continue**.

Rightview then shows the methods for your organization.

## Sign in with SSO

If your organization signs in through its own provider, for example Microsoft, Okta or Google, Rightview shows **Continue with single sign-on**.

1. Click **Continue with SSO**.
2. Sign in on your organization's page. It opens in a new window.

If Chrome blocks the window, allow pop-ups for the site and try again. If your organization requires SSO, Rightview does not show the sign-in link or the password.

SSO stays off for a site until the Rightview team sets it up with your organization.

## Sign in with a sign-in link

1. After **Continue**, click **Email me a sign-in link**.
2. Open the email from **Rightview Research** (research@rightview.ai) and click the link. Open it on the same device within 30 minutes.

If the email does not arrive, click **Send the link again**. To change the address, click **Use a different email**.

:::tip First-time users
If your account was just created, you get an email with a sign-in link.
:::

## Sign in with a password

1. After **Continue**, click **Sign in with a password**.
2. Enter your password.
3. Click **Sign in**.

If you forgot your password, click **Forgot password?**. Rightview emails a reset link that expires after 30 minutes. An organization that requires SSO has no Rightview password to reset.

:::info Two-factor authentication for privileged accounts
Privileged accounts need an extra sign-in step. These are administrator, site administrator, site editor, private editor, sponsor administrator, and medical monitor accounts. The step is a 6-digit code from an authenticator app. You enter it after your password or sign-in link. If the Rightview team records that your organization's SSO provider requires MFA for all users, SSO users at that site do not enter a Rightview code. See [Two-factor authentication (MFA)](../settings/multi-factor-authentication.md) for setup and troubleshooting.
:::

## If your sign-in link has expired

A sign-in link works once and expires after 30 minutes. If you open an expired or used link, the page says **This sign-in link is invalid or has expired.** Click **Send a new link**. Rightview sends a new link.

## If you're asked to set a new password

Passwords expire after 90 days. An administrator can also require a reset on your account. In either case, signing in with your old password shows a **Set a new password** form. Enter and confirm a new password to finish signing in. The password needs at least 8 characters, with an uppercase letter, a lowercase letter, and a number.

## Limits on wrong attempts

Rightview counts wrong passwords and wrong authenticator codes for each account. After 5 wrong attempts in 15 minutes, Rightview waits before it accepts another attempt. The page shows how long to wait. Wait, then try again. An administrator can reset your authenticator if you cannot sign in.

When you confirm a change with your password, for example when you sign a contact answer or change your password, a wrong password keeps you signed in. Rightview counts it in the same limit.

If your password has expired and your account uses MFA, Rightview asks for your authenticator code before it accepts the new password.

## Session timeout

For security, Rightview signs you out after **60 minutes of inactivity**. The login page then says that you were signed out after a period of inactivity. Sign in again to continue.

If the app looks signed in but actions fail, refresh the page or sign in again.

## Troubleshooting

| Issue | What to try |
| --- | --- |
| Sign-in link email not arriving | Check spam/junk folders. Confirm your email matches the one your admin registered. |
| Link expired | Return to the login page and request a new link. |
| **Single sign-on is not set up for this email** | Use a sign-in link or your password. Ask your administrator if your organization uses SSO. |
| SSO window does not open | Allow pop-ups for sites.rightview.ai and click **Continue with SSO** again. |
| Invalid email or password | Reset your password or contact **support@rightview.ai**. |
