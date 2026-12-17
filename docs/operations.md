# Operations and Queries

An **operation** is one API call, described once for the whole app: its URL, its
inputs, its result and how it pages. A **query** is a variable that holds the live
result of an operation, with its loading and error status. A collection pointed at a
query shows loading, empty and error states, refreshes and loads more by itself.

> Since 0.7.26 on iOS and the web renderer. Android: planned. An older engine ignores
> `operations` and `query` (the variable stays empty) and skips the actions on this page.

Use [`request`](actions.md#request) for a one-off call written where it is used. Use an
operation when more than one place makes the call, when a list pages, or when a screen
shows the call's status.

## Defining operations

Operations are a map under `app.operations` in `app.json`.

```json
{
  "app": {
    "variables": { "apiBase": { "type": "string", "initialValue": "https://api.example.com/v1" } },
    "operations": {
      "listMembers": {
        "method": "POST",
        "url": "{{apiBase}}/members/list",
        "body": { "team": "{{params.team}}", "limit": "{{page.size}}", "cursor": "{{page.cursor}}" },
        "result": "{{response.body.items}}",
        "paging": { "size": 20, "next": "{{response.body.cursor}}" },
        "itemId": "id"
      },
      "setMemberMuted": {
        "method": "POST",
        "url": "{{apiBase}}/members/mute",
        "body": { "id": "{{params.id}}", "muted": "{{params.muted}}" }
      }
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `method` | string | `"GET"` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `url` | string/expression | | Absolute `https://` or `http://` URL |
| `headers` | object | | Header names and values. Values accept expressions |
| `body` | any | | JSON body. Expressions resolve at any depth. Not sent with `GET` |
| `result` | expression | `"{{response.body}}"` | The part of the response that is the result. For a paged operation: the array of one page |
| `paging` | object | | Makes the operation paged, see [Paging](#paging) |
| `itemId` | string | `"id"` | Key that identifies an item of an array result. An item already in the list is not added again by a later page |
| `session` | string | | `"none"`: runs while the session is closed (sign-in), see [account change](host-integration.md#account-change). Since 0.7.27 |

Expressions in an operation read these names and the app's variables, never a screen's
variables, so a call means the same wherever it is used:

| Name | Description |
|------|-------------|
| `params` | The inputs given by the query or the `runOperation` action |
| `page` | Paged operations: `page.cursor` (`null` for the first page), `page.size`, `page.index` (0-based) |
| `response` | In `result` and `paging.next`: `{ status, body, headers }`, as for [`request`](actions.md#request) |

Every call goes through the host's
[`prepareRequest`](host-integration.md#http-requests-from-the-dsl) hook, with the same
timeout, success and error rules as `request`. The host adds credentials there.

### Paging

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `size` | number | `20` | Value of `page.size` |
| `next` | expression | | The cursor of the next page, read from a page's response. `null`, missing or an empty string: that was the last page |

## Queries

A variable with `query` runs an operation and holds its result.

```json
{
  "variables": {
    "team": { "type": "string" },
    "members": {
      "type": "object",
      "query": { "operation": "listMembers", "params": { "team": "{{team}}" } }
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `operation` | string | | Name of the operation |
| `params` | object | | Inputs. Values accept expressions over the variable's scope |
| `load` | string | `"auto"` | `"auto"`: load when the screen is created, and again when a param changes. `"manual"`: load only on [`reloadQuery`](#reloadquery) |
| `debounce` | number | | Seconds a change of `params` waits before the load (at most 10). Since 0.7.27 |
| `onSuccess` | Action / Action[] | | Since 0.7.27. Runs after an answer is in the variable. See [query callbacks](#query-callbacks) |
| `onError` | Action / Action[] | | Since 0.7.27. Runs after a failed load, refresh or page, with the error in the variable |

The variable's value is an object:

| Field | Type | Description |
|-------|------|-------------|
| `data` | any | The result; for a paged operation the items of all loaded pages. `null` until the first success |
| `status` | string | `"idle"` (manual, not run yet), `"loading"`, `"loaded"` or `"failed"`. Describes the first page only |
| `isLoading` | boolean | The first page is loading and there is no data to show |
| `isRefreshing` | boolean | A reload is running while `data` still shows the previous result |
| `isLoadingMore` | boolean | A later page is loading |
| `hasMore` | boolean | The last page gave a cursor |
| `error` | object | `{ status, body }` of the last failure, else `null` |
| `pages` | array | A paged operation only (since 0.7.27): the loaded pages in the order they came, `[{ "items": […], "index": 0, "isLast": false }]`; `[]` while there is no data. See [pages](#pages) |

- **Changed params** start over: `data` becomes `null` and the first page loads. An
  answer to the old params that arrives later is dropped.
- **`debounce`** (a search field's text as a param): a change waits that long, and each
  change in the wait starts it again, so the last one counts and one call is made. The
  variable does not change while it waits: `data` and `status` stay as they were, and
  `isLoading` starts with the call. Back to the params already loaded before the wait ends,
  nothing is loaded. The first load and [`reloadQuery`](#reloadquery) do not wait; a
  `reloadQuery` cancels a waiting change. Engines up to 0.7.26 ignore `debounce` and load on
  every change.

```json
"results": {
  "type": "object",
  "query": { "operation": "search", "params": { "q": "{{searchText}}" }, "debounce": 0.3 }
}
```
- **A failed first page** sets `status` to `"failed"`. A failed refresh keeps `data` and
  sets `error`. A failed later page keeps `data`, `hasMore` and the cursor, so the next
  scroll tries again.
- A query is a screen or app variable. It lives as long as its scope; a screen that is
  removed drops its answers.
- **The session's end** ([account change](host-integration.md#account-change), since
  0.7.27): no answer to a page or a `runOperation` that started before it is written,
  and its `onSuccess` / `onError` do not run. A query goes back to `loading` without
  data (a `manual` one to `idle`) and sends nothing until the host opens the next
  session; then a query still on screen loads again for the next account.

### Query callbacks

Since 0.7.27 on iOS and the web renderer; Android is planned. Older engines ignore them.
`onSuccess` and `onError` on a `query` run after the variable holds the answer, for work
that needs the data on screen, such as opening a pager on the first step not done yet.

```json
{
  "variables": {
    "stepIndex": { "type": "number", "initialValue": 0 },
    "steps": {
      "type": "object",
      "query": {
        "operation": "listSteps",
        "onSuccess": { "type": "updateVariable", "variableName": "stepIndex", "value": "{{isFirst ? length(filter(steps.data, item.done == true)) : stepIndex}}" }
      }
    }
  }
}
```

In scope while they run:

| Name | Description |
|------|-------------|
| `result` | The answer's result, as `result` after [`runOperation`](#runoperation): for a page, that page's items |
| `response` | The response, as on a [`request`](actions.md#request) |
| `isFirst` | `true` for the first answer this query has had on this screen |
| `reason` | `"load"` (the first load, or again after an [account change](host-integration.md#account-change)), `"params"` (a param changed), `"refresh"` ([`reloadQuery`](#reloadquery), pull to refresh) or `"page"` ([`loadMore`](#loadmore)) |

- They run only while the screen lives, and never for an answer that was dropped (old
  params, the session's end).
- Not a place to load the same query again: a `reloadQuery` or `loadMore` of the query
  from its own callbacks is refused with a log line (`query.callbackLoop`).
- A live source runs `onSuccess` with `reason` `"load"` for every value.

### Pages

Since 0.7.27 on iOS and the web renderer; Android is planned. A paged query keeps each
page beside the joined `data`, for a screen that builds a section per page or puts its own
items between pages, where the joined list is not enough.

```json
{
  "type": "collection",
  "id": "feed",
  "content": {
    "properties": { "data": "{{members.pages}}" },
    "layout": { "type": "vertical" },
    "template": { "type": "label", "id": "pageRow", "content": { "properties": { "text": "{{length(item.items)}} members" } } }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | The page's items, without the ones an earlier page already had |
| `index` | number | The page's number, `0` for the first; the `page.index` it was asked with |
| `isLast` | boolean | The page gave no cursor |

- A first-page load and a [`reloadQuery`](#reloadquery) start again with one page.
- [Changing items](#changing-items) changes both: an item stays on the page it came
  with (found by its `id` field, or as the same value when it has none), a removed item
  leaves its page, and a new item goes on the page of the item before it (the first page
  when it is first).
- A query of an operation without `paging`, or of a live source, has no `pages`.

### Changing items

The [array actions](actions.md#array-action-rules) work on a query variable: they change
the array in its `data` and leave its status alone.

```json
{ "type": "removeArrayItem", "variableName": "members", "matchBy": "id", "value": "{{item.id}}" }
```

[`patchArrayItem`](#patcharrayitem) changes some fields of one item.

## Query actions

### runOperation

Run an operation once, for a change such as muting a member.

```json
{
  "type": "runOperation",
  "operation": "setMemberMuted",
  "params": { "id": "{{item.id}}", "muted": true },
  "onSuccess": { "type": "patchArrayItem", "variableName": "members", "matchBy": "id", "value": "{{item.id}}", "set": { "muted": "{{result.muted}}" } },
  "onError": { "type": "haptic", "hapticStyle": "error" }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `operation` | string | Name of the operation |
| `params` | object | Inputs. Values accept expressions |
| `resultVariable` | string | Optional. Receives the result (not the whole response) after a success |
| `onSuccess` | Action / Action[] | Runs after a 2xx response, with `result` and `response` in scope |
| `onError` | Action / Action[] | Runs after any failure, with `response` in scope |

It is asynchronous and follows the [`request`](actions.md#request) lifetime rule. A paged
operation returns its first page.

### patchArrayItem

Change some fields of the matching items and keep the others.

```json
{
  "type": "patchArrayItem",
  "variableName": "members",
  "matchBy": "id",
  "value": "{{item.id}}",
  "set": { "muted": true }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `variableName` | string | Array variable or query variable |
| `matchBy` | string | Object key that identifies items |
| `value` | any/expression | The key value. Every item whose key equals it is changed |
| `set` | object | Fields to write. Values accept expressions at any depth |

No match, or a `null` key: nothing changes.

### reloadQuery

Load a query's first page again. `data` stays until the new answer replaces it.

```json
{ "type": "reloadQuery", "variableName": "members" }
```

### loadMore

Load a query's next page. Nothing happens while a page is loading or when `hasMore` is
false.

```json
{ "type": "loadMore", "variableName": "members" }
```

## Queries in collections

`query` in a collection's properties names a query variable and replaces `data`. It may be
an expression that gives the name, for lists behind tabs:
`"query": "{{tab == 'mine' ? 'myMembers' : 'members'}}"`.

```json
{
  "type": "collection",
  "content": {
    "properties": { "query": "members", "pullToRefresh": true, "pagination": { "screens": 1 } },
    "layout": { "type": "vertical", "itemSpacing": 10 },
    "template": { "type": "label", "content": { "properties": { "text": "{{item.name}}" } } },
    "loadingState": { "type": "view", "content": { "children": [] } },
    "emptyState": { "type": "label", "content": { "properties": { "text": "No members yet" } } },
    "errorState": { "type": "label", "content": { "properties": { "text": "Could not load" } } }
  }
}
```

With `pagination`, the next page loads when the end of the list is near. That includes
a page too short to fill the list: the next one is asked for at once. That immediate load
happens only for lists fed by a `query` that scroll vertically.

| Query | Shown |
|-------|-------|
| `isLoading` | `loadingState`; without one, an empty list (never `emptyState`) |
| `failed`, no data | `errorState`; without one, `emptyState` |
| Loaded, no items | `emptyState` |
| Loaded, with items | The items |

- `pullToRefresh` reloads the query; the control spins until the answer arrives. An
  `onRefresh` action runs as well.
- `pagination` loads the next page near the end of the list. An `onLoadMore` action runs
  as well.
- `groupBy` and templates work as with `data`.
- With [`sectionDefinitions`](collections.md#multiple-independent-sections) the sections
  supply the items and `query` only drives refresh and paging. The state views are not
  used; give a section its own data for an empty message, for example
  `"data": "{{members.status == 'loaded' && members.data.length == 0 ? [{}] : []}}"`.
  This keeps a header or a tab row in the same scrolling list.

## Sending files

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines send the
> body as JSON (the reference as text).

An operation's `body`, or a [`request`](actions.md#request)'s, can be a file instead of
JSON: a photo the user just took, sent as the bytes of the call or as one part of a form.

```json
{
  "app": {
    "operations": {
      "uploadPicture": {
        "method": "PUT",
        "url": "{{apiBase}}/notes/{{params.id}}/picture",
        "body": { "file": "{{params.photo}}", "contentType": "image/jpeg", "image": { "shorterSide": 1500, "quality": 0.9 } }
      },
      "addNote": {
        "method": "POST",
        "url": "{{apiBase}}/notes",
        "body": {
          "multipart": {
            "caption": "{{params.text}}",
            "picture": { "file": "{{params.photo}}", "contentType": "image/jpeg", "name": "picture.jpg" }
          }
        }
      }
    }
  }
}
```

**The bytes as the body.** An object with exactly `file` and `contentType` (and, for a
picture, `image`) is a file body: the call sends the file's bytes with that
`Content-Type`.

| Property | Type | Description |
|----------|------|-------------|
| `file` | string/expression | A file reference made by the engine: the `photo://` reference of [`capturePhoto`](photos.md) or the `video://` reference of [`captureVideo`](photos.md#capturevideo) |
| `contentType` | string/expression | The `Content-Type` of the call, `image/jpeg` for a photo, `video/mp4` for an exported video |
| `image` | object | Optional. Scales and encodes a picture before it is sent, see below |
| `video` | object | Optional. Exports a video as MP4 before it is sent, see below. Since 0.7.27 |

**A form.** An object with the one key `multipart` sends `multipart/form-data`. Each key
of `multipart` is one part; parts are sent sorted by key. A value that is an object with `file`
is a file part; every other value is a text part (a number or boolean as its text, an
object or array as JSON, `null` left out).

| File part property | Type | Description |
|----------|------|-------------|
| `file` | string/expression | A file reference made by the engine |
| `contentType` | string/expression | The part's `Content-Type`. Default `application/octet-stream` |
| `name` | string/expression | The part's file name. Default the key |
| `image` | object | Optional. Scales and encodes a picture before it is sent |
| `video` | object | Optional. Exports a video as MP4 before it is sent |

**`image`** scales a picture down and encodes it as JPEG before it is sent. A picture
already smaller is not enlarged.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `shorterSide` | number/expression | | The shorter side in pixels after scaling. Missing: the size stays |
| `quality` | number/expression | `0.8` | JPEG quality, `0.1`…`1` |

**`video`** exports a video as MP4 (H.264 and AAC) before it is sent:

```json
{ "file": "{{params.clip}}", "contentType": "video/mp4", "video": { "maxHeight": 1280, "maxDuration": 60 } }
```

| Property | Type | Description |
|----------|------|-------------|
| `maxHeight` | number/expression | The longer side in pixels at most, rounded down to a standard size (640, 960, 1280, 1920, 3840; never below 640). Missing: the size stays |
| `maxDuration` | number/expression | Seconds. A longer video is not sent: the call fails with status `0` (diagnostic `request.file.video`). Check `video.duration` before the call to tell the user |

Without `video` the stored file goes as it is (often a QuickTime `.mov` from iOS). The
web renderer cannot re-encode a video: it sends the stored file when it is within
`maxHeight` and `maxDuration`, and refuses one over them.

Rules:

- **Only references the engine made.** A file value is a reference the engine itself
  created on this device for this app (a `photo://` reference of an existing photo, a
  `video://` reference of an existing video).
  Anything else, a path, a `file://` or `https://` link, a reference of a deleted photo
  or of another app, is never read: the call is not sent and fails with status `0`
  (`onError` runs, diagnostic `request.file.notAReference`). So a value from a response, a
  link or a text field cannot make the app send a file of the device.
- Credentials and headers come as for every call, through the host's
  [`prepareRequest`](host-integration.md#http-requests-from-the-dsl). A `Content-Type`
  in `headers` wins over `contentType`.
- `GET` sends no body, as always.
- A file body is read when the call starts. Deleting the photo afterwards does not stop
  a call already running.

## Live sources

> Since 0.7.27 on iOS and the web renderer; Android is planned. An operation without
> `url` breaks `app.json` on earlier iOS engines (the app does not open): ship live
> sources to hosts on 0.7.27 or later. The web renderer before 0.7.27 leaves the query
> failed.

A live source is data the host pushes while it changes: a shared list that others edit,
a status that moves. The operation names the source instead of a URL; a query of it
holds the latest value and changes with every new one.

```json
{
  "app": {
    "operations": {
      "watchNotes": {
        "live": true,
        "source": "notes",
        "params": { "folder": "{{params.folder}}" },
        "result": "{{response.body.items}}",
        "itemId": "id"
      }
    }
  }
}
```

```json
{
  "variables": {
    "notes": { "type": "object", "query": { "operation": "watchNotes", "params": { "folder": "{{folder}}" } } }
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `live` | boolean | `true`: the operation is a live source, not an HTTP call |
| `source` | string | The source's name, as the host knows it |
| `params` | object | What the host gets with the name. Values accept expressions over `params` and the app's variables, at any depth |
| `result` | expression | As for any operation, over `response` |
| `itemId` | string | As for any operation |

`method`, `url`, `headers`, `body` and `paging` do not apply.

- **The query** has the same fields as any query. It is `loading` until the first
  value, then `loaded`; every value replaces `data` (with `result` applied, `response`
  being `{ status: 200, body: <the value>, headers: {} }`). An error from the host sets
  `error` (`{ status: 0, body: <message> }`): `failed` before the first value, otherwise
  `data` stays. `hasMore` is always false; `loadMore` does nothing.
- **Subscribing.** The query subscribes when it loads, and again when its params change
  (the old subscription ends first) or on `reloadQuery`. It unsubscribes when its scope
  goes (the screen closes) and when the app's session ends
  ([account change](variables.md#persisted-variables)); nothing that arrives afterwards
  is written. A query still there then subscribes again for the next account.
- **Values are data.** A value is used as it is: text in it that looks like an
  expression is never evaluated.
- `runOperation` on a live operation runs `onError` with status `0` (diagnostic
  `operation.live`).

**The host side.**

| Platform | Hook |
|----------|------|
| iOS | The data source conforms to `App8LiveSource`: `func subscribe(name: String, params: [String: Any]) -> AsyncThrowingStream<Data, Error>`. Each element is one value, JSON. The engine cancels the iteration to unsubscribe |
| Web renderer | `AppRuntime.liveSource?: (name, params, emit, fail) => unsubscribe`. `emit(value)` delivers a value, `fail(message)` an error. The dev tools feed it from the bundle folder's `live/<name>.json`: a list of `{ "afterMs": 0, "value": … }` |
| Without a hook | The query fails at once (`error.status` 0) |
