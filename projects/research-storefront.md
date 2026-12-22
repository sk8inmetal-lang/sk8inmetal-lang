# Storefront prototype with content checks in the build

A one-day prototype of an online store for research-use-only lab products. The store itself is ordinary. The interesting part is the set of checks that run on every build.

**This page is a write-up. It holds no source code.** The prototype is private and was never launched. Its catalog holds placeholder products only.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | A storefront prototype: 23 pages, one server endpoint and a placeholder catalog |
| Status | Prototype. Not launched |
| My part | Design and build |
| Built with | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Zod |
| Size | 12 commits in one day, August 2026. 85 TypeScript files. 6 build checks |

## What it does

- A design system built on tokens, in light and dark.
- Home, collection and product page templates. The content is rendered on the server. On a product page, the buy box is the only part that runs in the browser.
- A typed catalog, one file per product. Each file is validated against a schema.
- An age gate that asks again after 90 days, and a research-use notice with fixed wording.
- A cart, with a server endpoint that validates it.
- Payment sits behind one interface, so a provider can be swapped without touching the pages.
- Structured data from typed builders. Empty values are left out, so placeholder data never lands in it.

## Hard parts, and how I handled them

### 1. Rules that a person would forget

**The problem.** A store in a regulated category has content rules. Certain phrases must never appear. A notice must always appear. One tired edit breaks a rule, and nobody sees it until later.

**What I built.**

- Six checks run with every build:
  1. A banned-phrase check against a written word list.
  2. A check that the required notice is present.
  3. A check for alt text on images.
  4. A check that placeholder data is marked the same way everywhere.
  5. A check that every block of structured data is valid.
  6. A check that every internal link leads somewhere.
- The first four run before the build. The last two run on the built pages.
- If one check fails, the build fails. Nothing ships.
- The checks are plain scripts wired into the build itself, not a separate CI service. Any machine that builds the site runs them, the host included.

### 2. Placeholder data that cannot leak

- Every placeholder product is marked as a placeholder, out of stock and priced at zero.
- Placeholder pages are hidden from search engines and carry no offer in their structured data.
- The checkout is hidden, unlinked and switched off.

### 3. Decisions on paper

- Nine short decision records say what was chosen and why. One of them records a store platform that was looked at and turned down.
- A compliance file maps each rule to the place in the code that enforces it.

## Left out on purpose

- The product category in detail, and the payment methods that were considered.
- All source code and settings.
