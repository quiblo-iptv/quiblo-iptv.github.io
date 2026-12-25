# quiblo-iptv.github.io

The landing page for [Quiblo](https://github.com/quiblo-iptv/quiblo-app), served at the root of
`quiblo-iptv.github.io`.

Static HTML, CSS and JavaScript with no build step. That is deliberate: a landing page is a
handful of pages, and a toolchain here would be a thing to maintain rather than a thing that
helps. Run `python3 -m http.server` in this folder and open it in a browser.

## The screens Quiblo runs on

Each has a page of its own here, with what it does there, how to install it and what it leaves out.

| Screen | Page | Take from [the latest release](https://github.com/quiblo-iptv/quiblo-app/releases/latest) | State |
| :---- | :---- | :---- | :---- |
| Android phones and tablets, Android 11+ | [`/android/`](https://quiblo-iptv.github.io/android/) | `quiblo-<version>.apk` | |
| Android TV and Google TV, Android 11+ | [`/android-tv/`](https://quiblo-iptv.github.io/android-tv/) | `quiblo-tv-<version>.apk` | |
| Quiblo Remote, for a phone with Android 12+ | [`/remote/`](https://quiblo-iptv.github.io/remote/) | `quiblo-remote-<version>.apk` | |
| Windows, macOS 12+ and Linux | [`/computers/`](https://quiblo-iptv.github.io/computers/) | `quiblo-desktop-<version>-…`, not in every release | Preview. Tried on one Windows 11 computer |
| LG televisions, webOS TV 5+ (2020) | [`/lg/`](https://quiblo-iptv.github.io/lg/) | `quiblo-webos-<version>.ipk` | Preview. Tried on one set from 2021 |
| Samsung televisions, Tizen 5.5+ (2020) | [`/samsung/`](https://quiblo-iptv.github.io/samsung/) | `quiblo-tizen-<version>-unsigned.wgt` | Preview. Never been on a set |

## What is where

| | |
| :---- | :---- |
| `index.html` | The front page |
| `android/`, `android-tv/`, `remote/`, `computers/`, `lg/`, `samsung/` | One `index.html` each: the page of that screen |
| `assets/styles.css` | All of it. The two ideas behind the design are written at the top |
| `assets/main.js` | Two behaviours: the hero's channel grid, and the scroll reveal. Both optional — the page works with JavaScript off |
| `assets/screens/` | A drawing for each screen: the app's real layouts with the words taken out |
| `assets/quiblo-lockup.svg` | The mark and the name, for the top of those pages |
| `assets/` | The icon and the social card, generated in the wiki repository |

## When something changes

The six pages are written by hand and share one shape: what it is, four facts, what it does, how to
install it, what it leaves out, and the way to the other screens. **A new screen, or a file with
another name, touches five places:** its page, the list at the top and the bottom of the other pages,
the cards on the front page, the table above, and `sitemap.xml`.

Say what a thing was tried on. A preview that nobody has seen running says so on its own page.

## The wiki is a different site

This is the front door. The documentation lives at
[`quiblo-wiki`](https://github.com/quiblo-iptv/quiblo-wiki) and is served from
`/quiblo-wiki/`. **Nothing here changes that URL** — the two sites sit side by side on the same
host and link to each other.

## The brand assets are copies

`assets/quiblo-icon-512.png`, `favicon.ico` and `assets/og-image.png` are generated in the wiki
repository by `tools/brand.mjs` and `tools/og-image.mjs`. They are copied here rather than linked so this page renders
even if the other site is down. **Regenerate them there and copy them across** — editing them
here means the two drift.
