# Marketing site for a home security service

A marketing site for a home security service. I built it for the company I work for.

**This page is a write-up. It holds no source code.** The site is public. The code that builds it is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A static marketing site with city pages, a long guide and a blog |
| Status | Live on its own domain since July 2026 |
| My part | Build, content system and publishing automation |
| Built with | Astro 5 with static output, TypeScript, GitHub Actions, Netlify |
| Size | 113 commits since July 2026: 72 by me and 41 by the publishing job. 102 articles written, 65 of them live and 37 scheduled. 8 city pages |

## What it does

- A home page, a long guide, a product page, About, Contact and two author pages.
- 8 city pages from one template.
- A blog with categories and paging.
- A plain-text summary of the site for AI assistants. It is rebuilt on every build, so it never falls behind the pages.
- Structured data for the business, its services, the questions it answers, the articles, the authors and the page trail.
- A sitemap, made on every build.

## Hard parts, and how I handled them

### 1. A steady publishing rhythm with no daily work

**The problem.** A new site needs fresh articles for months. Nobody has time to publish by hand twice a week.

**What I built.**

- Articles are written ahead and saved as scheduled drafts.
- A scheduled job runs on Tuesdays and Fridays. It publishes one draft per run, stamps the date and pushes the change. The host then rebuilds the site.
- One per run is on purpose. Articles never land in a batch.
- As of December 2026 the job has published 41 times. 37 articles are still waiting their turn.

### 2. One rule for every outside link

- A small build step finds every link that leaves the site. It makes the link open in a new tab and adds a note that screen readers speak.
- It runs on every page and every article, including ones that do not exist yet. Nobody has to remember it.
- Links inside the site, email links and phone links are left alone.

### 3. Small screens

- The layout was checked at four phone widths, from 320 to 390 pixels, and at two desktop sizes. The check was for text that overlaps. There was none.

### 4. Copy rules, written down

- No invented statistics.
- The same written rules guide every article.

## Left out on purpose

- The company's name and the site's address.
- All source code.
