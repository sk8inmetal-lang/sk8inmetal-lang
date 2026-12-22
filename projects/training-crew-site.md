# Training site for a triathlon crew

A private, members-only site for a small group of friends training for a half-distance triathlon. It is their shared dashboard, weekly plan, chat and training log.

**This page is a write-up. It holds no source code.** The site is private and is not linked here.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A single-page web app: static files, a hosted database, and a few serverless functions |
| Who it is for | One small crew. Entry is by Google sign-in plus an invite code |
| Status | Live, members only |
| My part | Design and build |
| Built with | Plain HTML, CSS and JavaScript with no framework. Firebase Auth and Firestore. Netlify functions and one edge function. Web push. Python for one data tool |
| Size | 41 script files for the site. 8 serverless functions and 1 edge function. About 1,300 tests in 80 test files |

The site has a fantasy theme. So the dashboard is "The Hall", the chat is the "Mead Hall", a group session is a "Muster", and the admin is the "Marshal".

## What it does

- **The Hall.** The shared dashboard: a race countdown, the current training phase, team totals, a card for each rider, a volume chart, a leaderboard, the latest workouts and live conditions at the race site.
- **Orders.** Each rider's sessions for the week. They are built from that rider's weekly hours, experience, rest day and long days, and from the training phase. Sessions tick off as workouts are logged.
- **Race tools.** Training zones, goal paces turned into predicted splits and a finish time, race-day cards and a checklist.
- **Fuel.** Each rider's own calorie and macro calculator.
- **Journal.** Each rider's own notes. Only that rider can read them. Not even the admin can.
- **Mead Hall.** Live group chat with reactions, replies and photos. Every Monday a short tale of last week appears in it.
- **Photos.** The whole crew's photos, with a storage meter.
- **Muster.** Group sessions with a yes or no from each rider.
- **Quests.** Each rider trains toward one main race. Other races can be added as side races. Race day then drops into the plan, and the day before goes short and easy.
- **A weekly team challenge**, new every Monday.
- **A shared ride across a map.** Every mile the team logs moves the riders along a map toward race day. Stops unlock when the team reaches them. Obstacles wait between stops, and the crew beats them with strength sessions.
- **Connections.** Strava, or plain workout files (`.fit`, `.gpx`, `.tcx`). A Garmin connection is built and is waiting out the provider's notice period.
- **Phone notifications** for chat messages, new group sessions and comments on your own workouts. Each rider picks which ones.
- **Marshal tools.** The invite code, a log of failed code attempts, and remove, ban and unban.
- A guided tour and a "What's new" note.

## Hard parts, and how I handled them

### 1. No server of my own stands guard

**The problem.** The site is static files. The browser talks to the database directly. So nothing I host sits between a visitor and the data.

**What I built.**

- The database security rules are the security boundary. They decide who is a member and what each member can read and write.
- Guessing the invite code is limited inside the rules: 3 wrong tries, then a 15 minute wait, and 10 tries per Google account, ever. The count follows the account.
- The Marshal sees every account that tried a wrong code and can reset one.
- Removing a member also bans the account, so it cannot rejoin with a code it already knows.
- A phone can only be registered for notifications under a key made from its own push address. No one can register another rider's phone as their own.
- 18 rule test files run against a local emulator. They prove what the rules allow and what they refuse.

### 2. Photos with no file store, inside the free plan

**The problem.** The usual place for uploaded files needs a paid plan. The crew's site runs on the free one.

**What I built.**

- Photos live in the database. The browser shrinks each photo first, to a viewing copy and a small preview. The original stays on the phone.
- Shrinking also drops hidden details, such as where a photo was taken.
- The rules only accept image data made this way, both copies together, from a crew member.
- The site stops taking photos at 90% of the free storage. Workouts and chat always have room.
- The Photos page shows how much space is used and how many more photos fit.

### 3. A watch connection that keeps as little as it can

- The sign-in uses PKCE and a single-use state value that lasts 10 minutes.
- The tokens live only on the server side, sealed with AES-256-GCM. They never reach a browser, a reply or a log.
- The provider pushes new data to a webhook. The webhook checks where the call comes from and that each record belongs to a connected rider. It keeps only the fields the site shows. It never keeps the activity name or the start coordinates.
- A daily job deletes data on a schedule. Each kind of record has its own time limit.
- Disconnecting deletes every record of that rider from the connection.

### 4. A game with no stored game state

- The shared ride, its stops and its obstacles are all worked out from the logged workouts. Nothing extra is stored.
- The ride moves one day at a time against that day's crew. So a friend who joins later never moves the riders back, and never brings back a beaten obstacle.

### 5. A water temperature estimate for race morning

- The estimate comes from a long public record of water temperatures near the race site.
- It shows a likely range, not just one number.
- A small Python tool refits the estimate when the record grows.

### 6. Fast on phones

- Code that only one page uses is left out of the first download. It loads with its page. A test covers this.
- The live conditions come from one small function with fixed sources and no input. Its answer is cached for 10 minutes.

### 7. Testing without touching the live site

- A local mode runs the real site code against emulators and a made-up project. Test sign-ins are made-up identities, never real accounts. Everything is thrown away when the emulators stop.
- 80 test files in four groups: 55 for the site, 18 for the security rules, 4 for the functions and 3 for the edge code.

## Left out on purpose

- The crew's name, its members and their race.
- The site's address and its invite code.
- All source code and settings.
