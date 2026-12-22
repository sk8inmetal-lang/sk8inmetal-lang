# Website for Shroombiosis, my supplement brand

The website for Shroombiosis, my own mushroom supplement brand. It is a health site. So the rules are strict: every claim must be one we are allowed to make, and every number must trace to a real document.

**This page is a write-up. It holds no source code.** The site is public. The code that builds it is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A static brand site: product, guides, a blog, lab results and legal pages |
| Status | Live |
| Link | [shroombiosis.com](https://shroombiosis.com) |
| My part | Design, build, content system and upkeep |
| Built with | Eleventy 3, Nunjucks templates, Markdown, plain JavaScript, Netlify functions, GitHub Actions |
| Size | 342 commits since June 2026. About 70 posts. 51 templates. 6 serverless functions. 10 quality check scripts |

## What it does

- Product, guide and blog pages. All the text is in the HTML. The site reads fine with JavaScript off.
- Lab results pages, with the lab certificates as files.
- A newsletter sign-up and a contact form.
- A countdown timer for emails. It is an animated image that the site's own server draws on each open.
- Posts can be given a future date. They go live on their day with no manual step.
- A plain-text summary of the site for AI assistants, kept current with the pages.
- Structured data on every page.

## Hard parts, and how I handled them

### 1. Health claims

**The problem.** A supplement site can say what a product supports. It cannot say that a product treats a disease. One careless sentence breaks that.

**What I built.**

- A written rulebook for the site. Claims use support language only, and the required disclaimer appears wherever a benefit is stated.
- No number is published unless we hold the document behind it: no strength figure, no dose, no rating, no review.
- No invented ratings, reviews or authors. Every post has a real, named author.
- One search question gets one page. A new post is checked against the old ones first, so two pages never compete.

### 2. Privacy on health pages

- A post about a sensitive health topic can switch off the ad pixel for that page. The address of such a page can count as health data, so it is not sent to an ad network.
- The same kind of switch removes the buy prompts from pages where selling would be wrong.

### 3. Contact addresses that scrapers cannot harvest

- No email address is written into the pages. A visitor taps a button, and only then does the site fetch the address.
- After each build, a guard scans the finished site for those addresses. A strict mode fails the run before anything is pushed.

### 4. A publishing job that checks its own work

**The problem.** A scheduled job can show a green check every morning and publish nothing. On a day with nothing due, a working job and a broken one look the same.

**What I built.**

- A post with a future date is held back at build time. A daily job asks the host to rebuild, so the post appears on its day.
- The job first reads which posts are due today. After the rebuild it checks the live site until those pages really answer.
- If a post was due and did not go live, the job fails and I get an email.

### 5. An email countdown that tracks no one

- Email cannot run code, so a countdown has to be an image that is drawn fresh on each open.
- A timer from an outside service would see every open. This one runs on the site's own domain and logs nothing.

### 6. Lab certificates

- The lab certificates are published as they came, with one change: a script blacks out our mailing address first.

### 7. Speed and access

- Images are converted to modern formats in the build. Fonts are self-hosted.
- Styles are written for small screens first.
- Colors meet the AA contrast level. Motion respects the visitor's reduced motion setting.
- A content security policy runs in report-only mode, with an endpoint that collects the reports.

## Left out on purpose

- All source code and settings.
