# Architecture

A high-level look at how XSaved is put together. It stays general by design — the goal is to explain the shape, not hand over the blueprint.

## The shape

```mermaid
flowchart LR
    subgraph Browser["In your browser"]
        Capture["Capture"]
        Library["Local library"]
        Search["Search"]
        Organize["On-device organization"]
        UI["Interface<br/>(library · search)"]
    end
    Backend["Small backend<br/>(accounts · premium)"]

    Capture --> Library
    Library --> Search --> UI
    Library --> Organize --> Library
    UI --> Library
    Library <-->|optional sync| Backend
```

Almost everything happens in the browser. A small backend handles only sign-in and the optional premium features — it's never the home for your bookmarks.

Four parts:

- **Capture** — collecting your bookmarks reliably, without depending on the exact shape of the page.
- **A local library** — your bookmarks stored on your own machine, indexed for fast search.
- **Search and organization** — both run on-device, so nothing private has to leave the browser.
- **A thin backend** — accounts, billing, and the heavier premium work, kept deliberately small.

## A few decisions worth noting

**Capture that survives change.** X reshapes its front end constantly. XSaved captures bookmarks at a layer that doesn't depend on the page's exact markup, so cosmetic changes that would break a scraper don't break it.

**Fast search where it's not supposed to be possible.** Browser storage is slow for free-text search if you treat it like a database. XSaved leans on carefully chosen indexes and a layered cache that reuses work between keystrokes, so search feels instant across a large library — with no network round-trip.

**Organizing without uploading.** Grouping similar bookmarks and naming the groups happens on your machine by default, with the demanding work kept off the main thread so the interface stays responsive. The optional premium tier adds nicer group names; the genuinely useful part stays free and local.

**A small backend on purpose.** Its role is narrow — sign-in, billing, and the optional premium features — so it's cheap to run and there's no large store of user data to protect.

## Honest notes

- The search layer would have benefited from a benchmark suite earlier — some regressions were felt before they were caught.
- A few responsibilities accumulated in one place that would read more cleanly as separate modules with explicit boundaries.
