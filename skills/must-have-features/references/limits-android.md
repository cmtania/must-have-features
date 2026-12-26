# Android limits that change feature plans

Checked against the linked pages on 2026-12-26. Rules change, so open the link before relying on one. Read the sections that fit the app.

Contents: every app, payments, alarms and notifications, health, money, photos and media, people and content, kids, location

## Every app

| Limit | What it means for the plan | Source |
|---|---|---|
| Personal developer accounts created after November 13, 2023 must run a closed test with at least 12 testers for 14 days in a row before release | Recruit testers early. It affects the launch date | [Google Play](https://support.google.com/googleplay/android-developer/answer/14151465) |
| If users can create an account, they must be able to delete it in the app and through a web link | Sign-up brings a deletion feature and a small web page | [Google Play](https://support.google.com/googleplay/android-developer/answer/13327111) |
| When the phone is idle, Android delays network access, background jobs and ordinary alarms | Use WorkManager for sync, and don't promise exact times | [Android](https://developer.android.com/training/monitoring-device-state/doze-standby) |
| Apps for Android 17 and higher may ask for the contact list only if the system contact picker isn't enough | Use the picker for inviting friends or splitting bills | [Google Play](https://support.google.com/googleplay/android-developer/answer/14115180) |
| Some phone makers add their own battery limits | Test on several brands. Add a help page for affected phones | General platform knowledge, not checked against a page |

## Payments

| Limit | What it means for the plan | Source |
|---|---|---|
| Digital features and content sold in the app must use Google Play's billing system, with exceptions listed in the policy | Include store fees in the price. Check the exceptions for each launch country | [Google Play](https://support.google.com/googleplay/android-developer/answer/9858738) |
| Physical goods and services, such as groceries, flights, gym memberships, food delivery and event tickets, must not use Google Play billing | Shopping, food, travel and tickets need another payment provider | [Google Play](https://support.google.com/googleplay/android-developer/answer/9858738) |

## Alarms and notifications

| Limit | What it means for the plan | Source |
|---|---|---|
| Android 14 no longer grants `SCHEDULE_EXACT_ALARM` by default to most newly installed apps that target Android 13 or higher | To-do and habit apps need a settings prompt, or must accept approximate times | [Android](https://developer.android.com/about/versions/14/changes/schedule-exact-alarms) |
| `USE_EXACT_ALARM` is granted automatically, but only for apps whose core function needs precise timing, such as alarm, timer and calendar apps | Suits an alarm clock. Don't plan on it for a general productivity app | [Google Play](https://support.google.com/googleplay/android-developer/answer/13161072) |
| On Android 14 and higher, full-screen alerts are granted by default only to apps with alarms or calls as a core function, after a declaration | Other apps must ask the user and work without it | [Google Play](https://support.google.com/googleplay/android-developer/answer/13392821) |
| On Android 13 and higher, notifications are off for new installs until the user allows them | Ask when the user sets the first reminder, not at launch | [Android](https://developer.android.com/develop/ui/views/notifications/notification-permission) |

## Health

| Limit | What it means for the plan | Source |
|---|---|---|
| New developers have not been able to sign up for the Google Fit APIs since May 1, 2024 | Use Health Connect or the Recording API. Ignore older tutorials | [Android](https://developer.android.com/health-and-fitness/health-connect/migration/fit) |
| Health Connect counts steps on the device on Android 14 and higher with SDK extension 20 or higher | Older phones need another source | [Android](https://developer.android.com/health-and-fitness/health-connect/features/steps) |
| The Recording API on mobile records steps in a battery-efficient way without a Google Account | A good base for a simple step counter | [Android](https://developer.android.com/health-and-fitness/recording-api) |
| Every published app must complete the Health apps declaration, even without health features | Add it to the release checklist | [Google Play](https://support.google.com/googleplay/android-developer/answer/14738291) |

## Money

| Limit | What it means for the plan | Source |
|---|---|---|
| SMS permissions are restricted. SMS-based money management is a listed exception, and budgeting apps may not share non-financial or personal SMS history | Reading bank texts needs a declaration and Google's approval. Have manual entry ready | [Google Play](https://support.google.com/googleplay/android-developer/answer/10208820) |
| Developers must complete the Financial features declaration | Add it to the release checklist | [Google Play](https://support.google.com/googleplay/android-developer/answer/13849271) |

## Photos and media

| Limit | What it means for the plan | Source |
|---|---|---|
| Access to all photos and videos is only for apps whose core function needs it, such as a gallery. Others must use the system photo picker | A photo or video editor should start with the picker | [Google Play](https://support.google.com/googleplay/android-developer/answer/14115180) |
| News and magazine apps must complete a declaration | Prepare publisher and contact details | [Google Play](https://support.google.com/googleplay/android-developer/answer/10523915) |

## People and content

| Limit | What it means for the plan | Source |
|---|---|---|
| Apps with user content need terms of use, moderation, and reporting and blocking in the app | These are must-haves for social, dating, marketplace and live apps | [Google Play](https://support.google.com/googleplay/android-developer/answer/9876937) |
| Dating apps must use Play Console tools to block minors. So must random chat apps | Adults only from the first release | [Google Play](https://support.google.com/googleplay/android-developer/answer/16302250) |
| Social, dating, and anonymous or random chat apps need published child safety standards, in-app feedback and a child safety contact | Write these before submitting | [Google Play](https://support.google.com/googleplay/android-developer/answer/14747720) |
| Apps that generate content with AI need a way to report offensive results inside the app | Add a report button to every AI result | [Google Play](https://support.google.com/googleplay/android-developer/answer/13985936) |

## Kids

| Limit | What it means for the plan | Source |
|---|---|---|
| Every app must declare its target age groups. Apps for children can't show personalized ads or send device identifiers such as the advertising ID. Mixed-age apps need a neutral age screen | Decide on the audience before choosing ads, analytics or sign-in | [Google Play](https://support.google.com/googleplay/android-developer/answer/9893335) |

## Location

| Limit | What it means for the plan | Source |
|---|---|---|
| Background location needs approval and must be central to the app, with a clear benefit to users | Use location only while the app is open unless the core loop fails without it | [Google Play](https://support.google.com/googleplay/android-developer/answer/9799150) |
