# Host API: live data and shareable state (experimental)

A page can ask the DataLens host page to run a small set of DataLens API methods for it. This is
what turns a static report into a mini-app: filters that re-query a dataset, a table that pages
through a chart's data, a view the user can share by link.

> **Experimental, and off in production.** The host API sits behind a feature flag and is not
> enabled in production installations yet. Where it is off, or where the page was uploaded
> without permissions, every call is rejected. A page that uses it must still open and say
> something sensible when the calls fail.

## How it works

The sandbox does not change: the page still has no network access of its own. Instead it posts a
request to the host with `parent.postMessage`, the host runs the call through the DataLens UI
gateway **as the user who is viewing the page**, and posts the result back.

Consequences worth designing around:

- **Data follows the viewer, not the author.** Dataset and chart permissions, including RLS, are
  the viewer's. Two people opening the same page can see different rows, and a viewer without
  access to the dataset gets an error where the author saw data. Render that error.
- **Nothing is baked in.** The page holds entity ids and field GUIDs, not rows. Inline data only
  when the page must also work without the host API.
- **Calls are asynchronous and can be slow.** A dataset query takes from a fraction of a second
  to tens of seconds. Show a loading state; do not block rendering on the first response.

## Permissions

Where the installation enables the host API and shows pages through its isolated renderer, every
page can save and restore its state (`getState`, `createState`). Reading data takes one more step: the page carries a list of the
datasets and charts it may read, set when its file is uploaded. A dataset or chart that is not on
the list is rejected with `ENTRY_NOT_ALLOWED`. The list is empty by default.

| Method | Works when |
|--------|------------|
| `getDatasetData` | the dataset is on the list; rows are limited to what the viewer can read |
| `getChartData` | the chart is on the list; data is limited to what the viewer can open |
| `getState`, `createState` | always, where the host API is on |

**Who can grant data access.** The list lets the page's code read data as each viewer, which is
the trust an Editor chart needs. So saving a page with a non-empty list requires access to Editor
developer mode (on Yandex Team, membership in the Editor developer group), and view permission on
every listed dataset and chart. Without developer mode the save fails with
`HTML_PAGE_DEVELOPER_MODE_DENIED`. A page that only saves state needs neither.

- **In the UI:** the upload form has a picker for datasets and charts (search by name, or paste
  IDs). Set it before choosing the file: the list changes only together with an upload.
- **Through the API:** pass `allowedEntryIds` to `createHtmlPage` / `updateHtmlPage`, for example
  `"allowedEntryIds": ["<datasetId>"]`. On update, omit it to keep the current list and pass `[]`
  to revoke everything; either way the update must include `content`. Up to 50 entries. Where the
  host API is off, passing `allowedEntryIds` fails with a validation error. The entries are stored
  as links of the page, so they show up among its related objects.

Ask for the objects the page actually uses and nothing more. Give the user the exact list — the
ID and name of every dataset and chart — and say that saving it needs Editor developer mode,
because a page uploaded without its list looks broken rather than unauthorized.

## The message protocol

Each request carries its own `MessagePort`, and the answer comes back on that port:

```js
const { port1, port2 } = new MessageChannel();
port1.onmessage = ({ data }) => { /* { result } or { error: { code, message, status } } */ };
parent.postMessage({ code: 'API_REQUEST', data: { method, args } }, '*', [port2]);
```

A request without a port gets no answer. The host answers only the frame it rendered, and it
paces the page:

- **Data requests** (`getDatasetData`, `getChartData`, and the first `getState` for a link)
  share one queue: 4 run at a time and up to 20 more wait. After a burst of 20 the queue drains
  at 40 requests a minute. A request that finds the queue full is rejected with
  `TOO_MANY_REQUESTS`. One request per widget is fine, one per table cell is not.
- **While the DataLens tab is hidden**, queued requests wait and run when the tab is visible
  again; requests already running finish. Nothing special comes back: each answer arrives later
  on its own port, so the page keeps working without extra code. Do not poll in the background.
- **`createState`** has its own limit: 3 in a row, then one every 3 seconds. It also needs a
  click or key press in the page within the last few seconds, so call it from the handler of a
  "Share" or "Save view" button, before any other `await`. Called from a timer or on load it is
  rejected with `USER_ACTIVATION_REQUIRED`. Some browsers, Safari among them, count a click as
  recent for only about a second.
- **Arguments** may take up to 128 KB as JSON; larger ones are rejected with `INVALID_ARGS`.
- **Every message** to the host, of any `code`, counts toward 20 a second and 300 a minute.
  Messages over that are dropped without an answer, so the bundled client times out.

**Use the bundled client** instead of writing this by hand: inline the contents of
[../assets/dl-host-api.js](../assets/dl-host-api.js) into the page's `<script>`. It pairs each
answer with its request, turns failures into rejected promises with a `code`, and times out when
nothing answers:

```js
const { rows } = await DataLens.getDatasetData({ datasetId, columns: [regionGuid, salesGuid] });
```

### Errors

| `error.code` | Meaning | What the page should do |
|--------------|---------|-------------------------|
| `METHOD_NOT_ALLOWED` | the host API is off in this installation, DataLens is showing the page without its isolated renderer, or the method does not exist | say that live data is unavailable here; do not retry |
| `ENTRY_NOT_ALLOWED` | the dataset or chart is not in the page's list of allowed objects | say which object is missing; do not retry |
| `TOO_MANY_REQUESTS` | the host's queue is full, or `createState` is called too often | wait and retry; send fewer requests |
| `USER_ACTIVATION_REQUIRED` | `createState` did not follow a click or key press in the page | call it from a button's click handler |
| `INVALID_STATE` | the link's state was not saved by this page, or is malformed | ignore it and open the default view |
| `INVALID_ARGS`, `VALIDATION_ERROR` | the arguments do not match the method's schema | fix the call |
| `TIMEOUT` (client-side) | nothing answered: an older DataLens version, a very slow query, or a message the host dropped for exceeding its rate | offer a retry |
| `NOT_FRAMED` (client-side) | the file was opened outside DataLens | show a placeholder or sample data |
| anything else | the DataLens API error, passed through with its own `code` and `message` | show `message` |

Branch on `code`, not on `status`: the host often reports 500 for an error that is really "not
found" or "not supported".

## `getDatasetData`

Queries a dataset the way a chart does: dimensions group, measures aggregate.

```js
const result = await DataLens.getDatasetData({
  datasetId: 'abcd1234efgh5',
  columns: ['region_x1y2', '5f2c9a1e-7b3d-4c8a-9e0f-1a2b3c4d5e6f'], // a dimension and a measure
  filters: [{ guid: 'channel_k9m3', operation: 'in', values: ['Online'] }],
  sort: [{ guid: '5f2c9a1e-7b3d-4c8a-9e0f-1a2b3c4d5e6f', direction: 'desc' }],
  limit: 100,
});
// { schema: [{ name, guid, type }, …], rows: [['North', 68515528.55], ['South', 56873834.15], …] }
```

| Argument | Notes |
|----------|-------|
| `datasetId` | required |
| `workbookId` | optional |
| `columns` | required, at least one; field **GUIDs**, not titles; no duplicates |
| `filters` | `{ guid, operation, values }`. Operations: `in`, `nin`, `between` (exactly two values), `isnull` / `isnotnull` (no `values`), and the single-value ones `eq`, `ne`, `gt`, `lt`, `gte`, `lte`, `contains`, `icontains`, `notcontains`, `noticontains`, `startswith`, `istartswith`, `endswith`, `iendswith`, `leneq`, `lenne`, `lengt`, `lengte`, `lenlt`, `lenlte` |
| `params` | `{ guid, value }` for dataset parameters |
| `sort` | `{ guid, direction: 'asc' \| 'desc' }`; every sorted field must also be in `columns` |
| `limit` | 1–100000, default **100**. Without `sort` the selected rows are not deterministic |
| `offset` | requires a non-empty `sort` |

`rows` are arrays in `schema` order. Values keep the dataset types: dates come as ISO strings,
numbers as numbers.

**Get the GUIDs while generating the page, not at runtime.** There is no host method that lists
a dataset's fields. Read them through whatever DataLens interface is configured (`datalens-sdk`,
MCP, or the HTTP API's dataset read) and put the GUIDs in the page as constants, next to a
human-readable name. A field GUID is stable; its title is not.

Selecting several dimensions with no measure returns their distinct combinations — that is how
to fill a filter's option list. It is not a row count: the request cannot define its own
aggregation, so a count or a sum needs a measure field that already exists in the dataset. When
the dataset has none, ask the user to add one, or read a saved chart with `getChartData`.

## `getChartData`

Returns the data behind a saved chart, with the chart's own settings applied.

```js
const result = await DataLens.getChartData({ chartId: 'wxyz6789abcd0', params: { region: 'North' } });
// { chartType: 'wizard' | 'ql' | 'editor', results: [{ schema: [{ name, … }], rows: [[…], …] }] }
```

- `params` is optional: chart parameters, each a string or an array of strings.
- `results` holds one table per query or block; tables with different schemas come separately.
- Column descriptions differ by chart type: Wizard gives `name`, `type` and sometimes `guid`;
  QL gives `name` and a QL `type`, and may return numbers as strings; Editor gives `name` only.
- Not every visualization is supported. A pivot table, for one, is rejected with the code
  `UNSUPPORTED_CHART_DATA_VISUALIZATION`. Prefer `getDatasetData` when the page needs its own
  grouping or filtering, and `getChartData` when it must show exactly what an existing chart shows.

## State: `createState` and `getState`

State is how a user shares what they clicked together in the page. It works like a dashboard's
state link.

```js
const { hash } = await DataLens.createState({ filters: { region: ['North'] }, tab: 'map' });
```

The host stores the object, puts `?state=<hash>` into the address bar of the DataLens page, and
returns the hash. The link the user copies from the address bar now restores that state.

```js
const { hash, data } = await DataLens.getState(); // { hash: null, data: null } when the link has no state
if (data) applyState(data);
```

- Pass a plain JSON object with `JSON.stringify(data).length <= 1000`. The limit includes keys
  and punctuation and uses JavaScript UTF-16 code units. Larger writes return `INVALID_ARGS`.
- Anyone with page access and the shared link can read the saved object. Store filter values,
  selected IDs, the active tab, or sort order. Fetch rows for the viewer opening the link so
  their source permissions and row-level security apply.
- **Treat restored state as untrusted input.** Anyone who can open the page can save any object
  as its state and send the link to someone else. Check every field's type and allowed values
  before using it, and never insert it as HTML (see *Security notes* below).
- The page cannot read the address bar and cannot pick a hash: `getState` returns the state of
  the link the viewer opened, and nothing else.
- A state is immutable. Each `createState` makes a new one, so call it on an explicit action
  ("Save view", "Share"), not on every change. The host needs a click or key press just before
  the call (see the pacing above), so a timer or start-up code cannot save state.
- Restore once, at start-up, before the first data request, so the first query already uses the
  restored filters.

## A page that degrades well

```js
async function load() {
  setStatus('loading');
  try {
    const saved = await DataLens.getState().catch(() => null);
    if (saved && saved.data) applyState(saved.data);
    render(await DataLens.getDatasetData(buildQuery()));
    setStatus('ready');
  } catch (error) {
    setStatus(error.code === 'METHOD_NOT_ALLOWED' || error.code === 'NOT_FRAMED'
      ? 'Live data is not available here'
      : `Could not load data: ${error.message}`);
  }
}
```

## Security notes for the author

- **Treat all received data as untrusted, and never insert it as HTML.** Dataset rows, chart
  data and restored state can contain text written by other people: a Tracker comment, a form
  answer, a value in a shared table, or a state link built by anyone who can open the page. If
  such text reaches `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write` or an HTML
  template string, it runs as code inside the page, with the page's access to the viewer's data.
  Build elements with `createElement` and set text with `textContent` and attributes with
  `setAttribute`, or escape every value first. For libraries that accept HTML (tooltips, table
  cells, chart labels), pass escaped text or use their plain-text option. This applies to every
  page, including generated ones: when unsure, use `textContent`.
- The page acts with the viewer's access. Request only the data the page shows; do not pull
  whole tables "just in case".
- The existing channels out of the sandbox are unchanged and now carry more weight: `OPEN_URL`
  can put values into a URL, `EXPORT` hands a file to the user. Never place query results into a
  link, and export only what the user asked to download.
- Do not navigate the frame (`location.href = …`, `<meta http-equiv="refresh">`). For a page
  with host API access the host blocks any navigation away from the page's own file, and the
  frame goes blank.
