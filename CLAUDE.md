# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no build, lint, or test tooling in this repository. The site is a single static file.

- To preview, open `index.html` directly in a browser. There is no dev server.
- To check that the page loads without script errors, load it in a headless browser and listen for `pageerror`. Also confirm `document.documentElement.scrollWidth` equals the viewport width at 390px and 1200px, since the page must not scroll sideways.

## Architecture

The whole site is `index.html`: one HTML document with inline CSS in `<style>` and inline JavaScript. `README.md` only holds a short project description.

The page has three script blocks, in this order:

1. A classic `<script>` block that generates the illustration (the crowd holding browser-window placards) into `#art` as SVG, and wires the copy-to-clipboard button for the contact address.
2. A `<script type="module">` block that powers the AI chat. It calls `claude.use('sample')` and falls back to a message pointing visitors to email if that capability is unavailable. Its system instructions (`INSTR`) hold the only facts the assistant may use about Yair. Keep those facts in sync with the visible page text.
3. A classic `<script>` block for the accessibility panel. Settings (text size, high contrast, link underlines, reduced motion) are stored in `localStorage` under the key `yair-a11y`, and are applied as classes on `<body>`: `zoom-1`, `zoom-2`, `hc`, `ul`, `still`.

Visual styling is a single theme, neumorphism: `.glass` cards (a legacy class name, kept for the cards) use the same light grey surface as the page, with raised and pressed box shadows defined by the `--out`, `--out-s` and `--in` variables. The earlier neo-brutalist and glassmorphism styles are in git history only. The accessibility mode overrides this theme with `body.hc` rules, so any new glass component needs a matching high-contrast rule.

## Publishing

The site is published as a claude.ai artifact (slug `2d354e64-55bd-42f8-b67b-d8d030801555`), which is what visitors see. The repository is the source copy. After changing `index.html`, both must be updated: republish the artifact from this file, and commit and push to `origin/main`. The `<meta name="claude:search">` tag in `<head>` must describe the current page on every edit.

## Content constraints

- The site is in Hebrew, RTL (`lang="he" dir="rtl"`). Keep new text in Hebrew unless asked otherwise.
- The contact address `yair@example.com` is a placeholder. Replace it only when the user gives a real address.
- Do not add claims about clients, testimonials, prices, or credentials that the user has not provided.
