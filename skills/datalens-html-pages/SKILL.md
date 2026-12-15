---
name: datalens-html-pages
description: >-
  Use this skill to build, fix, or publish a standalone HTML page or report in DataLens. DataLens takes
  a whole self-contained HTML document — often an AI-generated report with tables, charts, and
  a CSV/download button — and renders it in a sandboxed, CSP-locked iframe, so normal web code
  silently breaks. Reach for it when generating such a page from scratch, and when one already
  in DataLens misbehaves: images, fonts, scripts, or CDN libraries blocked or throwing
  Content-Security-Policy errors; fetch/XHR/localStorage failing; charts blank; a download or
  Export button doing nothing; an upload rejected as too large or the wrong encoding; or the
  page needing to match the user's DataLens theme (light/dark) and language (ru/en); embedding
  a Yandex map; or loading live dataset data and keeping a shareable state link. Also
  covers which CDNs and hosts are allowed and making the page fully self-contained. Not for
  DataLens chart cells or HTML-markup table columns.
license: Apache-2.0
metadata:
  domain: datalens
---

# DataLens HTML pages

Write a complete, self-contained `<!DOCTYPE html>` document. DataLens runs its scripts in a
sandboxed iframe with an opaque origin. Keep working state in memory. Inline your own CSS and
JavaScript, and use only the allowed resources below. DataLens supplies the
[content security policy and sandbox](references/csp-and-sandbox.md).

Use `parent.postMessage` for downloads, opening links and, where enabled, live queries and
shared state. The message limits in this skill and its references are approximate.

Browsers without the User Activation API cannot open report links through the host,
export files or save a shared selection. Reading state and querying datasets still work
where the host API is available.

## Authoring rules

**Choose how the report gets its data.**

- **Static snapshot.** Embed the requested data when everyone who can open the page may see
  the same figures. Before embedding protected data, explain that anyone with the HTML
  can read every embedded row. Dataset permissions and row-level security (RLS) apply
  when the author queries the data and cannot restrict access to copies in the file.
  When writing JSON into an inline script, escape every `<` during generation with
  `JSON.stringify(rows).replaceAll('<', '\\u003c')`. This keeps text in a row from
  closing the script element.
- **Live report.** Use the host API when figures must refresh or each viewer's permissions
  must apply. If live queries are unavailable, explain the limitation and show a visible
  message in the report. Do not offer or display substitute figures or silently switch to
  a snapshot.

**Allowed external resources** (everything else is blocked by the CSP):

| Resource | Allowed from |
|----------|--------------|
| Scripts | `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `cdn.tailwindcss.com`, `yastatic.net`, Yandex Maps (`api-maps.yandex.ru`, `*.api-maps.yandex.ru`, `*.maps.yandex.net`, `suggest-maps.yandex.ru`) (+ inline) |
| Styles | the CDNs above **+** `fonts.googleapis.com`, `blob:` (+ inline) |
| Fonts | `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `fonts.gstatic.com`, `data:` |
| Images | `yastatic.net`, the Yandex Maps hosts, `data:`, `blob:` |
| Media | `data:`, `blob:` only |
| Network (`connect-src`) | the Yandex Maps hosts only — for the Maps API itself, not for your data |

Load Google Fonts the standard way (`<link>` CSS from `fonts.googleapis.com`, font files from
`fonts.gstatic.com`). Mirror off-allowlist libraries (unpkg, plot.ly, d3js.org, jQuery) through
jsdelivr/cdnjs. For pages that read linked datasets, pin external JavaScript to an
exact version and use a verified Subresource Integrity hash with `crossorigin="anonymous"`.
That script runs with the page's access to the viewer's data.

**Yandex Maps JS API 2.1** works out of the box: load it from `api-maps.yandex.ru` (with the
user's API key when they have one) and render into a fixed-height container. Scripts, tiles and
the API's own requests are allowed. Use **2.1, not v3** — v3 refuses to load without a key and
needs workers the sandbox blocks. The Maps exception does not allow fetching report data.

```html
<script src="https://api-maps.yandex.ru/2.1/?apikey=YOUR_KEY&lang=ru_RU"></script>
<div id="map" style="height: 400px"></div>
<script>ymaps.ready(() => new ymaps.Map('map', {center: [55.76, 37.64], zoom: 10}));</script>
```

**Blocked — do not use** (they throw or silently fail):

- **Storage:** `localStorage`, `sessionStorage`, `indexedDB`, `document.cookie`, Cache API →
  keep all state in memory.
- **Network:** `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon` to anything
  except the Yandex Maps hosts.
- **Frames/objects/forms:** nested `<iframe>`, `<object>`, `<embed>`, `<form>` submission,
  `<base>`.
- **Workers, popups, dialogs, downloads, camera/geolocation/fullscreen**, navigating the parent
  frame, and ordinary **link navigation** — an `<a href>` won't open on its own; route clicks
  through `OPEN_URL` (see *Opening links* below).

**Theme & language** — read them from the query string:

```js
const theme = new URLSearchParams(location.search).get('theme'); // 'light' | 'dark' | 'system'
const lang  = new URLSearchParams(location.search).get('lang');  // 'ru' | 'en'
```

When designing and generating HTML, try to create a page that supports available themes, languages
and also adaptive: some users will view them via mobile web version of the DataLens.

**Exporting a file** — the host checks the MIME type and size (about 20 MB), sanitizes the
filename and asks for confirmation. Send `EXPORT` directly from the download button's click
handler. If a query is needed, finish it before enabling the button. The host accepts about
one export every 10 seconds and sends no reply when it ignores one.

```js
exportButton.addEventListener('click', () => {
  const data = { name: 'report.csv', mime: 'text/csv', data: csvString };
  parent.postMessage({ code: 'EXPORT', data }, '*');
});
```

**Opening links** — send `OPEN_URL` for HTTPS links directly from the click handler. The
host may ask for confirmation and ignores new requests while a dialog is open. Install
the listener only when framed so links also work in a local preview.

```js
if (window.parent !== window) {
  document.addEventListener('click', (e) => {
    const a = e.target.closest('a[href]');
    if (!a) return;
    const href = a.getAttribute('href');
    if (!href || href.startsWith('#')) return; // in-page anchors scroll normally — leave them
    e.preventDefault();
    parent.postMessage({ code: 'OPEN_URL', data: { url: a.href } }, '*');
  });
}
```

**Live data and state (experimental)**

Read [the host API guide](references/host-api.md) for availability checks, examples and
error handling. Inline [assets/dl-host-api.js](assets/dl-host-api.js) into the report.

- Look up field GUIDs before generating the page. Tell the user which datasets to allow
  by name and ID. When publishing, pass those IDs as `allowedEntryIds`. Saving a nonempty
  list requires Editor developer access and view permission on every listed dataset.
- Restore and validate `getState()` on startup. Query `getDatasetData` with the restored
  filters so each viewer's permissions apply. Clear results on access denial and explain
  whether the page is missing a dataset or the viewer lacks access.
- Call `DataLens.createState` directly from the Share button before any other `await`.
  Disable the button until the call settles. Share filters and selections only.
- Treat rows and restored state as untrusted. Render text with `textContent` and keep
  these values out of HTML strings, event handlers and URLs.

**Encoding & size** (enforced at upload):

- Valid **UTF-8**; declare `<meta charset="utf-8">` within the **first 1024 bytes**. The server
  detects mojibake but never repairs it.
- **Do not wrap the document in markdown code fences** (```` ```html ````) — they prematurely close
  `<head>`.
- Page size **up to ~10 MB**, ideally keep below ~5 MB.

See [references/authoring-constraints.md](references/authoring-constraints.md) for the exhaustive
lists, and [assets/report.template.html](assets/report.template.html) for a compliant starting
point.

**Design** — before building a dashboard or report page, ask the user whether they want it styled
per the DataLens design principles (unless they already said so). **If you cannot ask** — a
non-interactive run with no way to get an answer — default to **not** applying them: style the page
plainly and say in your output that the design principles were skipped. If they agree, follow
[references/design-principles.md](references/design-principles.md) — layout grid, chart-type
selection, colors, number formatting, and theming. It relies on the DataLens design tokens in
[assets/dl-theme-tokens.css](assets/dl-theme-tokens.css) and base dashboard styles in
[assets/dl-dashboard.css](assets/dl-dashboard.css) — inline both files' contents into the page's
`<style>` (the page must be self-contained) and set `g-root g-root_theme_light|dark` on the root
element per the `theme` query param. If the user declines, skip these three files and style the
page however they ask; the sandbox and CSP rules above still apply.

## Validate before you upload

Check for common CSP and sandbox violations. A clean run cannot verify runtime behavior.

```bash
python scripts/validate_page.py report.html          # errors + warnings
python scripts/validate_page.py --strict report.html # warnings fail too (CI mode)
cat report.html | python scripts/validate_page.py -   # from stdin
```

It flags off-allowlist resource hosts, blocked APIs (storage/fetch/workers/…), blocked tags,
missing charset, mojibake, wrapping code fences, and oversize pages. Run
`python scripts/validate_page.py --self-test` to check the linter itself.

## Serve & publish

To upload or publish a page and return its permanent link, follow
[references/publication.md](references/publication.md).

Keep viewer data out of URLs, shared state and external requests. Export only what the
viewer asked to download. See [serving and isolation](references/csp-and-sandbox.md#serving)
for the differences between the renderer and a legacy preview.

## Common pitfalls → fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Library never loads / CSP error in console | script/style host off the allowlist | serve it from jsdelivr / cdnjs / tailwind / yastatic |
| Data never appears | code calls `fetch`/XHR | query the host for per-viewer data or inline a snapshot safe for the whole audience |
| Host API call rejected with `METHOD_NOT_ALLOWED` | the API is unavailable for this method or page revision | show a live-data unavailable message |
| Host API call rejected with `ENTRY_NOT_ALLOWED` | the dataset is not in the page's list of allowed datasets | upload the file again with the dataset added to the list |
| Saving fails with `HTML_PAGE_DEVELOPER_MODE_DENIED` | only people with Editor developer mode can give a page access to data | ask someone with that access to upload it, or remove the datasets from the list |
| Host API call never resolves | the request carried no `MessagePort`, or the page was opened outside DataLens | use `assets/dl-host-api.js`, which times out and rejects |
| Shared link opens the default view | state saved but never restored | call `getState()` at start-up and apply `data` before the first query |
| "localStorage is not available" / throws | storage API in sandbox | keep state in memory |
| Fonts don't render | font host off-allowlist | Google Fonts (`fonts.googleapis.com` CSS + `fonts.gstatic.com` files) or jsdelivr/cdnjs |
| Image is blank | `http://` or off-allowlist host | use `yastatic.net`, `data:`, or `blob:` |
| Yandex map is blank | Maps v3 used, API loaded from a mirror, or the container has no height | use JS API 2.1 from `api-maps.yandex.ru` and give the container an explicit height |
| Download button does nothing | download APIs blocked | post `{code:'EXPORT', data:{name,mime,data}}` to the parent |
| Clicking a link does nothing | links don't navigate in the sandbox | intercept the click and post `{code:'OPEN_URL', data:{url}}` |
| Page renders as plain text / broken head | wrapping markdown code fences | remove the ``` fences |
| Upload rejected | > 10 MB or invalid UTF-8 | shrink assets; ensure UTF-8 + early `<meta charset>` |
