# CSP, sandbox & serving model

## Iframe and origin isolation

The report runs with `sandbox="allow-scripts"` and an opaque origin. It cannot access the
DataLens DOM, cookies or storage. The isolated renderer has an outer frame on a separate
origin. Only that trusted shell gets `allow-same-origin`. It forwards messages between
the host and the sandboxed report.

## Content security policy

DataLens applies the policy. The following legacy meta tag illustrates the resource
restrictions that also apply to reports in the isolated renderer.

The Maps hosts are `api-maps.yandex.ru`, `*.api-maps.yandex.ru`, `*.maps.yandex.net` and
`suggest-maps.yandex.ru` — referred to below as "the four Yandex Maps hosts".

```html
<!DOCTYPE html>
<meta charset="utf-8">
<meta http-equiv="Content-Security-Policy" content="
  default-src 'none';
  script-src https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://cdn.tailwindcss.com https://yastatic.net https://api-maps.yandex.ru https://*.api-maps.yandex.ru https://*.maps.yandex.net https://suggest-maps.yandex.ru 'unsafe-inline' 'unsafe-eval';
  style-src  https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://cdn.tailwindcss.com https://yastatic.net https://fonts.googleapis.com 'unsafe-inline' blob:;
  img-src    https://yastatic.net https://api-maps.yandex.ru https://*.api-maps.yandex.ru https://*.maps.yandex.net https://suggest-maps.yandex.ru https://yandex.ru/clck/ data: blob:;
  font-src   https://cdn.jsdelivr.net https://cdnjs.cloudflare.com https://fonts.gstatic.com data:;
  media-src  data: blob:;
  connect-src https://api-maps.yandex.ru https://*.api-maps.yandex.ru https://*.maps.yandex.net https://suggest-maps.yandex.ru;
  form-action 'none'; frame-src 'none'; object-src 'none'; worker-src 'none'; base-uri 'none'">
```

Notes / rationale:

- **`default-src 'none'`** — everything is denied unless a specific directive re-allows it.
- **Inline is allowed** (`'unsafe-inline'`, `'unsafe-eval'` for scripts) — inline your own CSS/JS
  freely; the isolation comes from the sandbox, not from blocking inline code.
- **Google Fonts is split on purpose:** CSS from `fonts.googleapis.com` (in `style-src`), font
  files from `fonts.gstatic.com` (in `font-src`).
- **KaTeX / MathJax** `woff2` files come from jsdelivr/cdnjs — that is why those hosts are in
  `font-src`.
- **`connect-src`** lists only the Yandex Maps hosts, so the JS API can fetch its config and
  vector tiles. For everything else `fetch`/XHR/WebSocket/EventSource/`sendBeacon` still fail —
  use the host API for per-viewer data. Inline only data safe for all page readers.
- **`worker-src 'none'`** is explicit so it can't fall back to `script-src`.
- **Yandex Maps JS API 2.1** (`api-maps.yandex.ru`, `*.api-maps.yandex.ru`, `*.maps.yandex.net`,
  `suggest-maps.yandex.ru` for the search control's suggestions) is allowed in `script-src`,
  `img-src` (tiles, icons) and `connect-src`. `style-src` carries `blob:` because the Maps API
  injects its own stylesheets as blob URLs. `yandex.ru/clck/` in
  `img-src` is the API's usage beacon; you never reference it yourself. Maps v3 is **not**
  supported: it needs an API key to load at all and its vector renderer wants workers.
- `img-src` is `yastatic.net` + the maps hosts + `data:` + `blob:`; `media-src` is `data:`/`blob:`
  only.

### Resource allowlist (what the linter checks)

| Directive | Hosts / schemes |
|-----------|-----------------|
| `script-src` | `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `cdn.tailwindcss.com`, `yastatic.net`, the four Yandex Maps hosts, inline |
| `style-src` | `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `cdn.tailwindcss.com`, `yastatic.net`, `fonts.googleapis.com`, `blob:`, inline |
| `font-src` | `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `fonts.gstatic.com`, `data:` |
| `img-src` | `yastatic.net`, the four Yandex Maps hosts, `data:`, `blob:` (the policy also lists `yandex.ru/clck/` for the Maps API's own beacon — the linter does not allow it, never reference it) |
| `media-src` | `data:`, `blob:` |
| `connect-src` | the four Yandex Maps hosts (Maps API internals only) |
| `form-action`, `frame-src`, `object-src`, `worker-src`, `base-uri` | `'none'` |

## Serving

Upload a complete UTF-8 document as the `content` string. After checking access, DataLens
displays the report in one of two ways.

- **Isolated renderer.** The UI fetches an authenticated preview and sends the HTML as a
  `Blob` to the renderer. The renderer serves the content frame with CSP response headers.
  New uploads in this mode are stored as binary attachments without an injected policy.
  The renderer also handles earlier uploads. Only the current page in this mode can use
  the experimental host API.
- **Legacy preview.** The iframe loads a short-lived signed URL. The stored HTML includes a
  policy injected at upload. Opening that URL at the top level loses the iframe sandbox.

Read `theme` and `lang` from the report URL in either mode. Share the permanent DataLens
page link and keep temporary preview URLs private.

## Parent-message protocol

`parent.postMessage` is the **only** sanctioned channel to the host (it is not blocked by the
linter). The host verifies `event.source === iframe.contentWindow` and dispatches on the message
`code`.

**Export a file** — downloads are blocked in the sandbox, so hand the bytes to the host, which
applies a MIME allowlist and a 20 MB cap, sanitizes the filename, and asks the user to confirm
the download. Send it from a click handler; see [authoring-constraints.md](authoring-constraints.md):

```js
parent.postMessage({ code: 'EXPORT', data: { name, mime, data } }, '*');
```

**Open a URL** — ask the host to open a link from the sandbox:

```js
parent.postMessage({ code: 'OPEN_URL', data: { url } }, '*');
```

Use the framed-only delegated listener in
[authoring-constraints.md](authoring-constraints.md), which leaves in-page anchors alone.

**Call the host API** (experimental) — the only way a page gets live data. The page posts a
request, the host checks the method and any requested dataset against the page's
settings, paces the page's requests, runs the call through the
DataLens UI gateway as the viewer, and answers on the `MessagePort` sent with the request:

```js
const { port1, port2 } = new MessageChannel();
port1.onmessage = ({ data }) => { /* { result } or { error } */ };
parent.postMessage({ code: 'API_REQUEST', data: { method, args } }, '*', [port2]);
```

The CSP is untouched: `connect-src` still blocks the page's own requests, and the host exposes
`getDatasetData`, `getState` and `createState`. See [host-api.md](host-api.md).

### What the host API changes in the threat model

Without it a page holds only what its author put in the file. With it a page holds the
**viewer's** data, and the author is not necessarily the viewer. The isolation above stops the
page from reaching the host's cookies or calling arbitrary endpoints; it does not by itself stop
a page from moving data it legitimately received to somewhere else. The channels to keep in mind:

- `OPEN_URL` can include data in a URL. Trusted destinations open directly and other
  destinations require confirmation.
- `EXPORT` sends a file to the viewer for download after confirmation.
- `createState` saves a selection that anyone with page access and its link can read.
- The renderer shell restricts its frame to the renderer's content URL. Legacy frames
  can navigate themselves. Never navigate a report or send viewer data in a URL.
- Allowed resources such as CDN scripts and map requests can also transmit data.

Send links, exports and saves directly from user actions. The host checks transient
activation of the DataLens window. Interactions with the host UI count too, so activation
cannot establish which button was clicked. Without the User Activation API the host
ignores links and exports and rejects state saves with `USER_ACTIVATION_REQUIRED`.
