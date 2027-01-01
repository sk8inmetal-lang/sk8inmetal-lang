# Architecture

How the Bid Tracker fits together. Names here are generic on purpose. Real service names, addresses, ids and settings are left out.

## The big picture

```mermaid
flowchart TB
  U["Teammate in a browser"]
  C["A teammate's own Claude"]
  SCH["Cloud Scheduler"]

  subgraph RUN["Cloud Run: one container"]
    WEB["React app<br/>served as static files"]
    MCP["MCP connector"]
    API["Express server<br/>API and scheduled jobs"]
  end

  subgraph FB["Firebase and Cloud Storage"]
    AUTH["Auth<br/>company Microsoft sign-in"]
    DB[("Firestore")]
    ST[("Storage<br/>files and snapshots")]
  end

  SRC["SAM.gov and USASpending.gov APIs,<br/>bid invite inbox"]
  ALERT["Team chat and email alerts"]

  U -->|"loads"| WEB
  U -->|"signs in, then reads<br/>and writes directly,<br/>checked by security rules"| FB
  U -->|"API calls"| API
  C -->|"tool calls"| MCP
  SCH -->|"daily and weekday jobs"| API
  MCP -->|"AI look-ups and changes,<br/>file reads"| FB
  API -->|"server access,<br/>saved snapshots"| FB
  API -->|"pulls from"| SRC
  API -->|"sends"| ALERT
```

There are three ways in:

1. **A teammate in a browser.** The React app talks to Firebase directly for most things, and to the server for the rest.
2. **A teammate's own Claude.** It calls the AI connector, which acts as that person.
3. **The scheduler.** It starts the daily and weekday jobs on the server.

## Walk through

### 1. Front end

- React 19 and TypeScript, built with Vite, styled with Tailwind CSS. It is a single-page app.
- For most reads and writes the browser talks to Firebase directly. Firestore listeners keep open screens live. Files upload straight to Storage.
- Security rules decide what each signed-in person may read and write.
- Heavy screens load as separate chunks, only when opened: analytics, leads, vendors, past performance, the quote workspace, the PDF editor and the market dashboard.
- After a release, an old tab that cannot load a chunk reloads once on its own.

### 2. Server

- One Express app in one container on Cloud Run, running on Node 20.
- It serves the built front end.
- It runs the scheduled jobs (see part 5).
- It does the work a browser should not do alone. One example is combining two duplicate bids in a single transaction.
- It hosts the AI connector on one HTTP endpoint (see part 4).
- It reaches the database through the Firebase Admin SDK.
- The server is bundled once at build time. It does not compile itself at startup.

### 3. Data and sign-in

- **Firebase Auth.** The team signs in with company Microsoft accounts.
- **Firestore.** Bids, leads, vendors, past performance references and the activity history.
- **Storage.** Bid files, signed change order copies, and the cached snapshots the server writes.
- A won bid's current contract is never stored. It is always worked out as the original award plus the approved change orders.
- Change orders, AI writes and Edit Bid saves run in transactions. A repeated change order action or AI write is recognized and saved once.

### 4. The AI connector

The connector is an MCP server built with the official TypeScript SDK. Tool inputs are typed schemas. It lives inside the same Express app.

```mermaid
flowchart LR
  C["A teammate's own Claude"]
  IDP["Hosted OAuth service"]
  PAGE["The app's Connect page<br/>AI rules and<br/>Microsoft sign-in"]

  subgraph SRV["The connector, inside the server"]
    GATE["Token check, person check,<br/>rate limits"]
    TOOLS["60 tools<br/>policy check on every call"]
    IDX["Cached index<br/>No AI bids left out"]
    WRK["File reading and PDFs<br/>worker threads"]
  end

  DB[("Firestore")]
  ST[("Storage")]

  C -->|"connects once"| IDP
  IDP -->|"sends the person to"| PAGE
  C -->|"tool calls with<br/>an access token"| GATE
  GATE --> TOOLS
  TOOLS -->|"look-ups"| IDX
  IDX -->|"keeps current from"| DB
  TOOLS -->|"changes: one transaction,<br/>with an audit row"| DB
  TOOLS -->|"downloads a bid file"| ST
  TOOLS -->|"hands over the bytes"| WRK
```

**Sign-in.** A hosted OAuth service runs the OAuth part. The app's own Connect page shows the AI rules and does the company Microsoft sign-in. The access token is tied to this connector's own address.

**What happens on every request:**

1. Verify the access token: signature, issuer, audience and expiry.
2. Check that the AI app is on the approved list.
3. Map the token to the app's own user. Identity comes from the verified token only, never from a profile a person can edit.
4. Load the person: account state, role, allowed sections, and whether their AI access is on.
5. Apply the rate limits for that person.
6. Hand the message to the MCP SDK. One message per request, with a small size limit.
7. The tool checks the policy again. It reads from a cached index with "No AI" bids left out. It returns only an allowed list of fields, or makes its one write. Then it writes an audit row.

**The cached index.** Each server instance keeps a copy of bids, leads, vendors and past performance in memory. It starts from a saved snapshot. After that, for the large collections, it reads only what changed. A search costs almost no database reads. The connector's own writes go into the copy at once, so it can read what it just wrote. Opening one bid reads that bid itself first, so a bid that was just marked "No AI" is refused at once.

**Tools.** 21 look-up tools and 39 change tools. A few examples: `search_bids`, `get_bid_more`, `tracker_help`, `get_bid_file_text`, `bid_stats`, `market_lookup`, `needs_attention`, `set_bid_amounts`, `add_change_order`, `add_vendor_outreach`, `set_bid_result`, `save_our_quote`, `save_invoice_or_payment`, `make_bid_pdf`. Lists return short summaries. Contact details come only from single-record tools.

**Life of an AI edit:**

```mermaid
sequenceDiagram
  participant T as Teammate
  participant C as Their Claude
  participant S as Connector
  participant D as Database

  T->>C: Move the due date to Friday at 2 PM
  C->>S: get_bid
  Note over S: Check the token,<br/>the person<br/>and their sections
  S->>D: Read the bid
  S-->>C: Bid details and its last-updated time
  C->>T: Says what it will save
  C->>S: update_bid, with that last-updated time
  Note over S: Check again.<br/>Count the call<br/>against the limits.
  S->>D: One transaction
  Note over S,D: Read the bid again. Refuse if it changed,<br/>was deleted or is marked No AI.<br/>Otherwise save the change, a history row,<br/>an Undo notice and an audit row.
  S-->>C: What was saved
  Note over T,D: The bid's other people see the change in Needs Attention for 7 days, with Undo.
```

**Reading files.** When the AI asks for the text of a PDF, spreadsheet or Word file, the server checks the file's size first, downloads it, and hands the bytes to a worker thread. The worker has hard limits on time and memory. Only one file is read at a time. A second worker makes and joins PDFs, in the same single place and under the same limits.

### 5. Scheduled jobs

Cloud Scheduler calls protected endpoints on the server. Most jobs have a dry-run mode that counts what they would do and writes nothing.

- **Daily pull.** Fetch new SAM.gov notices for the watch list and save one snapshot. Browsers load the snapshot and filter it locally.
- **Checks on tracked bids.** In the same run: amendments, possible reposts under a new number, and posted awards.
- **Award history.** Collect public award records from SAM.gov and USASpending.gov for the Market tab and Pricing Radar.
- **Inbox scan.** Read emailed bid invitations with fixed rules and add them to the Find Bids feed.
- **Clean-up.** On weekdays, bids that have been in Trash for 30 days are deleted with their files, and supplier links whose last day is over are closed. Only the server deletes for good. No open browser tab does.
- **Alerts.** A morning summary to the team chat, alert emails, and reminders for alerts nobody has marked reviewed.

### 6. Build and release

1. The image build installs dependencies, builds the front end with Vite and bundles the server with esbuild.
2. The build then checks that all three server bundles parse, and runs a smoke test of the file reader and the PDF maker. If any step fails, the build fails.
3. The new revision is deployed with no traffic, behind a stable preview address.
4. After the checks pass and I give the OK, traffic moves to the new revision.
5. Rollback is moving traffic back to the last good revision.

Every release bumps the version and adds plain-language notes that users see in the app.

### 7. Code layout

Folder level only.

| Folder | What lives there |
|---|---|
| `src/components` | Screens and UI parts |
| `src/features` | Self-contained features: quotes with the pricing engine, and change orders |
| `src/lib` | Pure business rules: cash status, change orders, the attention list, due times, permissions |
| `src/domain` | Pure builders that shape each AI-made record the same way the app's own forms do |
| `src/data` | Database access: repositories and small transactional stores |
| `src/mcp` | The AI connector: sign-in checks, policy, limits, tools, the cached index and file reading |
| `tests` | Security rule tests that run in the Firebase emulator |

Unit tests sit next to the code they test.

## Design rules I keep to

- **Pure rules, thin screens.** Pricing, cash status, change orders and AI edit rules are plain functions with no screen code and no database. Screens and the connector call them.
- **One source for each number.** One pricing engine. One cash module. One change order planner, used by both the app and the connector.
- **Safe retries.** A change order action or an AI write that is sent twice is saved once.
- **Never overwrite a newer change.** A save from a stale copy is refused.
- **The AI side fails closed.** If a check cannot be made, the answer is no.
- **Snapshot first.** If a daily file or a cached copy can answer, no live query runs.
