# iPad Air (3rd generation) — Wikipedia mirror (historical snapshot)

A GitHub Pages mirror of the Wikipedia article
**“iPad Air (3rd generation)”**, rebuilt from the revision that was current
when the supplied snapshot was saved. This is not an official Wikipedia
site; the article text remains © its contributors under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en).

- Original article: https://en.wikipedia.org/wiki/IPad_Air_(3rd_generation)
- Rendered revision used for this mirror: **1382946229**, timestamp
  **2026-10-31T03:39:28Z**
- Snapshot saved: **2026-12-25 01:31:04 Asia/Taipei** (2026-12-24T17:31:04Z)

## Provenance

- Supplied source file: `wikidonate_iPad Air (3rd generation) - Wikipedia (25_12_2026 01：31：04).html`
- SHA-256: `187626784da49ba3ba7aae52fbab6cdb1cad99f743fb9ead6e20f3d0d3d85424`
- Size: 188,585 bytes
- It is a SingleFile save (`url: https://en.wikipedia.org/wiki/IPad_Air_(3rd_generation)`,
  `saved date: Fri Dec 25 2026 01:31:04 GMT+0800 (Taipei Standard Time)`),
  supplied by the user as the historical snapshot to preserve.
- The untouched supplied file is kept in this repository as
  [`source-snapshot.html`](source-snapshot.html) (same SHA-256, verified).

## Recovery route — why `index.html` is a reconstruction

The supplied snapshot was inspected before publishing. It contains the
page title, Wikipedia’s inline styles and the donation banner, but **no
rendered article body**:

- parser-extracted readable text is only the title plus the donation
  banner (1,508 characters); the lead phrases of the article
  (“…is a tablet computer developed and marketed by Apple Inc.…”) occur
  0 times in the file;
- the article sections are transclusion “empty elt” shells
  (`sf-unselected` / `sf-hidden`, 98 / 8 occurrences) whose `data-mw`
  JSON attributes hold wikitext parameters, with no paragraph or heading
  nodes;
- the 7 tables (including the infobox) are empty shells with no text or
  image cells;
- the only 2 `<img>` tags are the donation-banner rating logos, and
  neither has a `src`.

Unhiding those nodes cannot restore text that is not in the file, so
publishing the snapshot verbatim would have shown an empty shell, not
the article. Instead, `index.html` was reconstructed from the rendered
HTML of Wikipedia revision **1382946229** — confirmed via the MediaWiki
API as the revision current at the snapshot time
(2026-12-24T17:31:04Z; no edit to the article occurred between
2026-10-31 and the snapshot, and that revision is still current).
No Wikipedia account was used and nothing was edited on Wikipedia.

## What was localized

- The two MediaWiki stylesheet bundles (`/w/load.php?…&only=styles`)
  are downloaded to `assets/styles-0.css` and `assets/styles-1.css` and
  linked relatively, so the layout works under the `github.io` subpath.
- Article and chrome images (16 distinct URLs from
  `thumb.wikimedia.org` / `upload.wikimedia.org` / Wikipedia static
  files, including the two footer srcset SVGs) are downloaded to `assets/images/` and referenced relatively.
- The external ResourceLoader startup script was omitted (the static
  article content does not need it); remaining inline scripts are the
  original inert stubs. Internal `/wiki/…` links were rewritten to
  absolute `https://en.wikipedia.org/wiki/…` links to the original
  article so they do not 404 under the Pages subpath.

## Known limitations

- Small CSS-referenced UI icons inside the downloaded stylesheet
  bundles (216 `url(...)` references to `en.wikipedia.org/w/load.php`
  icon images) still load remotely from Wikimedia; if they fail, the
  article text, layout and localized article images are unaffected.
- The `og:image` social-preview meta still points to
  `thumb.wikimedia.org` (960px mockup).
- One invisible 1×1 Wikimedia CentralAutoLogin `<noscript>` pixel
  still loads remotely; it has no visible content.
- The donation banner present in the supplied snapshot is not part of
  the reconstructed article page.
- Interactivity that needs MediaWiki JavaScript (search suggestions,
  editing, login, collapsible-section animation) is not functional in
  this static mirror, by design.

## License / attribution

Article text: Wikipedia contributors, CC BY-SA 4.0 —
https://en.wikipedia.org/wiki/IPad_Air_(3rd_generation) and
https://creativecommons.org/licenses/by-sa/4.0/deed.en
Images/style assets retain their own Wikimedia licenses as in the
original page.
