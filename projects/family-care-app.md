# A private care app for my family

A small app I built so my family can look after a relative. It keeps track of what to take and when, upcoming appointments, and a short daily log.

**This page is a write-up. It holds no source code.** The app is private and for family only. This page describes it in general terms. It says nothing about the person it is for.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | An installable web app that also works offline |
| Who it is for | A few invited family members |
| Status | Private, for family only |
| My part | Design and build |
| Built with | One HTML page with plain CSS and JavaScript. Firebase Auth and Firestore. A service worker. Two small serverless functions. One Google Apps Script |
| Size | One page of about 5,400 lines. About 100 lines of database rules |

## What it does

- **Today.** The day's list, split into morning, bedtime and as needed. Each item is ticked off with one tap. There is also a "get tomorrow ready" step.
- **Appointments**, each with a countdown.
- **A daily log** of a few simple measurements.
- **History.**
- **A reference tab** for the items on the list.
- **A safety tab** with the family's own "call the doctor today if" rules.
- **Contacts** for the care team and pharmacies.
- **A printable report** to bring to the doctor.
- **Add from a photo.** Photograph a label and the app proposes an entry, so nobody has to type it.
- **A calendar feed**, so appointments show in a phone calendar.

## Hard parts, and how I handled them

### 1. Only the invited family

- Access is per person. Each person's record carries a list of the family members who may see it. Only they can read or write that person's records.
- A new account starts with nothing. It sees only the people it adds itself.
- Routine edits can never change who is on that list. So no stale copy of the app, bad import or slip of the finger can lock the family out. Changing the list is a deliberate step outside the app.
- A request for the whole collection is refused outright, not trimmed. Everything else in the database is closed.
- A rollback copy of the rules is kept ready.

### 2. A photo reader that keeps nothing

**The problem.** Reading a label from a photo needs an AI service. The photo must not end up stored anywhere.

**What I built.**

- A small relay with no memory. It checks that the caller is a signed-in family member. It sends one image to the AI service with a strict list of the fields to return. It hands back the proposal.
- It never stores or logs the image, the text or the result.
- The person reviews the proposal before anything is saved.

### 3. A calendar feed that cannot sign in

**The problem.** A phone calendar subscribes to a plain web address. It cannot sign in.

**What I built.**

- The app keeps a copy of one person's appointment list under a long random key. The key is the secret.
- The database rules let anyone who holds the key read that one copy, but never list what else exists. Only a family member can write it. Turning the feed off deletes the copy.
- The function that serves the feed holds no credentials at all. It reads the copy the same way an anonymous visitor would. It stores and logs nothing.

### 4. Calendar import by plain rules

- A script checks one family member's own calendar once an hour for visits that belong in the app. It uses fixed rules and no AI.
- Each event lands in one of three piles: sure, maybe or none. "Sure" is added by itself. "Maybe" waits for a tap. "None" is never written anywhere and never leaves the calendar.
- Every decision is remembered, so an event that was skipped is never imported again.
- A dry run shows what the script would do before it is switched on.

### 5. It has to work with no signal

- A service worker keeps the app itself available offline.
- The database keeps its own offline copy, so ticks made with no signal sync later.

## Left out on purpose

- Who the app is for, and everything about their health.
- Names, contacts and addresses.
- All source code and settings.
