# Alarm, timer and reminder apps

Contents: shared baseline, alarm clock, timer, reminders and medication

## Shared baseline

Reliability is the product. One missed alarm outweighs every other feature, so test these cases before adding anything:

- Phone restarted, app closed by the user, battery saver on, app updated overnight.
- Silent mode, Focus or Do Not Disturb, headphones connected, low media volume.
- Daylight saving changes and time zone travel. Decide whether an alarm follows local time or a fixed moment, and show which.
- A permission denied or removed later. Show a visible warning in the app, because a silent failure looks like a working alarm.

Read the alarm rows in `limits-ios.md` or `limits-android.md` before promising any behavior.

## Alarm clock

**Core loop:** set it in seconds, trust it, wake up.

- **Must have:** one-time and repeating alarms, "rings in 7 h 20 min" confirmation, snooze with a chosen length, gradual volume, preview sound, skip the next one without turning off the series, a health check that shows whether alarms can ring.
- **Often missed:** a very loud and a very quiet option, vibration only, large controls for sleepy hands, a backup alarm.
- **Add next:** bedtime reminder, alarm labels and groups, public holiday skipping, widgets.
- **Possible differentiators:** dismissal tasks for heavy sleepers, rotating-shift schedules, alarms shared with a partner, flashing or strong vibration for people with hearing loss.
- **Skip at first:** sleep-stage detection, a music streaming connection. Both are large, and a failed stream means a silent alarm.

## Timer

**Core loop:** start a countdown with one tap and notice when it ends.

- **Must have:** several timers at once, saved presets, lock screen visibility, continues when the app is closed.
- **Possible differentiators:** interval sequences, voice start, large view across a room (cooking, gym, classroom).
- **Reality check:** Apple names simple timers among the apps it won't accept unless they are meaningfully different or better. A plain countdown is not enough.

## Reminders and medication

**Core loop:** be reminded at the right moment, then confirm it was done.

- **Must have:** flexible repeats, "done", "snooze" and "skip" from the notification, history, repeat until confirmed.
- **For medication, also:** dose and stock count, a log that can be shared with a doctor or carer, private notification text on the lock screen.
- **Leave out unless qualified:** dose advice and interaction warnings. These can make the app a regulated medical product in some countries.
