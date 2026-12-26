# must-have-features

An agent skill for developers planning an iOS or Android app. Tell it what kind of app you're building, who it's for and which platform. It recommends what to build first, what can wait, what could set you apart, and what to leave out.

```
I want to build an Android expense tracker for freelancers. What features does it need?
```

You get:

- **Must-have features**, each with the reason this audience needs it and a way to tell when it's done
- **Next steps, differentiators and features to skip**, with reasons
- **Limits for your platform** that could break the plan, such as alarm permissions, step data, payments and photo access, linked to Apple and Google pages
- **A first release** in build order, plus the riskiest assumption to test before you write code

See a [full sample: an alarm clock for nurses on rotating shifts](examples/alarm-clock-for-shift-nurses.md).

## Install

```bash
npx skills add cmtania/must-have-features
```

Or copy it by hand for Claude Code:

```bash
git clone https://github.com/cmtania/must-have-features
mkdir -p ~/.claude/skills
cp -r must-have-features/skills/must-have-features ~/.claude/skills/
```

## Use

Ask in your own words, or type `/must-have-features` in Claude Code.

- "What should the MVP of a step counter for beginners include?"
- "Look at this project and tell me what my budget app is missing for couples."
- "Which features should I cut from my to-do app?"
- "I'm planning a dating app for hikers. Should I start with iOS or Android?"

It works best with web search available, so it can compare current apps. Without it, the skill uses its built-in baselines and says so.

## What it covers

It works for iOS, Android and cross-platform apps, and covers the app categories of both stores.

| App types | Contents |
|---|---|
| [finance.md](skills/must-have-features/references/finance.md) | Expense trackers, budgets, bills and subscriptions, debts and installments, bill splitting |
| [time-and-alarms.md](skills/must-have-features/references/time-and-alarms.md) | Alarm clocks, timers, reminders, medication |
| [health-fitness.md](skills/must-have-features/references/health-fitness.md) | Steps, workouts, water, sleep, medical |
| [productivity.md](skills/must-have-features/references/productivity.md) | To-do lists, habits, notes, calendars, utilities |
| [travel-navigation-weather.md](skills/must-have-features/references/travel-navigation-weather.md) | Trip planning, booking, navigation, weather |
| [streaming-music.md](skills/must-have-features/references/streaming-music.md) | Video and live streaming, music, podcasts, music creation, entertainment |
| [reading-news.md](skills/must-have-features/references/reading-news.md) | Books, news, magazines and newspapers, reference |
| [business-work.md](skills/must-have-features/references/business-work.md) | Teams, field work, small business, documents, job search, developer tools |
| [learning-kids.md](skills/must-have-features/references/learning-kids.md) | Courses, language practice, school tools, kids |
| [creative.md](skills/must-have-features/references/creative.md) | Photo editors, video editors, camera, graphics and design |
| [social-dating.md](skills/must-have-features/references/social-dating.md) | Communities, messaging, dating |
| [shopping-food.md](skills/must-have-features/references/shopping-food.md) | Stores, marketplaces, price tools, recipes, restaurants and delivery |
| [lifestyle-sports.md](skills/must-have-features/references/lifestyle-sports.md) | Home, parenting, pets, hobbies, fashion, sports |
| [other-categories.md](skills/must-have-features/references/other-categories.md) | A method for games and any other type of app |

| Used for every app | Contents |
|---|---|
| [target-markets.md](skills/must-have-features/references/target-markets.md) | How priorities change for different audiences and countries |
| [limits-ios.md](skills/must-have-features/references/limits-ios.md) | Apple rules and iOS limits, with sources and the date checked |
| [limits-android.md](skills/must-have-features/references/limits-android.md) | Google Play rules and Android limits, with sources and the date checked |
| [ios-vs-android.md](skills/must-have-features/references/ios-vs-android.md) | How the same feature differs on each platform, and how to plan for both |

## Limits

- The category and audience baselines are product judgment, not market research. Check them with real users.
- Games, vehicle and personalization apps have no detailed guide yet, only the general method.
- Store and platform rules change. Open the linked page before relying on one.
- It doesn't give legal, medical or financial advice.

## Contributing

Useful additions are new categories, audiences you know well, and corrections to platform rules. For a platform rule, link the official page and update the date checked.

## License

[MIT](LICENSE)
