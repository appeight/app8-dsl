# Host Integration

The engine never fetches anything itself. The **host app** supplies all content through one protocol — `App8DataSource` — and receives runtime events through two buses. This page is the bridge between the DSL (what authors write) and the Swift host (what serves and reacts to it).

> New to the SDK? Start with the [README Quick Start](../../README.md#quick-start) for the bootstrap (`App8.instance(dataSource:)` → `startApp()`). This page details the data surfaces the DSL relies on.

---

## `App8DataSource`

Implement this protocol to feed the engine. Only the core reads are required; the rest have default implementations.

| Method | Returns | Purpose |
|--------|---------|---------|
| `getApp()` | `Data` | The app manifest (`app`, `navigation`, `screens`, `templates`) |
| `getStyles()` | `[Data]` | Shared style entities referenced by [style pointers](styles.md#style-pointers-advanced) |
| `getScreen(screenId:)` | `Data` | A single screen definition |
| `getComponent(componentId:)` | `Data` | A reusable component definition |
| `getComponents()` | `[Data]` | Preloaded shared components |
| `getDatasource(screenId:datasourceId:)` | `Data` | A [datasource](#datasources) file (e.g. `"datasources/listings"`) |
| `reloadDatasource(screenId:datasourceId:)` | `Data` | Optional — fresh bytes for the [`reloadDatasource`](actions.md#reloaddatasource) action, bypassing any cache. Default: `getDatasource` |
| `getAsset(assetId:assetName:)` | `Data?` | Raw bytes for an image/asset — see [Assets](#assets) |
| `getTranslations()` | `Data` | The i18n [translation bundle](localization.md#translation-bundle) |
| `getAllScreenIds()` | `[String]?` | Optional — enables orphan-screen diagnostics |
| `streamScreen(_:)` / `streamDatasource(...)` / `streamStyles()` | `AsyncStream<Data>?` | Optional — [live updates](#live-updates--streaming) |
| `prepareRequest(_:)` | `URLRequest` | Optional — authorize, route or reject [`request` actions](#http-requests-from-the-dsl). Default: unchanged |

Each method returns JSON `Data`. A bundle-backed implementation just reads files; a server-backed one makes network calls — the DSL is identical either way.

---

## Datasources

A **datasource** is an external JSON file of data that the DSL binds to without hardcoding it inline. An author points a variable at one with the `source` field; the engine calls `getDatasource(screenId:datasourceId:)` to load it.

**DSL side** — bind a variable to a datasource ([variables.md](variables.md#variable-definition)):

```json
"variables": {
  "listings": { "type": "array", "source": "datasources/listings" }
}
```

**Host side** — `getDatasource(screenId:, datasourceId: "datasources/listings")` returns the file. Two shapes are accepted:

```json
// Wrapped — schema is stored for tooling but not enforced at runtime
{ "schema": { }, "data": [ { "id": "1", "title": "Loft" } ] }
```

```json
// Raw — the array (or object) directly
[ { "id": "1", "title": "Loft" } ]
```

The `data` value populates the variable. Use [`schema`](variables.md#object-variables-with-schema) on the variable to document the expected shape for navigation params and tooling.

**App variables** may have a `source` too ([variables.md](variables.md#app-variables-with-a-source)). The engine loads them at app start with `getDatasource(screenId: "", datasourceId:)`: the empty `screenId` means "app scope".

**Reloading.** The [`reloadDatasource`](actions.md#reloaddatasource) action calls `reloadDatasource(screenId:datasourceId:)` (Android `reloadDatasource(screenId, datasourceId)`) for one `datasourceId`, with the id of the screen that runs it, and writes the result into every app and live-screen variable bound to that path. The default implementation calls `getDatasource`, which is right for a data source that always reads fresh data. A data source that caches (`getDatasource` serves a stored copy) implements `reloadDatasource` to bypass or refresh that cache, and throws when it cannot get fresh data so the action's `onError` runs instead of reporting stale data as reloaded. The App8 cloud SDKs do this: they refetch the screen response that carries the datasource.

---

## HTTP Requests from the DSL

The [`request`](actions.md#request) action sends HTTP requests itself, so the DSL can call an API (delete an item, save a note) without a host round trip. Every request first goes through the host's `prepareRequest` hook, the one place to add authorization, point requests at another host, or refuse them:

| Platform | Hook | Default |
|----------|------|---------|
| iOS | `App8DataSource.prepareRequest(_ request: URLRequest) async throws -> URLRequest` | Returns `request` unchanged |
| Android | `suspend fun App8DataSource.prepareRequest(request: App8HttpRequest): App8HttpRequest` | Returns `request` unchanged |
| Web | `AppRuntime.prepareRequest?: (req: Request) => Promise<Request>` | Not set: the request is sent unchanged |

```swift
func prepareRequest(_ request: URLRequest) async throws -> URLRequest {
    guard request.url?.host == "api.example.com" else { throw RequestNotAllowed() }
    var request = request
    request.setValue("Bearer \(try await session.accessToken())", forHTTPHeaderField: "Authorization")
    return request
}
```

The hook receives the request after the engine resolved the DSL (method, URL, headers, JSON body and `Content-Type`). Whatever it returns is sent. If it throws (Android: throws; web: the promise rejects), nothing is sent and the action's `onError` runs with `response.status` `0`.

Android's request type is a plain value: `data class App8HttpRequest(val method: String, val url: String, val headers: Map<String, String>, val body: String?)`, where `body` is the JSON text or `null`; return a modified `copy(...)`.

Keep tokens out of the bundle: the DSL names the endpoint, the host adds credentials here. A host that should not allow DSL requests at all rejects every request in the hook.

## Account change

Since 0.7.27. When the signed-in account changes, the host tells the engine in two steps, so that no call goes out with the old account's credentials and no answer for one account reaches the next:

| Step | iOS | Web | What happens |
|------|-----|-----|--------------|
| 1 | `App8.endSession()` | `endSession()` | Everything of the old session stops: running `request` calls (also app-scope ones), `runOperation` calls, query loads and [live subscriptions](operations.md#live-sources) end and write nothing. Persisted variables and stored [photos](photos.md#reset) of every app are removed. Queries on screen go back to `loading`, without data, and send nothing |
| 2 | `App8.startSession()` | `startSession()` | The next session opens: calls that waited go out, queries on screen load again, live sources subscribe again |

Between the two steps the session is closed. A `request`, `runOperation`, query or live source the DSL starts then waits and goes out once the session opens, through `prepareRequest` with the new credentials. A call the host was still preparing when the session ended is not sent. A call with `"session": "none"` does not wait: it is the sign-in itself. Use it for a [`request`](actions.md#request) or an [operation](operations.md#defining-operations) that needs no account:

```json
{
  "type": "request",
  "method": "POST",
  "url": "https://api.example.com/sign-in",
  "session": "none",
  "body": { "email": "{{email}}", "code": "{{code}}" },
  "onSuccess": { "type": "emit", "name": "signedIn", "payload": { "token": "{{response.body.token}}" } },
  "onError": { "type": "updateVariable", "variableName": "signInError", "value": "{{response.status}}" }
}
```

A host that changes accounts:

```swift
func switchAccount(to account: Account) async {
    App8.endSession()                       // nothing goes out with the old token
    await credentials.signIn(account)       // prepareRequest now adds the new token
    App8.startSession()                     // waiting calls and queries go out
}
```

`App8.clearPersistedData()` (web `clearPersistedData()`) is the short form of both steps. Call it only after the host has changed its credentials: queries on screen load again right away. Close running app instances first if the next account must start from initial values: they keep their values in memory and would write them back.

---

## Assets

`image` components resolve their bytes through the data source. When a screen references a remote image, the engine asks the host for it via `getAsset(assetId:assetName:)`. Returning `nil` lets the component fall back to its declared URL.

An app's **asset map** (an asset name → a file the app ships, e.g. `{ "logo": "logo.png" }`) lets screens reference the app's own images by name. The host serves it: `getAsset(assetId: nil, assetName: "logo")` returns that file's bytes. A `localAsset` name resolves in this order, on every platform:

1. the app's asset map, through `getAsset(assetName:)` (same cache as remote images);
2. an image compiled into the host app (iOS `UIImage(named:)`, Android a drawable of that name: lowercase, `-` → `_`, no extension);
3. nothing (the image's background and size still apply).

A `remoteAsset` whose `name` (or relative `url`) is not an absolute URL goes through `getAsset(assetName:)` the same way.

To **prefetch** — warm the cache before a screen appears so images render instantly — the instance can walk a screen's DSL and hand you exactly the asset (and font) references it needs:

- `collectAssetReferences(screenId:)` / `collectAllAssetReferences()` — enumerate referenced assets
- `prefetchImages(forScreens:)` / `prefetchAllImages()` — warm the URL cache

This keeps delivery lean: only what a screen actually references is fetched, not the whole catalog.

---

## Live Updates & Streaming

The streaming methods let content change *after* a screen is on screen — for live editing, server-pushed updates, or collaboration. Each returns an `AsyncStream<Data>?`; return `nil` to opt out.

| Stream | Granularity | Effect |
|--------|-------------|--------|
| `streamScreen(screenId:)` | Whole screen | Re-renders the screen with a new definition (structural) |
| `streamDatasource(screenId:datasourceId:componentPath:)` | Data only | Updates bound variable values — **no re-render** (fast path) |
| `streamStyles()` | Style primitives | Re-applies all styles without reloading screens |

Prefer `streamDatasource` for value changes (a price ticking, a list growing) — it skips the structural rebuild. Reserve `streamScreen` for layout changes.

---

## Receiving Events

DSL screens fire two independent typed streams into the host. Both are documented in depth on their own pages; this is the orientation.

| Bus | Carries | Wire it for | Reference |
|-----|---------|-------------|-----------|
| **Event bus** | `.emit` action events authored in the DSL | Host behavior — start a checkout, open a sheet, mark a step done | [events.md](events.md) |
| **Analytics bus** | Auto `app8.*` lifecycle events + author-declared `analytics` bindings | Product analytics — proxy to Mixpanel / Amplitude / Segment | [analytics.md](analytics.md) |

To run host-side logic in response to a tap, the DSL author emits an event:

```json
"actions": { "tap": { "type": "emit", "name": "checkout.tapped", "payload": { "sku": "{{item.sku}}" } } }
```

…and the host routes it by `event.name`. This `.emit` → event-bus path is the supported way for DSL to trigger native code. (`executeFunction` is a reserved action consumed by higher-level delivery SDKs, not the core engine.) When the native code needs its own view inside the screen, use a [native component](#native-components).

---

## Native Components

A [`native`](components/native.md) component embeds a view the host provides. The DSL names a `module`, passes `props` (expressions, re-resolved when variables change) and maps the module's events to actions; the host registers one factory per module:

| Platform | Registration | The view gets |
|----------|--------------|---------------|
| iOS | `App8.registerNativeComponent("signaturePad") { context in UIView }` | `App8NativeContext`: `props`, `onPropsChange`, `emit(_:_:)`, `appId`, `screenId`, `isVisible`, `onVisibilityChange` |
| Android | `App8Config(nativeComponents = mapOf("signaturePad" to App8NativeComponent { context, modifier -> … }))` | `App8NativeContext(props, emit, appId, screenId, isVisible)` + `Modifier` |
| Web | `registerNativeComponent("signaturePad", Component)` in the web renderer | `NativeComponentProps`: `props`, `emit`, `width`, `height`, `platform`, `appId`, `visible` (`live` is a deprecated alias) |

When the module calls `emit("completed", payload)`, the engine runs the component's `actions.completed` with the payload in scope as `event`, and posts `native.signaturePad.completed` on the event bus, so the host can also observe it with `subscribe(to:)`. When no factory is registered for the module, the component renders its DSL `fallback` (or nothing, with a `native.module.missing` warning).

**Visibility.** A module that drives a camera, a player, a sensor or a timer starts and stops it on the context's visibility, not on view creation or teardown: screens are built before they are shown and the screen under a modal stays alive. A component is visible while its screen is the topmost presented screen of the selected tab, the app is in the foreground and the component is on screen and not hidden. `true` arrives after the appear transition completes and `false` when a disappear transition starts, on the main thread, once per change. The DSL can react too, with `appear` and `disappear` keys in the component's `actions`. Full rules: [native.md — Visibility](components/native.md#visibility).

Modules usually need data the engine does not have (an auth token, an upload endpoint). Give it to the module in the factory closure, not through props: props come from the bundle and are visible to every author.

---

## Links

An app with [`routes`](routes.md) opens links into its own screens. The host
receives the link (a universal link, its URL scheme, a notification) and hands
it to the engine, which matches it against the routes:

| Platform | Call |
|----------|------|
| iOS | `let opened = app8.open(link: url)` |
| Android | planned |
| Web | `runtime.open(link)` |

The result is `true` when a route matched. A link handed over before the app
has started is kept and opened with the first screen. Links that the app's own
buttons open (`openRoute`, an `openURL` to one of its `linkHosts`) need no host
work. See [what a link may do](routes.md#what-a-link-may-do).

### A host that shows several apps

A host app that loads several App8 apps owns the URL scheme and the web links
itself. It passes the app's own link as a query parameter:

```
host://open?app=<app id>&link=<percent-encoded path or URL>
```

For example `host://open?app=tasks&link=%2Fitems%2F42`. The host reads `app`,
loads and starts that app, then calls `open(link:)` with the decoded `link`.
Routes then work as in an app of its own; the app's `linkHosts` and routes are
unchanged.

```swift
func handle(_ url: URL) async {
    let query = URLComponents(url: url, resolvingAgainstBaseURL: false)?.queryItems ?? []
    guard let appId = query.first(where: { $0.name == "app" })?.value else { return }
    let app8 = try await showApp(appId)          // the host's own loading
    if let link = query.first(where: { $0.name == "link" })?.value,
       let target = URL(string: link) {
        app8.open(link: target)
    }
}
```

---

## Permissions from the host

> Since 0.7.27 on iOS and the web renderer; Android is planned.

The engine asks for notifications and the camera itself. Every other permission
(`contacts`, `photos`, `microphone`, or a name of your own) is the host's: the engine
links none of their system APIs, so an app store does not ask every host for their usage
texts. A host that wants one adopts the permission hook; without it the permission is
`unavailable` in [`system.permissions`](variables.md#system-values) and
[`requestPermission`](actions.md#request-permission) answers `onError` at once.

| Platform | Hook |
|----------|------|
| iOS | The data source conforms to `App8PermissionSource`: `func status(of permission: String) async -> App8PermissionStatus` and `func request(_ permission: String) async -> App8PermissionStatus` (`notDetermined`, `denied`, `authorized`, `unavailable`) |
| Web renderer | `AppRuntime.permissionSource?: { status(name), request(name, { screenId }) }`, `status` answers at once, `request` a promise |

The engine reads the statuses when the app starts, when it comes back to the foreground
and after every `requestPermission`.

An example host for contacts: the permission, and a [live source](operations.md#live-sources)
that delivers them once they are allowed (`NSContactsUsageDescription` in `Info.plist`).

```swift
import App8Engine
import Contacts

final class Host: App8DataSource, App8PermissionSource, App8LiveSource {
    // … the App8DataSource methods …

    func status(of permission: String) async -> App8PermissionStatus {
        guard permission == "contacts" else { return .unavailable }
        switch CNContactStore.authorizationStatus(for: .contacts) {
        case .notDetermined: return .notDetermined
        case .denied, .restricted: return .denied
        default: return .authorized
        }
    }

    func request(_ permission: String) async -> App8PermissionStatus {
        guard permission == "contacts" else { return .unavailable }
        _ = try? await CNContactStore().requestAccess(for: .contacts)
        return await status(of: permission)
    }

    func subscribe(name: String, params: [String: Any]) -> AsyncThrowingStream<Data, Error> {
        AsyncThrowingStream { continuation in
            guard name == "contacts" else { return continuation.finish() }
            let keys = [CNContactGivenNameKey, CNContactFamilyNameKey] as [CNKeyDescriptor]
            var people: [[String: String]] = []
            try? CNContactStore().enumerateContacts(with: CNContactFetchRequest(keysToFetch: keys)) { c, _ in
                people.append(["id": c.identifier, "name": "\(c.givenName) \(c.familyName)"])
            }
            continuation.yield(try! JSONSerialization.data(withJSONObject: ["items": people]))
        }
    }
}
```

```json
{
  "app": {
    "operations": {
      "contacts": { "live": true, "source": "contacts", "result": "{{response.body.items}}" }
    }
  }
}
```

A screen asks with `{ "type": "requestPermission", "permission": "contacts" }` and lists
a query of `contacts` once `system.permissions.contacts` is `authorized`.

## Photos

The [`capturePhoto`](photos.md) action uses the system camera and photo library. On
iOS the host's `Info.plist` must have `NSCameraUsageDescription` (the text of the
camera permission prompt); without it the camera reports `unavailable` instead of
opening. The library needs no usage string (`PHPickerViewController`). Android needs
no setup. Stored photos are removed by `App8.clearPersistedData()`. Details:
[photos.md → Host setup](photos.md#host-setup).

---

## Minimum engine version

An app can name the oldest engine release that renders it correctly:

```json
{
  "app": { "name": "Shop", "minEngineVersion": "0.7.0" }
}
```

`minEngineVersion` is an engine release (`x.y.z`, the release train in
[VERSIONING.md](../VERSIONING.md): `EngineVersion.current` on iOS,
`EngineVersion.CURRENT` on Android), not the DSL version. Compare versions
numerically part by part; missing parts are 0 and a `-suffix` is ignored.

The engine does not check it. The host does, before it starts the engine:
when the installed engine is older, it shows its own native screen (for
example, asking the user to update the app) instead of the app. An app with
no `minEngineVersion` opens as before.

A host whose server delivers bundles may also work the minimum out from the
features a bundle uses, from the release notes (`releases/<version>.md` lists
what each release adds), and deliver it next to the bundle so apps already
published are covered. A value in `app.json` should then only raise the
computed one. Features an older engine ignores with the same result (for
example `defer`, 0.6.8) do not need a newer engine.

Older engines run an app whose features they lack in different ways: before
0.7.0 an unknown action type rejects its whole screen; an unknown component or
enum value may fail to decode; an unknown key is ignored, so its part is
missing. A minimum engine version lets the host avoid all three.

---

## Localization

The host owns the active locale. `getTranslations()` supplies the bundle once at boot; `instance.setLocale(_:)` switches language at runtime; `instance.currentLocale` reports the resolved locale. See [localization.md](localization.md) for the bundle shape and fallback chain.

---

## See Also

- [README Quick Start](../../README.md#quick-start) — bootstrapping an instance
- [events.md](events.md) — the `.emit` event bus and subscribe API
- [components/native.md](components/native.md) — the `native` component: props, events, fallback
- [prefabs.md](prefabs.md) — feature packages and the native modules they require
- [analytics.md](analytics.md) — analytics events and handler wiring
- [localization.md](localization.md) — translation bundle and locale resolution
- [routes.md](routes.md) — links into the app
- [variables.md](variables.md) — `source` bindings and datasource-backed variables
