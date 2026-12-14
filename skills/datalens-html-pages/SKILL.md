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

DataLens serves standalone HTML pages — whole documents, usually AI-generated reports — by
storing them in a private bucket and rendering them in a **locked-down sandboxed iframe** from a
**short-TTL presigned URL**, with a **Content-Security-Policy injected as a `<meta>` tag at
upload**. You author a complete `<!DOCTYPE html>` page; scripts run, but only from an allowlist of
CDNs, and most browser APIs are blocked.

> **Not this skill:** HTML *inside a chart* — markup functions, HTML-markup table cells,
> `ChartEditor.generateHtml`. That is a different feature with a strict tag/attribute allowlist
> and **no scripts at all**. This skill is only for standalone HTML *pages*.

## The runtime in one picture

- **Sandboxed iframe:** `sandbox="allow-scripts"`, `allow=""`, `referrerpolicy="no-referrer"`, and
  crucially **no `allow-same-origin`** — the page runs in an opaque origin (parent also sends
  `Cross-Origin-Opener-Policy: same-origin`). Same-origin isolation depends on this; never assume
  same-origin access.
- **Injected CSP** (you do **not** write it — the platform prepends it, idempotently):
  `default-src 'none'` with a small allowlist for `script`/`style`/`font`/`img`/`media`,
  `connect-src` opened only to the Yandex Maps hosts, and `form-action`, `frame-src`,
  `object-src`, `worker-src`, `base-uri` all `'none'`.
  Full policy in [references/csp-and-sandbox.md](references/csp-and-sandbox.md).
- **Served** from a presigned GET that expires in **10–30 seconds**, after a server-side
  permission check. Theme/language ride along as signed query params.

The net effect: **make the page fully self-contained.** Inline your own CSS/JS (the CSP allows
`'unsafe-inline'`/`'unsafe-eval'`), pull libraries only from allowlisted CDNs, and never rely on
network or storage. The parent page is reachable only through the `postMessage` protocol below:
file export, opening links, and, where enabled, the experimental host API for live data.
The `postMessage` rate limits in this skill and its references are approximate.

## Authoring rules

**Choose how the report gets its data.**

- **Static snapshot.** Embed the requested data when everyone who can open the page may see
  the same figures. Before embedding data from a dataset with row-level security (RLS), tell
  the user that RLS applies when the author queries the dataset. Anyone with the HTML can
  read every embedded row, even if their own dataset permissions would hide it.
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

**Exporting a file** — the download APIs are blocked; hand data to the host instead. The host
verifies `event.source`, applies a MIME allowlist and a 20 MB cap, sanitizes the filename, and
asks the user to confirm the download. Post the message from a button's click handler: the host
ignores an `EXPORT` that does not follow a click or key press in the page, and accepts one every
10 seconds. The page gets no reply when an export is ignored, so build the file from data it
already holds and post at once: some browsers, Safari among them, count a click as recent for
only about a second. If the file needs a slow query, run it first and offer the download after:

```js
parent.postMessage({ code: 'EXPORT', data: { name: 'report.csv', mime: 'text/csv', data: csvString } }, '*');
```

**Opening links** — an ordinary `<a href>` does **not** navigate inside the sandbox (opaque
origin; even `target="_blank"` only reaches `about:blank`). To open a URL, ask the host: intercept
the click, `preventDefault()`, and post `OPEN_URL`. Post it from the click itself: the host
ignores an `OPEN_URL` that does not follow a click or key press in the page, and one sent while
its confirmation dialog is open. One delegated listener covers every link —
**gate it on being framed** so the file still works opened top-level or previewed locally.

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

**Live data and state (experimental)** — a page can ask the host to query a dataset or save
its state behind a shareable link. The host runs each call as the **viewer**, so the data
respects their permissions, and only for the datasets the page was granted at upload.
Check [host availability](references/host-api.md#availability) on the target installation.

Inline [assets/dl-host-api.js](assets/dl-host-api.js). Restore the selection on load and
save it from the Share button before awaiting anything else in that handler.

```js
async function load() {
  const { data } = await DataLens.getState();
  yearSelect.value = String([2024, 2025].includes(data?.year) ? data.year : 2025);
  const { rows } = await DataLens.getDatasetData({
    datasetId, columns: [regionGuid, salesGuid],
    filters: [{ guid: yearGuid, operation: 'eq', values: [Number(yearSelect.value)] }],
  });
  renderRows(rows);
}
shareButton.addEventListener('click', async () => {
  try {
    await DataLens.createState({ year: Number(yearSelect.value) });
    setStatus('Copy the updated address to share this view.');
  } catch (error) {
    showError(error);
  }
});
load().catch(showError);
```

- **Show errors visibly.** Clear results on access denial. A missing dataset in the page's
  list and a viewer without dataset permissions require different fixes.
- **Tell the user what to allow** when uploading: every dataset the page reads, by ID and
  name. Saving that list requires access to Editor developer mode. When you publish yourself,
  pass the IDs as `allowedEntryIds`.
- **Look up field GUIDs before writing the page**; no host method lists a dataset's fields.
- **Treat every value the page receives as untrusted text.** Rows and restored state can hold text
  written by other people, and a state link can be built by anyone. Never pass such values to
  `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write` or an HTML template string:
  set text with `textContent`, or escape it first. Check the shape of restored state before
  applying it.

Save filters and selections in shared state. When someone opens the link, restore those choices
and query the data with that viewer's permissions.

Arguments, result shapes, errors and the raw message format are in
[references/host-api.md](references/host-api.md) — read it before using any of these methods.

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

Lint the page against the exact CSP allowlist and sandbox constraints — a clean run means nothing
will be blocked or stripped at render:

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

Serving is server-side; know the shape so you author correctly:

- **Presigned GET, 10–30 s TTL**, minted only after a permission check (no TOCTOU gap). Don't
  build flows that assume a long-lived URL.
- Object stored with `Content-Type: text/html; charset=utf-8`, `Content-Disposition: inline`,
  `Cache-Control: no-store`. Upload is server-side JSON-RPC (no presigned PUTs — the server owns
  CSP injection and metadata).
- The iframe carries the sandbox above; the parent sends `COOP: same-origin`.

**Accepted risks to design around** (details in
[references/csp-and-sandbox.md](references/csp-and-sandbox.md)): a URL opened top-level (within its
TTL) loses the iframe sandbox but keeps the injected CSP; a page can self-navigate via
`<meta http-equiv="refresh">`; allowlisted CDNs are not SRI-pinned. The frame is isolated from
the host's origin, but the page's author controls everything in it, so **do not put viewer data,
parameters, or live LLM output that must stay private into the file** — it is a report, not a
trusted app surface. A page granted the host API does receive the viewer's data at runtime:
keep that data on the page. Do not copy it into `OPEN_URL` links, export only what the user
asked to download, and never navigate the frame elsewhere (the host blocks that for such pages).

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
