# WebView

A web page inside a screen (`WKWebView` on iOS, an `iframe` in the web renderer), since 0.7.27: a help page, a
form a service hosts, a payment step that returns with a link. The page is kept apart from the app: it cannot read
the app's variables, there is no script bridge, and it keeps its own cookies and site data, gone when the view closes,
unless `shared` is true. Only `https` addresses load (and `http` on a local host, `localhost`, `127.0.0.1` or
`*.local`, in a development build).

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.url` | string/expression | | The page, e.g. `"https://example.com/help"` or `"{{helpUrl}}"`. A new value opens the new page |
| `properties.allowedHosts` | [string] | the host of `url` | Hosts the view itself opens: `"example.com"`, or `"*.example.com"` for its subdomains and itself. A link to any other host opens in the in-app browser; `tel:` and `mailto:` links open in the system |
| `properties.prevent` | [string] | | Addresses the view does not open, `*` standing for any characters (`"https://example.com/done*"`). `onNavigate` runs for them with `navigation.prevented` true: the way a page hands back to the app (close the screen, read the result from the address) |
| `properties.progressVariable` | string | | A number variable (bare name) the load progress goes to, `0` to `1` |
| `properties.titleVariable` | string | | A string variable (bare name) the page's title goes to (a navigation bar title, for example) |
| `properties.shared` | boolean | `false` | Share cookies and site data with the app's other shared web views and keep them between launches (a signed-in account page) |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility) |

## Actions

| Trigger | When | In scope |
|---------|------|----------|
| `onNavigate` | Before the view opens an address in its own frame (also the first one), and for a `prevent` address | `navigation.url`, `navigation.host`, `navigation.prevented` |
| `onLoad` | A page finished loading | `navigation.url`, `navigation.title` |
| `onError` | A page could not load, or `url` is not `https` | `error.message`, `error.url` |

```json
{
  "type": "webView",
  "id": "helpPage",
  "content": {
    "properties": {
      "url": "https://example.com/help",
      "allowedHosts": ["*.example.com"],
      "prevent": ["https://example.com/help/done*"],
      "progressVariable": "helpProgress",
      "titleVariable": "helpTitle"
    },
    "layout": {
      "constraints": [
        { "type": "top", "target": "safeArea" },
        { "type": "bottom", "target": "superview" },
        { "type": "leading", "target": "superview" },
        { "type": "trailing", "target": "superview" }
      ]
    },
    "actions": {
      "onNavigate": [
        { "type": "if", "condition": "{{navigation.prevented}}", "then": [ { "type": "dismiss" } ] }
      ],
      "onError": [
        { "type": "updateVariable", "variableName": "helpFailed", "value": true }
      ]
    }
  }
}
```

Pair it with an `activityIndicator` or a thin bar that reads `helpProgress`, and a navigation bar title of
`"{{helpTitle}}"`.

## Style: WebViewStyle

| Property | Type | Description |
|----------|------|-------------|
| `material` | Material | Background behind a page that draws none |
| `alpha` | number | Opacity (0.0–1.0) |

## Platforms

- **iOS**: `WKWebView` with a non-persistent data store (the default one with `shared`), no user scripts or message
  handlers. Back and forward swipes move through the page's history. Links that open a new window load in the same
  view when their host is allowed, else in the in-app browser (`SFSafariViewController`).
- **Web renderer**: an `iframe`. A browser does not let the app see links followed inside a page from another site,
  so `onNavigate` runs for the address the view opens (and `prevent` applies to it), not for later links in the page.
  The title is not readable across sites: `titleVariable` gets the host. A site that forbids being framed is drawn as
  a plain card with its host and a link, where the host page can check it (the simulator does); `shared` has no
  effect (the browser keeps each site's data). A page whose server does not answer leaves the view blank and runs
  `onError`, as a `WKWebView` after a failed load, where the host page can check it (the simulator does); a browser
  would draw its broken-frame placeholder.
- **Android**: planned.

## See Also

- [`openURL`](../actions.md) — open an address in the in-app browser or the system
- [Visibility](../components.md#visibility)
