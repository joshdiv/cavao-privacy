# Cavao Privacy Policy

**Effective date:** December 9, 2026
**App:** Cavao (Android package `com.joshdiv.cavao`)
**Developer:** Josh Divinagracia
**Contact:** YOUR-EMAIL@example.com

Cavao is a free app that alerts you when the Professional Regulation Commission (PRC) of the Philippines releases licensure exam results, and helps you check whether your name appears on the published list.

**Cavao is an unofficial app. It is not affiliated with, endorsed by, or connected to the PRC or any government agency.** It uses only information that PRC publishes publicly on its website.

This policy explains what information Cavao handles, where it goes, and the choices you have. It is written to be read, so we keep it short.

## The short version

- The name you enter stays **on your phone**. We do not store your real name on our servers.
- We store a notification token and the exams you track, so we can send you alerts.
- We do not sell your data, show ads, or use your information for advertising or profiling.
- You can remove your data from the app at any time.

## What stays on your phone

When you set up Cavao, you may enter:

- your first, middle and last name, an optional suffix (such as Jr.), and an optional other surname (such as a maiden or married name)
- the exam, exam date and testing center you track
- study progress and any PDFs you import into the app's library

This information is saved only in the app's storage on your device. We do not receive a copy of it. Deleting the app, or using "Remove all tracked exams" in Settings, removes it from your phone.

## How the name check works

When PRC publishes a list of successful examinees, our system converts each listed name into a one-way scrambled code (a hash) and stores only that code. When you check your name, the app does the same conversion on your phone and compares the code. Your plain, readable name is never sent to our servers, and the stored codes cannot be turned back into a name list by us. The app tells you whether a matching entry was found. A match or a non-match is informational only and is **not** an official confirmation. Always verify results on the PRC's official website.

## What we store on our servers

To send you alerts, our servers store:

- **Push notification token:** an identifier for your phone, used to deliver alerts.
- **Tracked exam IDs:** which exam schedules you chose to track, so we know which releases to alert you about. This is linked to your push token, not to your name.
- **Public PRC data:** the list of released results, exam schedules, and the scrambled name codes described above. This is derived from public PRC publications.

If you choose to sign in with an email address (optional), your email address and account details are handled by our authentication provider so that you can sign in. Signing in is not required to use Cavao.

## Information we collect automatically

- **Crash and error reports.** We use Sentry to receive crash reports so we can fix bugs. These reports can include your device model, operating system version, app version, and technical details about the error. We do not intentionally include your name in them.
- **Basic technical logs.** Our hosting provider may keep standard server logs, such as request time and IP address, for security and reliability.

## Notifications

Cavao asks for permission to send notifications. You can turn them off at any time in your phone's settings. Without notifications, the app cannot alert you when results are released. Notifications are used only to tell you about result releases.

## Services we use

Cavao relies on these providers, who process data on our behalf only as needed to run the app:

- **Supabase:** database and server functions.
- **Expo (Expo Push Service):** delivers notifications to your phone.
- **Google Firebase Cloud Messaging:** delivers notifications on Android.
- **Sentry:** crash reporting.
- **GitHub:** runs the automated process that reads PRC's public result lists.

Each provider has its own privacy policy. We do not share your information with anyone else, and we do not sell it.

## How long we keep data

- Released results and the scrambled name codes derived from them are deleted automatically after about 30 days.
- Your push token and tracked exam IDs are kept while you use the app. They are removed when you use "Remove all tracked exams" in Settings, and tokens that stop working are cleaned up.

## Your choices and rights

You can:

- edit or remove your tracked exams and name details in the app
- remove all tracked exams in Settings, which also clears your notification subscriptions on our servers
- turn off notifications in your phone's settings
- uninstall the app, which stops all alerts
- contact us at the email above to ask what we hold about you or to ask us to delete it

If you are in the Philippines, you have rights under the Data Privacy Act of 2012 (Republic Act No. 10173), including the right to be informed, to access and correct your data, to object to processing, and to request erasure. Contact us and we will respond promptly.

## Children

Cavao is intended for adults taking professional licensure exams. It is not directed at children under 13, and we do not knowingly collect their information.

## Security

We use reasonable technical measures to protect the information we store, including keeping your readable name off our servers. No system is completely secure, so we cannot guarantee absolute security.

## Changes to this policy

We may update this policy as the app changes. When we do, we will change the effective date above, and for significant changes we will tell you in the app.

## Contact

Questions or requests about privacy: **YOUR-EMAIL@example.com**
