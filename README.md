# Hi, I'm Onur Oncer

I build software for small businesses and for the people around me: business apps, company websites, online stores and Android apps.

Most of my code is private, because it runs real businesses with real data. So this page links to write-ups instead of code. Each one says what I built, what was hard and how I handled it. No source code is published here.

**How I work.** I work with AI coding agents (Claude Code). They write most of the code. I decide what gets built and how it should behave, and nothing goes live without my OK. The write-ups show the habits that keep this safe: tests, previews before a release, and written rules for each project.

Numbers on this page are as of December 2026.

## Business software

### Bid Tracker

A bid management web app that I built and run for a small government contractor. A real team uses it every day.

- Tracks government bids from first notice to final payment: finding bids, quotes, awards, change orders, invoices and payments.
- An MCP connector lets each teammate's own Claude read and change tracker data, as that person. Its edits to a bid's details, status, people and amounts come with an Undo button.
- One pricing engine and one cash module, so the screens agree on the numbers.
- More than 2,000 automated tests. Every release goes to a no-traffic preview first, then gets promoted.

React, TypeScript, Vite, Express, Firebase, Cloud Run · Live

**[Read the case study](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/bid-tracker/README.md)** · [Architecture](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/bid-tracker/ARCHITECTURE.md)

## Android apps

### Fitness app for Die Tryin Co.

An Android app for Die Tryin Co., a supplement and apparel brand. It puts training, food tracking and supplement tracking in one place, tied to the brand's online store.

- Calorie and macro targets come from published sports nutrition equations. A weekly check reads the real weight trend and suggests a change.
- Premium features are unlocked by store purchases. Only the server can grant them. It checks the store's signature on each order event and keeps a ledger.
- 856 unit tests for the app and more than 180 tests for the server code.

Kotlin, Jetpack Compose, Firebase, TypeScript · In a closed test

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/fitness-app.md)**

### A guided fitness test for my exercise bike

A personal build of Grupetto, a community-made Android app for Peloton bikes. I added a guided 20-minute FTP test with voice coaching.

- Eight steps, about 53 minutes, with a countdown, live power and pacing advice.
- The result can be saved as the FTP that the power zones use.
- The original project is credited. My build stays private, because the original has no license file.
- Not affiliated with the maker of the bike.

Kotlin, Android · Personal project

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/bike-ftp-test.md)**

### New software for old camera glasses

A pair of camera glasses still worked, but the software no longer supported them. I built a small Android app that gets the videos off them, so working hardware stays in use instead of becoming waste.

- Pairs over Bluetooth, lists the videos and copies them to the phone's gallery.
- Never deletes or changes a recording on its own. Deleting is a separate button.
- Three test suites. One plays whole sessions on a computer, with 589 checks, so mistakes show up there first and not on the old glasses.

Java, Android, Bluetooth Low Energy · Personal project

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/camera-glasses.md)**

## Personal projects

### Training site for a triathlon crew

A private, members-only site for a small group training for a half-distance triathlon: a shared dashboard, weekly plans, chat, a training log and race-day tools.

- No framework and no server of my own. The database security rules are the security boundary, and they have their own tests.
- Connects to Strava or takes workout files. A watch connection is built too. Its tokens stay on the server side, encrypted, and it keeps as little data as it can.
- Photos fit inside the free database plan. The browser shrinks each one first.
- About 1,300 tests in 80 test files.

HTML, CSS, JavaScript, Firebase, Netlify functions · Live, members only

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/training-crew-site.md)**

### Personal site and report series

My own site: an interactive home page, six small browser games, and a series of 291 sourced explainers in six subject areas.

- Plain HTML, CSS and JavaScript. No framework.
- One data file drives the report listings, the RSS feed and the sitemap, through a small script with no dependencies.
- The interactive parts work with touch and with a keyboard.

HTML, CSS, JavaScript, Node · Live

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/personal-site-and-reports.md)** · [onuroncer.com](https://onuroncer.com)

### A private care app for my family

A small app I built so my family can look after a relative: what to take and when, appointments and a short daily log. It is described here in general terms only.

- Access is per person. Only the family members on a person's list can read or write that person's records. Routine edits can never change that list.
- Add from a photo: a relay with no memory sends one image to an AI service and hands back a proposal. It stores and logs nothing.
- A calendar feed that needs no sign-in. A long random key is the secret, and the function that serves the feed holds no credentials.

HTML, CSS, JavaScript, Firebase, Netlify functions, Apps Script · Private, for family only

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/family-care-app.md)**

## Company and client websites

### Marketing site for a home security service

Built for the company I work for. A static site with city pages, a long guide and a blog that publishes itself on a schedule.

- 102 articles written ahead. A scheduled job publishes one on Tuesdays and Fridays.
- Structured data on the pages, a sitemap, and a plain-text summary for AI assistants that is rebuilt on every build.
- Checked on phone screens down to 320 pixels wide.

Astro, TypeScript, GitHub Actions, Netlify · Live

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/home-security-site.md)**

### Website for Shroombiosis, my supplement brand

The website for my own mushroom supplement brand. It is a health site, so the rules are strict.

- Every health claim follows written rules. No number is published unless it traces to a real document.
- Pages on sensitive health topics do not load the ad pixel.
- After each build, a guard scans the finished site for email addresses that should stay hidden from scrapers.

Eleventy, Nunjucks, JavaScript, Netlify functions · Live

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/supplement-brand-site.md)** · [shroombiosis.com](https://shroombiosis.com)

### Website for The Flute Maiden

Built for a performing musician who works under that name. Performances, music, lessons and a journal. Plain HTML and CSS with no framework.

- A journal with no content system: one small script builds the paged index, and a daily job publishes scheduled posts.
- Motion only runs for visitors who have not asked for less motion. The moving art on the home page has a pause button.
- Fonts are self-hosted, and font loading was tuned by measuring on phones.

HTML, CSS, Node, GitHub Actions, Netlify · Live

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/musician-site.md)**

### Site for a federal IT services division

Built for the company I work for. Every fact on the site lives in one file, so a number, a code or a certification cannot disagree between pages.

- Static pages with no framework JavaScript.
- A capability statement page that is set up for printing.
- The facts were checked against the company's public registry profile.
- A written launch checklist for the domain switch.

Astro, TypeScript, Netlify · Built, waiting on the domain switch

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/federal-it-site.md)**

## Online stores

### Custom theme work for the Die Tryin Co. store

Custom sections and snippets inside the Shopify theme of Die Tryin Co., a live supplement and apparel store.

- 52 custom files sit next to a third-party base theme. They are named apart, so theme updates do not overwrite them.
- A fix for a double add to cart that fails open: on any error the shopper's click goes through as before.
- Landing page sections, a gift size picker in the cart, structured data snippets and accessibility fixes.
- A Git workflow for the theme: build on a staging theme, share a preview link, then merge to live.

Shopify Liquid, JavaScript, CSS · Live

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/store-theme.md)** · [dietryin.co](https://dietryin.co)

### Storefront prototype with content checks in the build

A one-day prototype of a store for research-use-only lab products. The build fails if a page breaks a content rule.

- Build gates: a banned-phrase check, a required notice, image alt text, structured data validation and a link check.
- A typed product catalog, validated on every build.
- Nine short decision records explain the choices.

Next.js, React, TypeScript, Tailwind CSS · Prototype, not launched

**[Read the write-up](https://github.com/sk8inmetal-lang/sk8inmetal-lang/blob/main/projects/research-storefront.md)**

## About these write-ups

- The code for these projects is private. No source code, settings or real data are published here.
- Customer and teammate names are left out on purpose, and so are some business names.
- Other people's work that I build on is credited on its page.
- Questions are welcome through my GitHub profile.
- All rights reserved. These pages describe my work. They are not a license to use it.
