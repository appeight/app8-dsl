# Routes (links into the app)

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> ignore `routes` and `linkHosts` and skip the `openRoute` action.

`routes` in `app.json` maps a link's path to a place in the app: a tab, a
stack of pushed screens, a presented screen, or an action list. The same
routes serve links that come from outside (a web link, a notification, another
app) and navigation inside the app (the [`openRoute`](#openroute) action).

```json
{
  "linkHosts": ["example.com", "www.example.com"],
  "routes": [
    { "path": "/items/{id}", "tab": "browse", "push": [ { "screen": "item", "params": { "itemId": "{{route.id}}" } } ] },
    { "path": "/tasks", "tab": "tasks", "popToRoot": true },
    { "path": "/new", "present": { "screen": "newTask", "presentation": "sheet", "detents": ["medium", "large"] } },
    { "path": "/events/{id}", "condition": "{{signedIn}}", "pending": true, "tab": "events", "popToRoot": true, "push": [ { "screen": "event", "params": { "eventId": "{{route.id}}" } } ] },
    { "path": "/help", "action": { "type": "openURL", "url": "https://example.com/help", "urlPresentation": "sheet" } }
  ]
}
```

| Key | Type | Description |
|-----|------|-------------|
| `linkHosts` | string[] | Web hosts whose `http` and `https` links belong to the app. Compared without case, exactly (`example.com` does not cover `www.example.com`); the port is ignored |
| `routes` | Route[] | Ordered list. The first route whose `path` matches, and whose `condition` holds, wins |

## Route

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `path` | string | required | The path pattern, see [Paths](#paths) |
| `condition` | [boolean](variables.md#boolean-coercion)/expression | | Over app variables (and `route`). False: the route is skipped and the next one is tried, unless `pending` |
| `pending` | boolean | `false` | When the route does not apply now (its `condition` is false, or its `tab` is not on screen), keep the link and open it through this route once it applies. See [Links that wait](#links-that-wait) |
| `tab` | string | | The `id` of a tab of the tab bar on screen to select |
| `popToRoot` | boolean | `false` | Pop the stack (of `tab`, or of the screen on top) to its root screen |
| `push` | Push[] | | Screens to push, in order, on that stack |
| `present` | Present | | A screen to present modally |
| `action` | Action / Action[] | | Actions to run once the navigation above has settled, on the screen it opened, with `route` in scope. See [What a route does](#what-a-route-does) |

A route needs at least one of `tab`, `popToRoot`, `push`, `present` and
`action`. A route with both `push` and `present` presents over the pushed
screens.

### Push

| Property | Type | Description |
|----------|------|-------------|
| `screen` | string | The screen id to push |
| `params` | object | Parameters, as in a [`navigation`](actions.md#navigate-to-screen) action. Values may read `route` |
| `transition` | Transition | As in a `navigation` action. Only the last screen's push is animated |
| `over` | string | `"tabs"`: this entry and the ones after it go on the flow's stack, over the tab bar screen ([navigation.md](navigation.md#push-above-the-tab-bar), since 0.7.27). A route without one takes such screens away first |

```json
{ "path": "/play/{id}", "tab": "library", "push": [ { "screen": "album", "params": { "albumId": "{{route.id}}" } }, { "screen": "player", "over": "tabs" } ] }
```

### Present

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `screen` | string | required | The screen id to present |
| `params` | object | | As in a `navigation` action |
| `presentation` | Presentation | `sheet` | A modal [presentation style](actions.md#presentation-styles): `sheet`, `fullScreen`, `formSheet`, `pageSheet` or `crossDissolve` (`push` is read as `sheet`) |
| `detents` | array | | As in a `navigation` action ([sheets](navigation.md#sheet)) |
| `grabber` | boolean | | As in a `navigation` action |
| `transition` | Transition | | A custom modal transition, as in a `navigation` action |

## Paths

A path is a list of segments separated by `/`:

| Segment | Matches |
|---------|---------|
| `items` | Exactly `items` (case matters) |
| `{id}` | Any one segment; its value is `route.id` |
| `{rest*}` | Last segment only: the rest of the path, zero or more segments, joined with `/` (`""` when there are none) |

- A trailing `/` and empty segments are ignored: `/items/42/` matches
  `/items/{id}`. `/` is the path with no segments.
- Values are percent-decoded: `/tags/new%20items` gives `route.tag` =
  `"new items"`.
- The query string fills `route.query`: `/items?sort=new` gives
  `route.query.sort` = `"new"`. A name given twice keeps the last value. The
  fragment (`#…`) is ignored.
- Every value in `route` is a string. Compare numbers with `toNumber(route.id)`
  where needed.

`route` is in scope in the route's `condition`, `params` and `action`, next to
the app variables. A value from a link is data: `{{route.id}}` gives the text
of the link, also when that text looks like an expression (`{{secret}}` stays
the text `{{secret}}`).

## What a route does

When a link opens through a route, the engine works in this order:

1. Closes presented screens, when the route selects a tab, pops, pushes or
   presents. A route with only an `action` leaves them open.
2. Selects `tab`.
3. Pops to the root, when `popToRoot` is set.
4. Pushes the `push` screens, then presents `present`.
5. Runs `action`, once the screen the route opened is in place (its push or
   presentation has finished). The action runs on that screen, so it can show a
   dialogue over it or set its variables.

```json
{
  "routes": [
    {
      "path": "/settings/notifications",
      "tab": "settings",
      "popToRoot": true,
      "push": [ { "screen": "notificationSettings" } ],
      "action": { "type": "showAlert", "alertTitle": "Turn on reminders?", "alertActions": [ { "title": "Not now", "style": "cancel" } ] }
    }
  ]
}
```

The result arrives as one move: only the last visible step is animated. The
modal is closed and the tab switched without animation when a push or a
presentation follows; several pushes show as one push of the last screen; a
pop to the root followed by a push shows as that push. A route that only
closes a modal or only pops shows that step animated.

When the route's last screen is already on top with the same params (the same
screen pushed by the same link, or the same screen presented), the screen is
not opened a second time: steps 1 to 3 still run when needed, and `action`
runs.

A `tab` that is not in the tab bar on screen (the app shows another flow, or
has no tab bar) makes the route not apply: it is skipped like a false
`condition`, and kept with `pending`.

## Links that wait

A link can arrive before the app can show it: at launch, before the first
screen is up, or while the user is not signed in yet.

- A link that arrives before the app has started is kept and opened as soon
  as the first screen is shown. Before the app's description has loaded,
  `open` cannot match it yet and returns `true`.
- A route with `"pending": true` that does not apply yet (a false `condition`,
  or a `tab` that is not on screen) keeps the link. When it applies (the engine
  checks whenever an app variable changes, and when the flow changes), the
  link opens through that route.
- Only the newest link waits: a later link that matches a route replaces it,
  whether it opens at once or waits too.

## openRoute

The `openRoute` action navigates by route from inside the app:

```json
{ "type": "openRoute", "path": "/items/{{item.id}}" }
```

| Property | Type | Description |
|----------|------|-------------|
| `path` | string/expression | A path, with an optional query string. The host and `linkHosts` are not involved |

A path that matches no route does nothing. Links used only inside the app need
no host work.

## openURL into the app

An [`openURL`](actions.md#open-url) action whose URL is `http` or `https`, whose
host is in `linkHosts` and whose path matches a route opens that route inside
the app, as `openRoute` would. Every other URL (another host, a path no route
matches, another scheme) behaves as before: the system handler or an in-app
browser.

## Opening links from the host

The host passes links it receives (universal links, a custom URL scheme, a
notification) to the engine:

| Platform | API |
|----------|-----|
| iOS | `app8.open(link: URL) -> Bool` |
| Android | planned |
| Web renderer | `runtime.open(link: string): boolean` |

It returns `true` when a route matched (also when the link waits, see
[Links that wait](#links-that-wait)), `false` otherwise. The link may be:

- an `http` or `https` URL whose host is in `linkHosts`;
- a URL with a custom scheme that the host hands over. Its host is read as the
  first segment of the path: `tasks://items/42` is the path `/items/42`;
- a bare path, such as `/items/42?sort=new`.

See [host integration](host-integration.md#links) for a host app that shows
several apps.

## What a link may do

A link comes from outside the app, so it is treated as untrusted:

- Only `http(s)` links of `linkHosts`, custom-scheme links the host hands over,
  and bare paths are considered. Any other link, and a path no route matches,
  changes nothing and returns `false`.
- A link reaches only the places named in `routes`: the screens in `push` and
  `present`, the tabs, and the routes' own actions. It cannot name a screen,
  an action or a variable itself.
- Values from a link are data. They are never evaluated as expressions, never
  become a screen id, and are passed only where a route's `params`, `condition`
  or `action` reads them.
- A link never opens a web page by itself. Only a route's `action`, written by
  the app's author, may.

## Lint

Authoring tools report:

- a route whose `screen` (in `push` or `present`) or `tab` does not exist;
- two routes with the same path where the first has no `condition` (the second
  is never used);
- a route that an earlier route without `condition` always matches first (for
  example `/items/new` after `/items/{id}`);
- a `{name*}` segment that is not the last one, and a route that does nothing.
