# Health, fitness and medical apps

Contents: shared baseline, step counter, workouts, water, sleep, medical

## Shared baseline

- Read from the phone's health store (HealthKit or Health Connect) where it fits, so users with a watch don't get two different numbers.
- Pick one source per time period to avoid counting phone and watch steps twice.
- Ask for each permission when its feature is first used, and keep the app useful if the user says no.
- Allow rest days, illness and injury. A streak that breaks when someone is ill pushes them to quit.
- Keep claims modest. Calories and distance are estimates, so label them that way.
- Health data must not feed advertising. See the limits file for the platform.

## Step counter

**Core loop:** glance at today's steps, feel progress, walk a little more.

- **Must have:** today's steps against a goal, background counting with low battery use, daily and weekly history, adjustable goal, widget, distance in km or miles.
- **Often missed:** an explanation when the count differs from another app, a goal based on the user's own average instead of 10,000, wheelchair users.
- **Add next:** watch support, a gentle reminder to move, weekly summary, personal records.
- **Possible differentiators:** group challenges with fair goals, indoor walking plans, recovery-friendly targets.
- **Skip at first:** GPS routes (battery, location permission and privacy cost), social feed, rewards with cash value.

## Workouts

**Core loop:** start a session, log it with little effort, see improvement.

- **Must have:** fast set and rep logging, last session's numbers beside the current ones, rest timer, custom exercises, offline use, kg or lb.
- **Often missed:** swapping an exercise when equipment is taken, editing after finishing, restoring an interrupted session.
- **Skip at first:** video library, AI coaching, nutrition.

## Water

**Core loop:** log a drink in one tap, see what is left.

- **Must have:** one-tap amounts, custom cup sizes, reminders only in waking hours, undo, widget.
- **Reality check:** this is a small feature set that many free apps cover. It needs a clear audience or a wider purpose.

## Sleep

**Core loop:** record the night, see a pattern, change one habit.

- **Must have:** manual or automatic sleep times, trends over weeks, notes on habits, bedtime reminder.
- **Skip at first:** diagnosis, snoring or apnea claims. These can make the app a regulated medical product.

## Medical

For patients, carers or health professionals: records, symptom diaries, condition management, anatomy and study tools. For medication reminders, see `time-and-alarms.md` too.

**Core loop (patient):** record what happened, see a pattern, bring it to the appointment.

- **Must have:** quick entry on a bad day, custom symptoms, a one-page summary for the doctor, export, carer access with consent, app lock, private notifications.
- **For professionals and students:** named sources with review dates, offline use, fast search, a visible edition or version.
- **Often missed:** users who are in pain, tired or have shaky hands, more than one condition, what to do in an emergency.
- **Possible differentiators:** depth in one condition, designed with the people who have it.
- **Leave out unless qualified:** diagnosis, treatment or dose advice, and measurements the phone's sensors can't make. Apple rejects apps that claim to measure blood pressure, glucose or blood oxygen with the phone's sensors alone.
- **Before building:** find out whether the app counts as a medical device in each country, and which health privacy laws apply. Have a health professional review the content.
