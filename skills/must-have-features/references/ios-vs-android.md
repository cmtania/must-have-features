# The same feature on iOS and Android

Use this to turn a feature into something that can be built on the chosen platform, or to plan an app for both. Details and sources are in `limits-ios.md` and `limits-android.md`. Building blocks without a row there are general platform knowledge.

| Feature | iOS | Android | Effect on the plan |
|---|---|---|---|
| Real alarms | AlarmKit, iOS 26 and higher | Exact alarms and full-screen alerts for alarm apps | Possible on both. Test each one separately |
| Reminders | Local notifications, 64 pending at most | Notifications, with exact timing limited | Build a queue on iOS and accept approximate times on Android |
| Steps | HealthKit, or the pedometer's last seven days | Health Connect or the Recording API | Different history on the first day. Explain it to the user |
| Bank messages | Not possible | Possible with approval | Never the only way to add data in an app for both |
| Bank data | FinanceKit in the US and UK, or a bank data provider | A bank data provider | A provider covers both, at a cost |
| Photos | System photo picker | System photo picker | Same plan on both |
| Home screen widget | WidgetKit | App widgets with Glance or views | Built twice, also in Flutter or React Native apps |
| Live progress, such as a timer or delivery | Live Activities | Live Updates, Android 16 and higher | Fall back to a normal notification |
| Background sync | Timing is up to the system | WorkManager, delayed when the phone is idle | Refresh on opening, and show the last update time |
| Digital purchases | In-app purchase | Google Play billing | Two setups. Consider one service that handles both |
| Car screen | CarPlay, entitlement needed | Android Auto, with its own quality rules | Later release |
| Watch | watchOS app | Wear OS app | Two separate projects. Later release |
| Back action | Swipe from the edge, back button in the app | System back gesture or button | Every Android screen needs sensible back behavior |

## If the developer wants both

- Keep the core loop the same on both. Let alarms, widgets, health and payments differ.
- Mark features that need separate work for each platform. Plan to build and test them twice, also in a cross-platform framework.
- A solo developer is usually better off launching on one platform first. Choose by where the audience is in the target country, which phones the test users own, and which platform allows the most important feature.
- Flutter, React Native or Kotlin Multiplatform suit apps made mostly of forms, lists and content. Apps built on alarms, camera, audio or widgets need more native code.

## Testing differences

- **iOS:** fewer devices. Test a small screen, large text sizes and the oldest supported version.
- **Android:** many makers and screen sizes. Test at least one low-cost phone, one Samsung and one Pixel, plus battery saver.
