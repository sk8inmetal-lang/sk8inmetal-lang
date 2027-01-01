# Bid Tracker

A bid management web app for a small government contractor. I built it and I run it. It is live, and a real team uses it every day.

**This is a case study. It holds no source code.** The code is private because it runs a real business with real data.

Numbers on this page are as of January 2027, app version 2.66.0.

## At a glance

| | |
|---|---|
| What | A web app that tracks government bids from first notice to final payment |
| Who uses it | A small team: the people who find, price and submit bids, a sales rep who works leads, and admins |
| Status | Live in production, in daily use |
| Releases | 81 releases with user-facing notes, June 2026 to January 2027 |
| Tests | 6,057 automated tests in 287 test files, plus 258 checks of the database and file security rules |
| AI | A connector with 60 tools. Each teammate's own Claude can look things up, make changes and prepare documents, as that person |
| Stack | React 19, TypeScript, Vite, Tailwind CSS, Express, Firebase (Auth, Firestore, Storage), Cloud Run |

More detail on how the parts fit together: [ARCHITECTURE.md](ARCHITECTURE.md).

## What the app does

A bid moves along a set path: Available, In Progress, Quoted, Submitted, then Won, Lost or No Bid. The app covers every step.

**Bids**
- A dashboard of every bid with its status, due date and the people on it. It opens on your own bids.
- A workspace for each bid: details, buyer contact, files, notes, follow-ups and history.
- Needs Attention: one list of deadlines, due follow-ups, amendments, awards and won bids waiting on money.
- Combine two duplicate bids into one. The app shows both side by side first, and says afterwards what stayed behind. A deleted bid stays in Trash for 30 days, with Undo. One that was combined into another stays there.

**Finding bids**
- Find Bids: a daily feed of open federal opportunities from SAM.gov. It is pulled every morning, so there is no waiting. Filtering runs in the browser and is instant.
- Bid invitations that arrive by email from construction bid networks land in the same feed. Fixed rules read them. No AI is involved.
- The app watches the bids you track. When a solicitation is amended, reposted under a new number, or awarded, it shows in Needs Attention and the people on the bid are alerted in the team chat. Amendments and possible reposts are also emailed, and the email repeats on weekdays until someone marks it reviewed.

**Quotes and pricing**
- One quote builder with a template dropdown.
- A quote tracker for supplier quotes, and links where a supplier can open a bid's files. A link ends after 30 days and can be switched off.
- Pricing Radar: how your price compares with real award amounts for similar work.
- A Market tab: the median price and typical range for each industry or product code, recent winners, and contracts that end soon. It is built from public award records on SAM.gov and USASpending.gov.

**Won bids and money**
- Customer invoices, supplier payments and a cash status for each won bid: received, owed, overpaid or done.
- Change orders with approval. The original award stays on record.
- Lost bids show who won, the winning price and how far apart the two prices were.

**Sales**
- A Leads Portal built for calling: a daily call list, one-tap call logging, follow-up tasks, a calendar, and KPI reports that export to PDF and Excel.
- Each person can see their own Outlook emails with a lead's people on that lead. The browser asks Microsoft directly. The app's server and database never see the emails, and nobody else can.

**Reference data and documents**
- Vendors and their contacts, with an Excel export.
- Past Performance: a library of experience references, ready to paste into a proposal.
- An in-app PDF editor: add text, white out, highlight, draw, sign, stamp, merge files and reorder pages. Every save keeps the earlier version.
- A compliance checklist for each bid. Every item shows its source: the file, the page and the exact words.

**Team**
- Who is online and what they are working on, direct messages, and a team activity scoreboard.
- A shared team checklist. Type @ and a name to tag a teammate: they get a ping in the team's Discord, a pop-up in the app, and a count on the menu button until somebody marks the task done. Their own Claude can read the list, add a task, tick one off, and remind them of what is open.
- Per-person access to sections, an admin role, a command palette, dark mode, and a "What's New" note after every release.

## Hard problems, and how I solved them

### 1. Letting an AI change live business data, safely

**The problem.** The team wanted to ask an AI about bids and have it make updates for them. The data is real. An AI can misread a request, repeat itself, or be tricked by text hidden inside a document.

**What I built.** An MCP server inside the app. MCP (Model Context Protocol) is the standard way AI assistants talk to other apps. Each teammate connects their own Claude once and signs in with their company Microsoft account. The connector has 60 tools: 21 look things up and 39 make changes.

How it stays safe:

- **It works as you.** The AI sees and changes only what that person can see in the app. The server checks this on every call. Each tool belongs to a section of the app, and a person only gets the tools for their sections.
- **It fails closed.** No profile, a switched-off account or an unknown tool all mean no.
- **Money has tighter rules.** Through the AI, only the people on a bid, or an admin on any bid, can change its price and cost, and never while the bid is Won, Lost or No Bid. A price or cost change that only admin rights allowed is marked as an admin's, in the answer and in the bid's history. It always shows in Needs Attention, with an Undo. Marking a bid Submitted, Won or Lost is for the same people: the AI shows the amounts first and saves after a yes. A change order that the AI fills in as approved or declined counts only once a person presses Confirm. The AI can never delete anything for good.
- **A yes is good for one thing.** Before it saves our own quote, an invoice or a payment, opens a file to suppliers, or combines or trashes a bid, the AI shows exactly what would happen. The answer carries a code for that very change. If anything it showed has changed by the time the person says yes, the code no longer works and it has to ask again.
- **Any bid can be hidden from AI.** Turn on the "No AI" switch for a sensitive bid and the AI stops seeing it: the bid, its files, its quotes and any past performance record made from it. Opening it directly is refused at once. Searches and lists drop it within about a minute.
- **Outside text is treated as data.** Solicitations, emails and vendor files can hold planted instructions. The connector labels that text as untrusted, shows each link in it only as the site's name, and never returns a file's storage address.
- **It says what it cannot do.** When there is no tool for a request, the AI has to say so. A help tool then gives it the screen, the button and who may press it, from a list of 201 tasks that a test checks against the app's own code. It may not quietly save a note instead, which is what it once did.
- **Everything is on the record.** Each change is saved with the person's name and "via Claude". Every call is logged. For a change, the audit row is written in the same database transaction as the change itself. It holds ids, field names and a few numbers and flags, never the text.
- **There are limits.** 60 requests a minute and 200 a day for each person, plus a daily budget for the whole connector. If the budget runs out, the AI pauses until the next day. The app itself keeps working.
- **Sign-in runs out.** Every 30 days the person signs in again. AI access can be switched off for any one person. Only approved AI apps can connect.
- **The company pays for no AI usage.** The AI work runs on each teammate's own Claude account. Before connecting, each person reads a short list of AI rules and agrees to them.

### 2. Undo for AI edits, and no silent overwrites

**The problem.** An AI edit is saved at once. If it is wrong, the people on that bid need to see it and reverse it. And two writers must not erase each other's work: a person with a form open, and an AI saving at the same moment.

**What I built.**

- Each AI edit to a bid's details, status, people, dollar amounts, result, own quote, invoices, supplier payments, Go/No-Go memo or compliance checklist leaves a notice on the bid. The bid's other people see it in Needs Attention with what changed, an **Undo** button and a **Got it** button, for 7 days.
- The notice stores the old and the new values. Undo puts the old ones back. A person can also just tell the AI to take its change back.
- Notes, follow-ups, supplier outreach, change orders and edits to sales leads and vendors made through the AI have no Undo. For a lead or a vendor, the AI tells the old and the new value. A wrong note or outreach entry is fixed in the app. A wrong pending change order can be fixed or taken back, and the bid's history keeps its old wording.
- Each of these edits must carry the bid's last-updated time, as the AI last read it. If the bid changed since then, nothing is saved and the AI reads it again first.
- If the AI sends the same change twice within 10 minutes, for example after a network hiccup, it is saved once.
- If a bid already has many AI changes that nobody has looked at, the AI cannot add more until someone reviews them.
- The app's own Edit Bid form now saves only the fields the person changed, in a transaction. It no longer undoes a change that a teammate or the AI made while the form was open.

### 3. Money math in one place

**The problem.** The same sums were worked out in several screens: markup, margin, tax, shipping, profit, what is still owed. Copies of the same math can drift apart.

**What I built.**

- **One pricing engine.** Pure functions with no screen code: markup or margin pricing, shipping, tax and rounding to cents. The quote builder and the quote tracker both call it, so a quote and the bid it turns into always match.
- **One cash module.** It answers one question for a won bid: where does the money stand? The bid table, the won-bid screen, Needs Attention, the reports and the AI connector all read the same answer.
- Profit counts money actually received, not just invoiced.
- Sums run in whole cents. Amounts within half a cent count as equal, so a bid is never stuck one cent short of settled.
- Tests pin worked examples. When change orders were added, a table of sample bids had to give exactly the same numbers as the version before.

### 4. Change orders with approval

**The problem.** After a win, the contract changes. The customer adds work or takes some out. The app has to track that without losing the original award, and without counting a change that nobody signed.

**What I built.**

- Each change order records what changed, the price change, the cost change, the dates and the signed copy.
- In the app, anyone can add one as Pending. Pending change orders are listed but never counted.
- Only the person working the bid or an admin can approve or decline. Approval needs proof: the signed document, or a note on how it was approved.
- The original award and cost stay frozen. The current contract is always worked out as the original plus the approved changes. No derived total is stored, so the numbers cannot drift.
- Each action saves in one transaction, together with its line in the activity log. A retry after a network hiccup is recognized and saved once. A change made from a stale copy is refused.
- An approved change order is never deleted in one step. An admin has to move it back to Pending first.
- If approved money changes on a bid that was already archived, the bid reopens on its own.
- **Through the AI the rules are narrower.** Only the people on a bid, or an admin on any bid, can add one, and only as Pending. A person can have the AI fix or take back a pending one they added, on a bid they are on. An admin can do that to any pending one. It can prepare an approval or a decline. A person has to confirm that in the app, and the notes say who prepared it, who confirmed it and when.
- A change order that is taken back stays on the list as Withdrawn. It never counts and keeps its number. It is stored so that a browser tab still running an older version reads it as declined, never as pending money.
- A fix through the AI must carry the change order's own version, so a fix made from an old copy is refused. The AI gets the whole text of each change order. Links in it show only as the site's name, and a fix that would save that shortened text over the real one is refused. So a one-word fix never loses the rest.
- An add sent twice through the AI, for example after a lost connection, is saved once, even if somebody changed the first one in between.

### 5. A daily pull instead of live searches

**The problem.** Searching SAM.gov live from every browser is slow and spends API quota.

**What I built.**

- Once a day a scheduler calls the server. The server pulls new notices for the company's watch list of industry codes, product codes and set-aside types. It saves one snapshot file.
- Every browser loads that snapshot and filters it locally. Filtering is instant and makes no API calls.
- SAM.gov often posts one opportunity under several notice IDs. The feed folds them into one card.
- The same run checks tracked bids for amendments, possible reposts and posted awards.
- A failed pull is visible. A pull that comes back empty or badly cut keeps the previous snapshot. The feed then says the list is old, and the team chat gets a warning.
- API keys expire. The app reads the health of each key from what SAM.gov actually answers. The account owner can replace a key in the app, and the new key is tested before it is saved.

### 6. Reading outside files without risking the live server

**The problem.** The AI can read the text of a bid's PDF, spreadsheet and Word files. Those files come from outside the company. A crafted file can make a parser burn huge amounts of time or memory, and the parser runs on the same server as the live app.

**What I built.**

- Each file is read in its own worker thread, with hard limits on time and memory. One file at a time.
- If a file goes over the limits, the worker is stopped. The AI gets a plain answer: the file is too big or too complex to read safely. The app keeps running.
- The test suite feeds the reader crafted "bomb" files and checks that the server stays responsive.
- The build runs a smoke test. It starts the real worker, reads a test spreadsheet and a test PDF, and checks that two crafted files are refused. If that fails, the build fails and nothing ships.

### 7. Releases that do not break a live app

**The problem.** One person ships changes to an app that a team uses all day.

**What I built.**

- Every change takes the same path: edit, deploy a preview that gets no traffic, check it, then promote. Rollback means moving traffic back to the last good revision.
- Before each promote: a type check, the full test suite, and both builds.
- Each release bumps the version and adds notes in plain language. Users see them in a "What's New" popup after they reload.
- When something does not save or load, the app says so, and why when it knows. It does not show an empty list instead.
- Open tabs heal themselves. When a new version ships and an old tab cannot load a screen, it reloads once on its own.
- The security rules for the database and the files have their own test suites. They run in the Firebase emulator before any rules change.
- The latest AI connector releases went through three to eight rounds of review before they went live. The rounds use the real app in a real browser, with two people and an AI changing the same bid. Confirmed problems were fixed, with a test. A few very rare ones were written down for a later release.

### 8. Tests that match how the app can fail

- 6,057 tests in 287 files.
- Business rules live in pure modules with no screen code and no database: pricing, cash status, change orders, AI edits, the attention list, dates. That makes them cheap to test well.
- The connector's database writes run against an in-memory stand-in, so each rule is tested without a real database.
- Date code is tested under several time zones. The server runs in UTC and the team does not, and a due time has to stay right in the bid's own time zone, daylight saving included.
- 258 security rule checks confirm that outsiders are denied, team members are allowed, and tampering is blocked.

## How it was built

The app started as a prototype from an AI app builder. I moved it onto its own container, added the test suite and the release process, and kept building from there.

I work with AI coding agents (Claude Code). They write most of the code, review it from several angles, and check each claim against the code. I decide what gets built and how it should behave. Nothing goes live without my OK.

## What is next

- A separate staging database, so write tests never touch real data.
- Change orders built from quote line items.

## About this page

No source code, no configuration and no real data are published here. Company, customer, vendor and teammate names are left out on purpose. Questions are welcome through my GitHub profile.

All rights reserved. These pages describe the work. They are not a license to use it.
