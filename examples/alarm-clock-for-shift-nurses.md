> Sample output. Prompt: "I want to build an alarm clock app for nurses on rotating shifts. What features does it need?"
> Listings were read on 2026-12-26. Written by Claude following this skill.

# Feature recommendations: alarm clock for nurses on rotating shifts

**Platform:** iOS 26 or higher (assumed)

Build a very reliable alarm driven by a shift calendar, starting with one platform. Automatic alarms from a shift pattern won't make you stand out, because all four apps checked already have them. Your best opening is last-minute roster changes and clear proof that tomorrow's alarm is right. The biggest risk is entering a crowded niche without a sharper reason to switch.

**Assumptions:** solo developer, iPhone first (iOS 26 and higher), hospital nurses who mix day and night shifts, free app with a paid upgrade.

## Core loop

Enter the roster once, get the right alarm for each shift, and check before sleeping that the next one is set.

## Must have

| Feature | Why this audience needs it | Done when | Effort |
|---|---|---|---|
| Alarms that ring through silent mode and Focus | Nurses sleep in daytime with the phone silenced | It rings on a locked, silenced phone, and after a restart | M |
| Shift types, each with its own alarms | A night shift and an early shift need different wake times | Changing "Night" updates every future night shift | M |
| Repeating pattern plus manual edits | Rosters rotate, but rarely run without exceptions | A 2-2-3 pattern can be filled in, then one day changed without shifting the rest | M |
| Next-alarm check | A wrong alarm means arriving late to a handover | The home screen shows shift, alarm time and hours until it rings | S |
| Change or skip one day | Swaps and sick days are common | One tap changes tomorrow only, with undo | S |
| Alarms on the previous calendar day | An alarm for a shift just after midnight falls on the day before | It rings on the correct date, including at month end and clock changes | S |
| Permission warning | An alarm that was silently blocked looks the same as a working one | Turning permission off shows a clear warning and a fix button | S |

## Add next

| Feature | Benefit | Effort |
|---|---|---|
| Home and lock screen widget | Check the next alarm without opening the app | M |
| Bedtime reminder based on the next shift | Protects sleep before an early start | S |
| Calendar export | Partner and family can see the roster | S |
| Backup and restore | A new phone doesn't mean entering the roster again | M |

## What would make people choose it

1. **Extra-shift mode.** Accept a last-minute shift, and the app moves that day's alarm, shows how many hours are left to sleep and warns if the gap between shifts is short. This is a hypothesis: the listings mention swaps and exceptions, but none describes this whole flow.
2. **Night-before confirmation.** One evening message: "Tomorrow: Early, alarm 05:15. Correct?" It targets the worry ShiftWake uses in its own marketing: "Is my alarm set correctly for tomorrow?"

## Skip for now

| Feature | Why not yet |
|---|---|
| Pay calculator and bill tracker | Shift Worker Calendar & Alarm already has both, and they don't help anyone wake up |
| Swaps between colleagues | Needs accounts, a server and several nurses on the same ward using the app |
| Sleep-stage tracking | Large effort, and a wrong reading damages trust in the alarm |
| Reading a photo of the roster | Attractive, but one misread shift is a missed shift. Add it once manual correction is fast |
| Android version | Alarm permissions and phone-maker battery settings need their own round of testing |

## Platform limits that affect this plan

- **AlarmKit needs iOS 26 or higher** and the user's permission. Without permission, the alarm isn't scheduled. [Apple](https://developer.apple.com/documentation/alarmkit/scheduling-an-alarm-with-alarmkit)
- **Later on Android,** an alarm app can use `USE_EXACT_ALARM`, which Google Play limits to apps that need precise timing at their core. [Google Play](https://support.google.com/googleplay/android-developer/answer/13161072)
- **No account in the first release.** If you add sign-up later, account deletion has to come with it. [Apple](https://developer.apple.com/support/offering-account-deletion-in-your-app/)

## First release, in build order

1. One reliable alarm, tested through silent mode, Focus, restart and clock change
2. Permission warning
3. Shift types with their own alarms
4. Month calendar with single-day edits
5. Repeating patterns
6. Next-alarm check on the home screen
7. Extra-shift mode

## Test this before building

**Riskiest assumption:** nurses find roster changes painful enough to switch apps. Ask five to eight nurses to show you how they set the alarm the last time a shift changed. If most say "I just use the Clock app and it's fine", rethink the audience before writing code.

## Sources

- [ShiftWake](https://play.google.com/store/apps/details?id=com.shiftwake.app) (Android): rotations, exceptions, swaps, holiday prompts, widget
- [Supershift](https://apps.apple.com/us/app/id1104165041) (iOS): alarms per shift type, rotations up to two years ahead, no account needed. Rated 4.9 from 6.2K ratings
- [Alarm Pro](https://apps.apple.com/us/app/id6751812975) (iOS): repeating patterns, holiday skipping, Apple Watch. Rated 4.6 from 22 ratings
- [Shift Worker Calendar & Alarm](https://apps.apple.com/us/app/id6759396502) (iOS): AlarmKit alarms, pay calculator, bill tracker

Only the listings and the few reviews shown on them were read. They showed no clear pattern of complaints, so check more reviews and nurse forums before relying on the differentiators.
