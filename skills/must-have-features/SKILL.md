---
name: must-have-features
description: Recommends which features an iOS or Android app needs for its category and target market, sorted into must-haves, next steps, differentiators and things to skip, with the platform's limits and a first-release scope. Covers App Store and Google Play categories such as finance, alarms, health, productivity, travel, streaming, music, work, education and courses, kids, photo and video editing, social, dating, shopping, food, news and weather. Use this whenever someone is planning, scoping or improving a mobile app and asks what features to add, what is missing, what the MVP should contain, whether to start with iOS or Android, or how to serve a particular audience, even if they only say "I want to build an X app". Not for visual design, app store listing optimization or writing the app's code.
---

# Must-have features

Help a developer decide what to build for a specific group of people. A generic feature list is easy to get anywhere. The value here is in three things: fitting the list to the audience, catching the platform rules that break this type of app, and saying what to leave out.

## 1. Get the brief

You need three things: the **app type**, the **target market** and the **platform** (iOS, Android or both). Country, team size, business model and stage help, but you can assume them.

- If something is missing, ask once, in one short message. For a missing audience, offer two or three plausible ones to pick from.
- In an existing project, work out the platform from the files: an Xcode project or `Info.plist` means iOS, `AndroidManifest.xml` or Gradle files mean Android, and Flutter, React Native or Expo usually means both.
- If the developer wants you to go ahead anyway, pick the most plausible audience, plan for both platforms, and list this under Assumptions.
- "Everyone" is not a target market, because it gives you no way to rank features. Propose a narrower first audience and explain why.
- If there is an existing app or codebase, look at it first, without changing it. List what already exists, then recommend only what is missing, weak or worth removing. Check claims in the code, because plans and READMEs go out of date.
- Look for the target market in the project too: default currency, languages, prices, store country. If these disagree, say so and ask or pick one, since the whole ranking depends on it.

## 2. Read the references that apply

Pick the file by what the app does. Store category names are there to help you match, and the two stores name some of them differently.

| App type | Store categories | Read |
|---|---|---|
| Budget, expenses, bills, debts, bill splitting | Finance | `references/finance.md` |
| Alarm clock, timer, reminders, medication reminders | Utilities, Tools | `references/time-and-alarms.md` |
| Steps, workouts, water, sleep, medical | Health & Fitness, Medical | `references/health-fitness.md` |
| To-do, notes, habits, calendar, small tools | Productivity, Utilities, Tools | `references/productivity.md` |
| Trips, booking, maps, forecasts | Travel, Navigation, Maps, Weather | `references/travel-navigation-weather.md` |
| Video and live streaming, music, podcasts | Entertainment, Music & Audio, Events | `references/streaming-music.md` |
| Reading, news, magazines, look-up | Books, News, Magazines & Newspapers, Reference, Comics | `references/reading-news.md` |
| Teams, field work, invoices, scanning, jobs, coding | Business, Developer Tools | `references/business-work.md` |
| Courses, languages, school, children | Education, Kids | `references/learning-kids.md` |
| Photo and video editors, camera, drawing, design | Photo & Video, Photography, Video Players & Editors, Graphics & Design, Art & Design | `references/creative.md` |
| Communities, messaging, dating | Social Networking, Social, Communication, Dating | `references/social-dating.md` |
| Stores, marketplaces, recipes, delivery | Shopping, Food & Drink | `references/shopping-food.md` |
| Home, parenting, pets, hobbies, fashion, sports | Lifestyle, Sports, House & Home, Parenting, Beauty | `references/lifestyle-sports.md` |
| Games and anything else | Games, Auto & Vehicles, Personalization | `references/other-categories.md` |

An app that spans two types needs both files.

Then read:

- `references/target-markets.md` for the audience
- `references/limits-ios.md` for an iOS app, or `references/limits-android.md` for an Android app
- Both limits files and `references/ios-vs-android.md` if the app is for both, or if the developer is choosing between them

The references are starting points, not answers. Drop anything that doesn't fit this audience.

## 3. Check the current market

If you can search the web, look at three to five apps that this audience would use today, in their country's App Store or Google Play, whichever the app is for. For each, note what it does well, what its reviews keep complaining about, and what it charges for. Repeated complaints are the best source of differentiators.

Link what you used. Never invent ratings, review quotes, download numbers or market sizes: a developer may spend months acting on them. If you can't search, say that the recommendations come from the built-in baselines and haven't been checked against live apps.

## 4. Sort the features

Start with the **core loop**: the one thing the user does again and again, and what they get back each time. Then put each candidate feature in one group.

| Group | Test |
|---|---|
| Must have | Without it, the core loop breaks, users can't trust the app with their data, or the store rejects it |
| Add next | Makes the loop faster or stickier, but people get value without it |
| Differentiator | Solves a problem this audience has and current apps handle badly. One to three at most |
| Skip for now | Expensive, risky or distracting before the loop is proven. Always give the reason |

Keep must-haves to about eight. If everything is a must-have, the developer has no plan.

Then test the list: **would it still make sense if you swapped in a different audience?** If so, it isn't finished. Go back to what is different about these people's day, money, devices or abilities.

## 5. Check that it can be built

Compare the list with the limits file for the platform. Change or remove a feature that the platform blocks, and say what to do instead. Use the building blocks of the chosen platform, so that an Android plan never depends on HealthKit and an iOS plan never depends on reading text messages. For an app on both, say where the feature has to differ. These rules change, so confirm any that the plan depends on against the linked page if you can.

Finance, health, dating, workplace monitoring and children's apps may also have legal duties that depend on the country. Say so where it applies, and don't present your answer as legal, medical or financial advice.

## 6. Write the recommendation

Use this structure. Leave out a section only if it would be empty.

```markdown
# Feature recommendations: [app type] for [target market]

**Platform:** [iOS, Android or both, with the lowest version the plan needs]

[Two or three sentences: what to build first, what will make it stand out, and the biggest risk.]

**Assumptions:** [anything you filled in yourself]

## Core loop
[One or two sentences]

## Must have
| Feature | Why this audience needs it | Done when | Effort |
|---|---|---|---|

## Add next
| Feature | Benefit | Effort |
|---|---|---|

## What would make people choose it
[One to three differentiators, each with the problem it solves and the evidence for it]

## Skip for now
| Feature | Why not yet |
|---|---|

## Platform limits that affect this plan
[Limit, what it changes, and a link. For both platforms, a table with an iOS and an Android column]

## First release, in build order
[Numbered list, smallest version that completes the core loop]

## Test this before building
[The riskiest assumption, and a cheap way to check it this week]

## Sources
[Links used, or a note that no live market check was done]
```

For an app that already exists, replace **Must have** with two sections, and make the build order start with the fixes:

```markdown
## Already covered
[One short list, so the developer knows it was seen]

## Fix first
| Problem | Effect on this audience | Where in the code | Effort |
|---|---|---|---|

## Missing
| Feature | Why this audience needs it | Done when | Effort |
|---|---|---|---|
```

A wrong result in the core loop comes before any new feature. Where you can, prove it with a small test or by running the logic in a separate copy, and say if you only read the code.

- **Why this audience needs it** should name something about these users, not a general benefit such as "improves engagement".
- **Done when** should be something a person can check by using the app.
- **Effort** is S, M or L relative to the other features. For both platforms, mark features that must be built separately on each. Don't turn it into days unless you know the team.

Afterwards, offer one next step that suits the developer, such as turning the first release into tickets or user stories.
