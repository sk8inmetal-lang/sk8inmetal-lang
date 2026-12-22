# Site for a federal IT services division

A marketing site for the federal IT services division of the company I work for. Government buyers read these pages to check facts: codes, certifications, contract vehicles and past work. So the facts have to be right, and they have to match everywhere.

**This page is a write-up. It holds no source code.**

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A static site of 12 pages, with a printable capability statement |
| Status | Built and deployed to a preview address. The move to the public domain is the company's step and has not happened yet |
| My part | Build, facts check and launch plan |
| Built with | Astro 5 with static output, TypeScript, Netlify |
| Size | 32 commits in one week, September to October 2026. 12 pages |

## What it does

- Pages for capabilities, contracting, past performance, critical infrastructure, About and Contact.
- A capability statement page that is set up for printing.
- An insights section with its first article.
- A plain-text summary of the site for AI assistants.
- Plain HTML and one style file. No framework JavaScript. The only script is a tiny one for printing.

## Hard parts, and how I handled them

### 1. One file for every fact

**The problem.** A site like this repeats the same facts on many pages. When one copy changes and another does not, a buyer sees two answers.

**What I built.**

- Every number, code, certification, client and contract vehicle lives in one facts file.
- Pages read from that file. Nobody retypes a fact into a page.
- A change is made once and shows everywhere.

### 2. Facts checked against the public record

- The facts were matched to the company's public small business registry profile. That profile is the record a contracting officer checks.
- Where two sources differ, the site follows the public profile.
- A claim needs proof on file before it goes on the site.

### 3. A launch that someone else has to finish

- The last step is a domain change that only the company can make.
- So the project carries a written launch checklist, with the owner's steps in order.
- Until then, link previews point at the preview address. The checklist says what to switch back once the domain is live.

### 4. Outside links

- A small build step runs on the finished pages. It makes every link to another website open in a new tab, and adds a note that screen readers speak.
- Because it runs on the finished pages, it also covers links that are added later.

## Left out on purpose

- The company's name, the division's name and the site's address.
- Every fact from the facts file: codes, certifications, clients and contract vehicles.
- All source code.
