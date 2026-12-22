# Fitness app for Die Tryin Co.

An Android app for Die Tryin Co., a supplement and apparel brand. It puts training, food tracking and supplement tracking in one place, and ties them to the brand's online store.

**This page is a write-up. It holds no source code.** The code is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | An Android app with five tabs: Home, Workouts, Nutrition, Shop and Profile |
| Who it is for | The brand's customers |
| Status | In a closed test |
| My part | Design and build of the app and its server code |
| Built with | Kotlin, Jetpack Compose, Material 3, Koin, Firebase (Auth, Firestore, Cloud Functions, Cloud Messaging, Crashlytics), TypeScript on the server |
| Size | 288 commits from April to November 2026. 523 Kotlin source files. 856 unit tests in 134 files. More than 180 server tests in 14 files |

## What it does

- **Home.** The day at a glance.
- **Workouts.** A workout library, a calendar, and a screen for the workout in progress, with a rest timer. The app suggests weights from your one-rep max and rounds them to plates you can load.
- **Nutrition.** A food log with a food database search and your own custom foods. A calorie budget and macro targets. Water intake, and a weight log.
- **Supplements.** A daily tracker built on the brand's product catalog.
- **Shop.** Opens the brand's store from inside the app.
- **Profile.** One place for body stats and goals. The rest of the app reads from it.
- Sign-in, a guided setup, notifications, and account deletion that also removes the person's data.

## Hard parts, and how I handled them

### 1. Calorie and macro targets people can trust

**The problem.** A fixed formula gives one number and stops there. Real bodies do not follow it for long.

**What I built.**

- Targets start from published sports nutrition equations: Mifflin-St Jeor for resting energy, and Katch-McArdle when the person enters a body fat percentage.
- Protein is set first, by body weight. Fat has a floor. Carbs fill what is left.
- The goal changes the target as a percent of daily energy use, not as a fixed number of calories. That keeps it sensible for small and large bodies.
- A weekly check reads the real weight trend and how closely the plan was followed. Then it suggests a change. The person confirms it. Nothing changes on its own.
- Where the equations are weak, the app says so in plain words on the screen.
- One shared piece of code answers the question "what body composition do we assume when none is given?". Before that, three calculators each had their own answer, and the same person could get different targets.

### 2. Premium that only the server can grant

**The problem.** Premium features are unlocked by purchases in the brand's store. If the app on the phone could write "this person is Premium", anyone could cheat. And store events can arrive late, or not at all.

**What I built.**

- The store sends each order event to the server. The server checks the store's signature before it trusts the event.
- Orders go into a ledger on the server. Spend is worked out from the ledger, with its own money math and its own tests.
- The database rules refuse any write from a phone to Premium status, the ledger or its audit trail. Rule tests prove it.
- An event that fails is kept in a dead-letter list and can be replayed. A daily job recomputes spend as a safety net.
- An order placed before the person had an account is kept, and credited once they claim it. The claim uses the identity of the signed-in account, never an email typed into a form.
- Staff test accounts get Premium through a separate grant that the server sets and that runs out on a date.

### 3. One code base, more than one brand

- The core of the app is brand-neutral. A brand plugs in as a build flavor with its own name, colors and settings.
- One brand is wired today. A second one would not need a second code base.

### 4. Small steps, checked on a real phone

- One focused commit per stage. Unit tests and lint run before every commit.
- Behavior that matters is checked on a real phone. Screenshots of those checks are kept with the project.
- A lessons file ties each working rule to the mistake that produced it.

## Left out on purpose

- Store prices, spend rules and customer numbers.
- All source code and settings.
