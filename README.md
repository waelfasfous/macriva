# Macriva

A calorie and macro tracker for people who train. You take a photo of your meal, the app suggests the foods and the grams, and you fix anything that is wrong before it is saved.

[Google Play](https://play.google.com/store/apps/details?id=com.macriva.app) · [Web app](https://macriva.app/app/) · [Website](https://macriva.app)

![Home, scan and progress screens](images/screens.png)

## What it does

- Logs meals from a photo, a barcode or a search.
- Shows calories, protein, carbs and fat against a daily target worked out from your weight, goal and training days.
- Has a coach you can ask questions. It answers from your own profile and meal log.
- Works in English, Arabic, Spanish, French, German, Italian, Portuguese and Turkish, with a right-to-left layout for Arabic.
- Meal photos are analysed and not kept.

## How it is built

| Part | Stack |
| --- | --- |
| App | React Native with Expo, TypeScript. One codebase for Android and web |
| Server | Cloudflare Workers, D1 (SQLite), Workers AI for reading photos |
| Payments | Google Play subscriptions, checked on the server |

## Decisions worth explaining

**The photo result is a draft, never a saved meal.** A photo cannot show how much oil is in a dish. The app shows its guess with a confidence level and asks you to confirm it.

**The server decides who has a paid plan.** The app only displays it, so a changed copy of the app does not unlock anything.

## Status

Released on Google Play. The app is a commercial product, so the source is private. This page describes how it works.
