# Custom theme work for the Die Tryin Co. store

Custom sections and snippets inside the theme of Die Tryin Co., a live supplement and apparel store on Shopify.

**This page is a write-up. It holds no source code.** The store is public. The theme code is private.

Numbers on this page are as of December 2026.

## At a glance

| | |
|---|---|
| What | Custom files that sit on top of a third-party base theme |
| Status | Live |
| Link | [dietryin.co](https://dietryin.co) |
| My part | The custom files and the Git workflow around the theme |
| Built with | Shopify theme code (Liquid and JSON templates), CSS, JavaScript, Shopify's GitHub integration |
| Size | 52 custom files: 9 sections, 23 snippets and 20 assets |

## What the custom files do

- **Landing pages.** Sections for product landing pages, a sampler kit page and a rewards page.
- **A protein calculator** as its own section.
- **A size picker for the free gift** on the cart's reward bar. The reward bar itself is a third-party app.
- **Cart fixes.** One stops a double add to cart. One hands the shopper from the old cart page to the slide-out cart.
- **Structured data** for collections, pages, questions and reviews.
- **Accessibility fixes** on top of the base theme.
- **Self-hosted fonts** and the background art.
- **Tracking helpers** for sign-ups and blog reads.

## Hard parts, and how I handled them

### 1. One click, two adds

**The problem.** After a shopper changed a product option, one click on "add to cart" put two items in the cart. The theme's own form and a cart app both sent the request. A recorded real click proved it.

**What I built.**

- The cart app's request wins, because the app owns the slide-out cart and must stay correct.
- The theme's request is held for a moment. If the app has just added the same item, the theme's copy is answered on the spot and never sent.
- The fix fails open. On any error the request goes through unchanged. The worst case is the old behavior, never a broken cart.
- It has a kill switch: one flag turns it off.

### 2. Changes that undo themselves if something is missing

- The hand-off from the cart page to the slide-out cart hides the page for a moment. If the script that does the hand-off is missing, the page shows again at once. After 3 seconds it shows again whatever happens.
- With JavaScript off, the shopper gets the normal cart page.
- These changes carry a note on how to undo them, at the top of the file.

### 3. Accessibility fixes that barely change the look

- At 200% text size, a form field and the product badges used to push the page sideways. Now they shrink or wrap.
- Slideshow dots were too small to tap. Each one is now a 24 by 24 pixel target. The dot you see stays the same size. The dots only sit a little further apart.
- Hidden copies of scrolling text no longer take keyboard focus.

### 4. Changing a live store without breaking it

- Two branches, each tied to a theme in the store. One is the live theme. The other is a build theme.
- Work happens on the build theme. A preview link goes out for review. Only then is the change merged into the live branch.
- Edits that someone makes in the store's own theme editor come back into Git on their own. So the two never drift apart.
- The repo was seeded from the live theme, not from an old copy. Every one of its 429 files was checked against the store.

### 5. Surviving updates to the base theme

- All custom work lives in files with their own name prefix. An update to the base theme replaces the base files and leaves these alone.

### 6. Text from settings is never trusted

- On the rewards page, every value that comes from data or from a setting is escaped before it is printed. A name cannot smuggle markup into the page.

## Left out on purpose

- The names of the base theme and of the store's apps.
- All source code and settings.
