# Incoming – Privacy Policy

**Effective date: 14 December 2026**

Incoming is an Android app for Samsung Galaxy phones that keeps track of your bills and deliveries. It is made by **LumenUI Studios** ("we", "us"). This policy explains what data the app collects, how it is collected, why, and the choices you have.

Questions or requests: email <oblivion@incomingapp.uk>.

## 1. Summary

- You need an account to use Incoming. You can sign in with Google, GitHub or a link we email you.
- Your bills, deliveries and app settings are saved **only on your phone** (and on your Galaxy Watch, if you connect one). We never upload them, unless you turn on family sharing, and then only encrypted so that we can't read them.
- We don't show ads, don't use analytics, and never sell your data.

## 2. What we collect and how

| Data | What it is | How it's collected | Why |
|---|---|---|---|
| Account details | Your email address. If you sign in with Google or GitHub, also your name, profile photo and that account's ID (and GitHub username). | From Google or GitHub when you sign in with them, or from you when you choose email sign-in. Sign-in is handled by Firebase Authentication. | To create your account and keep it secure. |
| Sign-in and security data | IP address, device information and sign-in times. | Collected automatically by Firebase Authentication when you sign in. | To protect your account and prevent abuse. |
| Bills and deliveries | Names, amounts, due days, payment status and history, carriers, delivery steps, order numbers, subscription IDs, providers, receipt numbers and, on a bill, the payee's account number. | You type them in, or the app finds them in Gmail or Outlook if you connect them. Stored on your phone and in your own phone backup (see below). | To show them to you and send delivery notifications and bill, free-trial, return, price and payment alerts. |
| Bills you add as a PDF, photo or scan | The file, and the payee, amount, due date and reference read from it. | You choose, scan or share the file. It is read on your phone with Google's ML Kit. The latest bill from each provider is kept in the app's private storage on your phone. It is never uploaded and is not part of any backup. | To add your bills without typing. |
| Gmail and Outlook (only if you connect them) | Emails from the last 30–40 days whose subjects look like orders, shipping updates, receipts or payment results. | Read through Google's Gmail API or Microsoft Graph with read-only permission you give. Processed on your phone only; the emails are never uploaded, stored or read by a person. Only the details added to your lists are kept. | To add deliveries and subscriptions for you. |
| Backups | Your bills and deliveries (and, in Android backup, app settings). Not your sign-in or your Gmail or Outlook permission. | When you tap Back up now, saved to a hidden Incoming folder in your own Google Drive (Drive API, `drive.appdata` permission you give). Android backup also saves them, end-to-end encrypted, to your Google account, and Samsung Smart Switch copies them to a new phone. We can't access any of these backups. | So your lists come back after reinstalling or on a new phone. |
| Galaxy Watch (only if you connect it) | Names, steps and due dates of your parcels on the way and next bills. | Sent from your phone directly to your paired watch over the watch connection (Wear OS Data Layer), after you enter the code shown on the watch. Not sent to us. | To show them on your watch. |
| App settings | Theme and accessibility choices. | Saved only on your phone when you change them. | To remember your preferences. |
| Update checks | Your app version. | Checked with the Google Play Store app on your phone when you open About Incoming. | To tell you when a newer version is available. |
| Family sharing (only if you turn it on) | The name you choose and the names, amounts, due dates and delivery steps you share. Also which accounts are in the same family, and when the list last changed. | Encrypted on your phone with a key made from the family code, then stored on our server. We never get the code, so we can't read the list. Anyone who has the code and an Incoming account can. | So family members can see each other's lists. |
| Support messages in the app | What you write, our answers, your account ID, phone model, Android version and app version. | When you send a message in Settings › Contact support › Message us. | To answer you and fix problems. |
| Agreements | Your account ID, the version of the terms you agreed to, the app version whose changes you confirmed reading, and when. | When you tap Continue after an update. | To know which terms apply to you. |
| Support emails | Your email address and what you write. If you use Report a problem, also your phone model, Android version and app version. | Only when you email us. | To answer you and fix problems. |

We don't collect your location, contacts, payment card details or advertising ID. Photos and files are read only when you choose or share one.

**Google user data.** Incoming's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Gmail data is used only to add deliveries and subscriptions to your lists, and Google Drive access only to store and read your own Incoming backup. Neither is transferred to anyone, used for ads, or read by humans. To delete the Drive backup, open Google Drive › Settings › Manage apps › Incoming. You can disconnect Gmail in Settings, or remove access at myaccount.google.com/permissions.

**Microsoft user data.** If you connect Outlook, Incoming asks Microsoft for read-only mail access (`Mail.Read`) and your email address (`User.Read`). Emails are read on your phone only to add deliveries and subscriptions; they are not transferred to anyone, used for ads, or read by humans. You can disconnect Outlook in Settings, or remove access at account.microsoft.com › Privacy › Apps and services.

## 3. Who we share it with

- **Google (Firebase)** provides sign-in and sign-in emails, and processes this data on our behalf. See <https://firebase.google.com/support/privacy>.
- **Google (ML Kit)** runs on your phone to scan and read bills. The bill stays on the phone, but ML Kit can send Google technical data such as device model, app version, performance and errors. See <https://developers.google.com/ml-kit/terms>.
- **Supabase** stores family sharing data, support messages and agreements for us on servers in the EU (Frankfurt). Like any web server, it also processes your IP address when the app connects. See <https://supabase.com/privacy>.
- **Microsoft**, if you connect Outlook: you sign in with Microsoft, and Microsoft Graph sends your emails to your phone, under Microsoft's privacy statement: <https://privacy.microsoft.com/privacystatement>.
- **GitHub**, if you sign in with GitHub, under its own privacy statement: <https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement>.

We don't sell or rent your data, and we don't share it with anyone else unless the law requires it.

## 4. Where it's stored and for how long

- Account data is stored by Firebase (Google Cloud) until you delete your account.
- Bills, deliveries and settings stay on your phone until you delete them, your account or the app.
- Family sharing data is deleted when you leave the family, sign out or delete your account. Uninstalling the app doesn't remove it.
- Support messages in the app and agreements are kept until you delete your account.
- Support emails are kept for as long as needed to answer you, then deleted.

## 5. Your choices and rights

- You can sign out at any time.
- You can delete your account in the app: **Settings › Account › Delete account**. This removes your account, what we store about you on our server, and all app data on your phone.
- Without the app, email <oblivion@incomingapp.uk> from your account's email address, as described at <https://incomingapp.uk/delete-account>. We delete it within 30 days.
- Depending on where you live (for example under the GDPR or CCPA), you may have the right to access, correct, delete or move your data, or to object to how it's used. To make a request, email <oblivion@incomingapp.uk>. You may also complain to your local data protection authority.

## 6. Children

Incoming is not meant for children under 13, or under the minimum age for consent to data use in your country. We don't knowingly collect their data. If you believe a child has created an account, contact us and we will delete it.

## 7. Security

Family lists are end-to-end encrypted (AES-256). Sign-in uses Google's, GitHub's and Microsoft's systems, and data is sent over encrypted (HTTPS) connections. No method of storage or transfer is completely secure, but we work to protect your data.

## 8. Changes to this policy

If we change this policy, we will update the effective date above. If the changes are significant, we will tell you in the app. The full history of this document is visible in this repository.
