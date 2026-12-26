# iOS limits that change feature plans

Checked against the linked pages on 2026-12-26 unless a row says otherwise. Rules change, so open the link before relying on one. Read the sections that fit the app.

Contents: every app, payments, alarms and notifications, health, money, photos and media, people and content, kids, location and weather

Most rules below come from the [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), shown as "Guideline" with a number.

## Every app

| Limit | What it means for the plan | Source |
|---|---|---|
| The app must offer more than a repackaged website | Add something that needs the phone, such as offline use, widgets or the camera | Guideline 4.2 |
| Apps too similar to what is widely available are rejected. Dating, flashlight, sound effect, wallpaper, simple timer and fortune-telling apps are accepted only if meaningfully different or better | In these types, the differentiator is a condition for approval | Guideline 4.3 |
| Without significant account-based features, the app must work without a login | No sign-up wall in front of a to-do list or step counter | Guideline 5.1.1(v) |
| If users can create an account, they must be able to start deleting it in the app | Sign-up always brings a deletion feature | [Apple](https://developer.apple.com/support/offering-account-deletion-in-your-app/) |
| Apps with social login must usually also offer a login that limits data collection and can hide the email address | Plan for Sign in with Apple or an equivalent beside Google login. There are exceptions | Guideline 4.8 |
| Sharing personal data with third parties, including third-party AI, needs clear disclosure and permission | AI features need a consent step | Guideline 5.1.2 |
| The system decides when background tasks run and doesn't guarantee a time | Don't promise "syncs every hour". Refresh when the app opens | [Apple](https://developer.apple.com/documentation/backgroundtasks/bgtaskrequest/earliestbegindate) |

## Payments

| Limit | What it means for the plan | Source |
|---|---|---|
| Digital features and content sold in the app must use in-app purchase | Include store fees in the price | Guideline 3.1.1 |
| Rules on linking to other ways to pay differ by country. The US store allows links and buttons | Check each launch country | Guideline 3.1.1(a) |
| Physical goods and services used outside the app must not use in-app purchase | Shopping, food, travel and tickets need Apple Pay or card payment | Guideline 3.1.3(e) |
| Live one-to-one services, such as tutoring, may use other payment methods. One-to-few and one-to-many must use in-app purchase | A private lesson and a group class follow different rules | Guideline 3.1.3(d) |
| "Reader" apps (magazines, newspapers, books, audio, music, video) may open content bought elsewhere | Useful for streaming and reading apps with a website | Guideline 3.1.3(a) |
| Subscriptions must give ongoing value and last at least seven days | A one-time purchase often suits a simple tool better | Guideline 3.1.2 |

## Alarms and notifications

| Limit | What it means for the plan | Source |
|---|---|---|
| AlarmKit (iOS 26 and higher) can override Focus and silent mode. The user must authorize it | Real alarms are possible on iOS 26 and higher. On older versions, warn that a notification may not wake people | [Apple](https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit) |
| At most 64 pending local notifications per app | Schedule the nearest ones and refill. Affects medication, habit and reminder apps | [Apple forums](https://developer.apple.com/forums/thread/811171) (seen in search results, page text not read) |
| Push notifications must not be required for the app to work | Show the same information inside the app | Guideline 4.5.4 |

## Health and medical

| Limit | What it means for the plan | Source |
|---|---|---|
| The app can't tell if the user refused permission to read HealthKit data. It looks like there is no data | Write the empty state for both cases, with a link to settings | [Apple](https://developer.apple.com/documentation/healthkit/authorizing-access-to-health-data) |
| The phone's own pedometer keeps only the past seven days | Save daily totals, or read history from HealthKit | [Apple](https://developer.apple.com/documentation/coremotion/cmpedometer) |
| HealthKit data can't be used for advertising, and personal health information can't be stored in iCloud | No ads based on health data. Plan sync another way | Guidelines 5.1.2 and 5.1.3 |
| Apps can't claim to measure blood pressure, temperature, glucose or blood oxygen with only the device's sensors | Use a connected device or manual entry | Guideline 1.4.1 |

## Money

| Limit | What it means for the plan | Source |
|---|---|---|
| No public way to read a user's text messages | No SMS import on iPhone. Use manual entry, file import or a bank connection | General platform knowledge, not checked against a page |
| FinanceKit works only in the US (Apple Card, Apple Cash, Savings; iOS 17.4 and higher) and the UK (listed banks; iOS 18.4 and higher). Apple must grant an entitlement | A useful extra in two countries, not a base for a global app | [Apple](https://developer.apple.com/financekit/) |

## Photos and media

| Limit | What it means for the plan | Source |
|---|---|---|
| The system photo picker works without asking for access to the whole library | Use it unless the app manages the library itself | [Apple](https://developer.apple.com/documentation/photokit/delivering-an-enhanced-privacy-experience-in-your-photos-app) |
| No saving or converting media from services such as YouTube or Apple Music without their permission | Drop "download from a link" features | Guideline 5.2.3 |
| Content from another service needs that service's permission | Settle rights for streaming, news and recipes before building | Guideline 5.2.2 |

## People and content

| Limit | What it means for the plan | Source |
|---|---|---|
| Apps with user content, including AI creation apps, need filtering, reporting, blocking and published contact details | These are must-haves for social, dating, marketplace and live apps | Guideline 1.2 |
| Random or anonymous chat and rating people's looks are not accepted | Choose another concept | Guideline 1.2 |
| Apps can't download code that changes their features. There is a limited exception for teaching programming | Affects code editors, plug-ins and course apps with code exercises | Guideline 2.5.2 |

## Kids

| Limit | What it means for the plan | Source |
|---|---|---|
| Kids Category: links and purchases only behind a parental gate, no personal or device information sent to third parties, and third-party ads and analytics should be left out, with narrow exceptions | Choose tools before building, because many common SDKs don't fit | Guideline 1.3 |
| The category is for ages 11 and under, in bands: 5 and under, 6–8, 9–11 | Pick one band and design for it | [Apple](https://developer.apple.com/app-store/categories/) |

## Location and weather

| Limit | What it means for the plan | Source |
|---|---|---|
| Location may be used only when it matters to the app's features, with consent | Offer typing a place as well | Guideline 5.1.5 |
| CarPlay apps need an entitlement from Apple | Don't put CarPlay in the first release plan | [Apple](https://developer.apple.com/carplay/) |
| WeatherKit includes 500,000 calls a month with a developer membership. More costs extra, and data sources must be credited | Cache forecasts and estimate calls per user | [Apple](https://developer.apple.com/weatherkit/) |
