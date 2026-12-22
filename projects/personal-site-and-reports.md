# Personal site and report series

My own website. It is part résumé and part playground, and it carries a series of sourced explainers.

**This page is a write-up. It holds no source code.** The site itself is public. The code that builds it is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A personal site with an interactive home page, six small games and a report series |
| Status | Live |
| Link | [onuroncer.com](https://onuroncer.com) |
| My part | Design and build |
| Built with | Plain HTML, CSS and JavaScript. No framework. One Node script with no dependencies |
| Size | 335 commits since June 2026. 291 reports, published from July to December 2026 |

## What it does

- **An interactive home page.** You can drive a small truck down the page. Each section is a checkpoint, and the drive is rated at the finish. A walking character follows the scroll.
- **Touch controls on phones.** A joystick, jump and brake buttons, and a dock that folds away.
- **Six small browser games**, one for each role on the page. Among them: a typing game, a block stacker, a flask mixer and a blend lab.
- **A command palette** and page transitions.
- **Work samples**, a services page and a research page.
- **A report series.** 291 numbered reports in six subject areas: defense tech, supplements, lab science, AI in the lab, home security and energy storage. Each area has its own listing. There is an RSS feed too.

## Hard parts, and how I handled them

### 1. Almost 300 pages with no framework

**The problem.** Every new report has to show up in the main listing, its subject listing, the page numbers, the RSS feed and the sitemap. Doing that by hand goes wrong fast.

**What I built.**

- One data file is the single source of truth for every report: number, title, subject, date and summary.
- One small Node script reads that file and rebuilds the listing pages, the feed and the sitemap. It has no dependencies.
- The script never touches the reports themselves. It only writes listings.
- Running it twice gives the same output. So a rerun is always safe.
- It is not a build step on the host. The host serves plain files.

### 2. A playful home page that still works for everyone

- The games and the dock can be reached with a keyboard and a screen reader.
- Focus rings were fixed where they could not be seen.
- Phones get real touch controls. Touch targets and safe areas were set after a full check on phones.
- Extras such as a portrait overlay load late, so the main content shows first.

### 3. Many small steps

- 335 commits in about six months. Features land as small, named changes, so any one of them can be undone.

## Left out on purpose

- All source code.
