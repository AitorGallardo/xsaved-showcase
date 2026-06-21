<div align="center">
  <img src="assets/icon.png" alt="XSaved" width="116" style="border-radius: 26px;" />

  # XSaved

  The bookmark manager X never built — a browser extension that turns thousands of X (Twitter) bookmarks into a searchable, organized library that lives in your browser.

  [![Live](https://img.shields.io/badge/Live-xsaved.com-000000?style=for-the-badge)](https://xsaved.com)
  [![Chrome Web Store](https://img.shields.io/badge/Chrome%20Web%20Store-Available-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/xsaved/nefnhjnjkpimffifpbpdogjoglpjihdn)

  <br/>

  <img src="assets/hero-showcase.png" alt="XSaved — manage and organize your X bookmarks" width="900" />
</div>

<br/>

> This repository is a public overview of XSaved — what it does, how it's designed, and a few of the problems worth writing about. The source code is private.

## Overview

X bookmarks are where good tweets go to disappear. The native page is a flat, endless list: no search, no organization, no export, and no protection if the original tweet is deleted. Save a few dozen a week and almost all of them are gone within a month.

XSaved replaces that with a real personal library — and it runs in the browser, so your bookmarks stay on your machine rather than in someone else's database.

|  | Native X bookmarks | XSaved |
|---|---|---|
| Search | None | Full-text, by author, tag, and topic |
| Organization | Flat list | Auto-grouped topics, tags, folders |
| Export | None | One click |
| Survives deleted tweets | No | Yes — kept locally |
| Where your data lives | X's servers | Your browser |

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshot-library.png" alt="Bookmark library" />
      <p align="center"><sub>Your library, organized — every saved tweet, grouped automatically.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshot-search.png" alt="Search and filters" />
      <p align="center"><sub>Find anything in seconds — search and filter across the whole library.</sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <img src="assets/screenshot-notes.png" alt="Notes on bookmarks" />
      <p align="center"><sub>Your own notes, kept right where you left them.</sub></p>
    </td>
  </tr>
</table>

## Worth writing about

A couple of problems that took real work to get right.

### Instant search over a large library, entirely in the browser

Browser storage isn't built for fast free-text search — treat it like a database and it crawls. XSaved gets there anyway, with a query pipeline built around carefully chosen indexes and a layered cache that reuses work between keystrokes. The payoff is search that feels instant across tens of thousands of bookmarks, with no server round-trip.

### Organizing private bookmarks without sending them anywhere

Bookmarks are personal, and many people won't hand their full history to a third party. So the organizing — grouping similar bookmarks and naming the groups — happens on your own machine by default, with the heavier work kept off the main thread so the interface never stalls.

### Staying alive on top of a site that changes constantly

X reshapes its front end all the time. XSaved is built to capture your bookmarks at a layer that doesn't depend on the page's exact markup, so it keeps working through cosmetic changes that would break a scraper.

## How it fits together

Most of XSaved runs in your browser; a small backend exists only for accounts and the optional premium features — never as the home for your bookmarks.

```mermaid
flowchart LR
    subgraph Browser["In your browser"]
        Capture["Capture"]
        Library["Local library"]
        Search["Search"]
        Organize["On-device organization"]
    end
    Backend["Small backend<br/>(accounts · premium)"]

    Capture --> Library
    Library --> Search
    Library --> Organize --> Library
    Library <-->|optional sync| Backend
```

More detail — kept high-level on purpose — lives in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Now on iPhone & Mac

XSaved started as a browser extension and grew into a small family of native apps over one shared backend. Two are now in TestFlight beta and under active development:

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AitorGallardo/xsaved-ios-showcase"><img src="assets/ios-preview.webp" alt="XSaved for iOS" /></a>
      <br/>
      <a href="https://github.com/AitorGallardo/xsaved-ios-showcase"><b>XSaved for iOS</b></a>
      <br/>
      <sub>A native iPhone library — read and save your bookmarks on the go.</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <a href="https://github.com/AitorGallardo/xsaved-mac-showcase"><img src="assets/mac-preview.webp" alt="XSaved for Mac" /></a>
      <br/>
      <a href="https://github.com/AitorGallardo/xsaved-mac-showcase"><b>XSaved for Mac</b></a>
      <br/>
      <sub>A desktop library — and the engine that keeps every device in sync.</sub>
    </td>
  </tr>
</table>

## More

- [docs/PRODUCT.md](docs/PRODUCT.md) — what it is, who it's for, and the thinking behind it
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — how it's put together, at a high level
- [docs/ROADMAP.md](docs/ROADMAP.md) — what's shipped and what's next

---

<div align="center">
  <sub><a href="https://xsaved.com">xsaved.com</a> · <a href="https://github.com/AitorGallardo/xsaved-ios-showcase">iPhone app</a> · <a href="https://github.com/AitorGallardo/xsaved-mac-showcase">Mac app</a></sub>
  <br/>
  <sub>Documentation only — the product source is private.</sub>
</div>
