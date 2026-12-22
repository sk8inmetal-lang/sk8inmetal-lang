# Website for The Flute Maiden

The website of The Flute Maiden, a performing musician: performances, music, lessons and a journal. I built it for the artist.

**This page is a write-up. It holds no source code.** The site is public. The code that builds it is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A static site with a journal that publishes on a schedule |
| Status | Live on its own domain |
| My part | Design, build and publishing automation |
| Built with | Plain HTML and CSS. No framework, no build step for the pages and no backend. Node for two small scripts. GitHub Actions. Netlify |
| Size | 75 commits since May 2026: 42 by me and 33 by the publishing job. 37 journal posts live and 6 scheduled |

## What it does

- Pages for the artist, the music, performances, events, lessons and contact.
- A journal with a paged index, 5 posts to a page, newest first.
- Posts are written ahead and go live on their day.
- A plain-text summary of the site for AI assistants.
- Structured data on the pages.

## Hard parts, and how I handled them

### 1. A journal with no content system

**The problem.** A journal needs an index, page numbers, a sitemap and a summary that all agree. A content system would do that, but it is one more thing to run and pay for.

**What I built.**

- Each post is an ordinary page. One list file holds what the index needs to know about every post: its address, date, title and summary.
- One script builds the paged index from that list. It also rewrites the journal parts of the sitemap and of the site summary, and leaves the rest of those files alone.
- Running the script twice gives the same files, byte for byte.
- A dry run mode shows what would change and writes nothing.
- Fixing the text of a post needs no rebuild.

### 2. Scheduled posts

- Drafts wait in a folder, with a queue file that holds their dates. The host blocks that folder, and the scripts folder, from visitors.
- A job runs once a day. It moves each due draft into place, adds it to the list, rebuilds the index and commits the change.
- The job starts off the top of the hour on purpose. Scheduled jobs on that service are delayed most at the full hour.
- A missed run loses nothing. The next run publishes anything whose date has passed.
- The job runs on a pinned system version. A job that nobody watches should not change its system in the middle of a content calendar.

### 3. Motion that respects the visitor

- Animations, hover movement and smooth scrolling only run for visitors who have not asked for less motion.
- The top of the home page has art that moves on its own. Anything that moves for more than 5 seconds needs a way to stop it, so there is a "Pause motion" button.

### 4. Speed on phones

- Fonts are self-hosted.
- There are no font preloads. When measured, they delayed the first paint on phones.
- Images below the first screen load late.

### 5. Structure that assistive tools can follow

- Each page has one main region. The menu marks the current page.
- Where a page has questions and answers in its structured data, the text there matches the visible text exactly.

## Left out on purpose

- The artist's contact details and the site's address.
- All source code.
