# TASK-002: A page for every screen

Asked for by the owner on 2026-12-25: update the landing page, with a page for every platform Quiblo supports, and
list them in the README.

## Problem & Motivation
The page still described two Android apps. Since 0.39.0 a release also carries Quiblo Remote, the desktop program, and
packages for LG and Samsung, and somebody looking for one of those found nothing here that said it existed.

## Scope
- A page each for Android phones, Android TV, Quiblo Remote, computers, LG and Samsung: what it does there, how to
  install it, what it leaves out, and what it was tried on.
- The front page: a card for each, and words that name phones, televisions and computers.
- The search and preview data, the sitemap, the social card and the README.

## Explicit Non-Scope
- A build step or a template. Six pages by hand are still less to maintain than a toolchain.
- Pages in other languages.
- Screenshots. The drawings are the real layouts, and they do not show anybody's catalogue.

## Acceptance Criteria
- Every platform a release has a file for has a page, linked from the front page, the other pages and the README.
- A preview says on its own page what it was tried on, and that includes "nothing yet".
- Nothing scrolls sideways at 375 px, and the pages read in full with JavaScript off.
