# Screen

Top-level container for a screen.

## Content Properties

| Property | Type | Description |
|----------|------|-------------|
| `children` | Component[] | Child components |
| `variables` | object | Screen-scoped variables |
| `inputParameters` | object | Parameters passed from navigation |
| `navigationBar` | NavigationBar | Navigation bar configuration — see [Navigation Bar](#navigation-bar) below |
| `bottomBar` | BottomBar | Content pinned to the bottom of the screen above the safe area (usually primary buttons), with the platform's scroll-edge treatment — see [Bottom Bar](#bottom-bar) below |
| `onEvent` | EventTrigger[] | Screen lifecycle events — see [Event Triggers](#event-triggers) below |
| `style` | ScreenStyle | Screen styling |
| `additionalSafeAreaInsets` | EdgeInsets | Extra safe area insets applied to the screen — see [layout.md](../layout.md#additional-safe-area-insets-screen-level) |
| `hidesTabBar` | boolean | Hide the tab bar while this screen is on top. Each screen's own value counts: a screen without it, pushed above one with it, shows the bar (since 0.7.27; before, the bar stayed hidden while any screen in the stack had it). On iOS 26 the bar slides straight down off the display while such a screen comes in, and back up as it leaves or a screen that shows the bar comes in, on the transition's own progress (its curve or spring, or the finger during a back swipe); it does not move sideways with the screen under the push. The web renderer follows since 0.7.27; Android keeps it with the screen below |
| `swipeBackEnabled` | boolean | Allow the interactive swipe-back (edge-pan pop) gesture while this screen is on top (default `true`). Set `false` for a forward-only screen — see [navigation.md — Disabling swipe-back](../navigation.md#disabling-swipe-back) |
| `swipeToDismiss` | [boolean](../variables.md#boolean-coercion)/expression | `false` keeps a sheet showing this screen open when the person swipes it down (default `true`); an expression is followed while it is open. See [navigation.md — A sheet that cannot be swiped away](../navigation.md#a-sheet-that-cannot-be-swiped-away). Since 0.7.27 |
| `dismissKeyboardOnTap` | boolean / string | Dismiss keyboard when tapping outside inputs (default `true`). `false` keeps the keyboard up on a tap outside the fields (iOS before 0.7.27 closed it all the same). `"outsideControls"` closes it only on a tap where nothing reacts to taps: a tap on a button, a toggle, a slider, a picker, a list row or any component with a `tap`, `longPress` or drag gesture keeps it up, as UIKit controls do. A tap on a field moves the focus there in every mode. See [Keyboard on tap](#keyboard-on-tap). `"outsideControls"` since 0.7.27 |
| `userInterfaceStyle` | string | `"light"` or `"dark"`: this screen's appearance, whatever the app's. Absent: the screen follows the app. See [Light and dark](#light-and-dark) below. Since 0.7.10 |
| `statusBar` | string | The status bar over this screen: `"default"` (follows the screen's colours and style), `"light"` (light content), `"dark"` (dark content) or `"hidden"`. Changes with the push, pop or presentation. See [Status bar](#status-bar). Since 0.7.27 |

### Keyboard on tap

`dismissKeyboardOnTap` decides what a tap outside the focused field does to the keyboard:

| Value | A tap on an empty area | A tap on a control (button, toggle, slider, picker, a row or component with `tap`) |
|-------|------------------------|------------------------------------|
| `true` (default) | closes it | closes it, and the control's action runs |
| `false` | keeps it | keeps it, and the control's action runs |
| `"outsideControls"` | closes it | keeps it, and the control's action runs |

```json
{ "type": "screen", "id": "search", "content": { "dismissKeyboardOnTap": "outsideControls", "children": [] } }
```

A search screen with suggestion chips under the field uses `"outsideControls"`: a tap on a chip
fills the field and the keyboard stays, a tap on the empty page closes it.

## Navigation Bar

See [navigation.md — Navigation Bar](../navigation.md#navigation-bar) for full property reference.

| Property | Type | Description |
|----------|------|-------------|
| `title` | string / expression | Navigation bar title text; an expression updates when its variables change |
| `backLabel` | string | Custom back button label; none on the root of a stack |
| `hidden` | boolean | Hide the navigation bar |
| `leftAction` | BarAction | Leading bar button item |
| `rightAction` | BarAction | Trailing bar button item |
| `search` | SearchBar | System search field — see [navigation.md — Search](../navigation.md#search) |

**BarAction structure:**
```json
{
  "label": "Edit",
  "icon": "pencil",
  "action": { "type": "navigation", "nextScreen": "editProfile" }
}
```

## Bottom Bar

See [navigation.md — Bottom Bar](../navigation.md#bottom-bar) for layout, backgrounds and hiding.

| Property | Type | Description |
|----------|------|-------------|
| `component` | Component | The bar's content, usually a `stackView` of buttons (required) |
| `insets` | EdgeInsets | Space around `component`: `top` (default 12), `left` (16), `bottom` (8, above the bottom safe area), `right` (16) |
| `style.background` | `"system"` / style entity | `"system"` (default): iOS 26 scroll-edge effect, Android Material 3 surface; or a `material` / `fill` style entity |
| `edgeEffect` | string | iOS 26 scroll-edge effect for the system background: `soft` (default) or `hard` |
| `hidden` | [boolean](../variables.md#boolean-coercion)/expression | Hide the bar (animated, 0.33 s cubic ease-out) |

The bar's height is added to the screen's bottom safe area, so scroll content gets the matching bottom inset. Above a tab bar when one is shown.

## Light and dark

A screen follows the app's appearance (the host's `userInterfaceStyle`, then the
app's `defaultUserInterfaceStyle`, then the system). `userInterfaceStyle` gives
one screen its own:

```json
{
  "type": "screen",
  "id": "player",
  "content": {
    "userInterfaceStyle": "dark",
    "navigationBar": { "title": "Now playing" },
    "children": [ ]
  }
}
```

It works like iOS `overrideUserInterfaceStyle` on the screen's view controller.
While the screen is shown, everything drawn for it uses that style:

- every `{light, dark}` color and every system color on the screen, and its
  default background;
- its navigation bar: title, bar buttons and their iOS 26 glass, the back
  button (dark glass with a white chevron on a dark screen), the search field;
  on Android the top app bar and its icons;
- the status bar (light content on a dark screen) and, on Android, the system
  bar icons;
- alerts and menus shown by the screen, and sheets and modals presented from
  it, unless the presented screen sets `userInterfaceStyle` itself (UIKit
  passes the presenting controller's traits to the presented one).

Other screens keep their own style. Pushing a dark screen in a light app
switches the bar to dark with the push, and popping back switches it to light
again; an interactive pop that is cancelled keeps the dark bar. Screens pushed
from a dark screen follow the app unless they set `userInterfaceStyle` too.
The tab bar of a `tabBarScreen` keeps the app's style.

Use it for screens whose design is always dark (players, camera, photo
viewers, hero screens) in a light app, or the reverse. Engines before 0.7.10
ignore it and draw the screen in the app's style.

## Status bar

`statusBar` sets the status bar for one screen, over what its colours and
`userInterfaceStyle` would pick:

```json
{
  "type": "screen",
  "id": "viewer",
  "content": {
    "statusBar": "hidden",
    "navigationBar": { "hidden": true },
    "children": [ ]
  }
}
```

| Value | Status bar |
|-------|------------|
| `"default"` | As without it: light content on a dark screen, dark content otherwise (iOS 26 also adapts to what is under it) |
| `"light"` | Light (white) content |
| `"dark"` | Dark content |
| `"hidden"` | Hidden. The safe area at the top stays as it was, so the layout does not jump |

- The bar changes with the transition: a push, pop or presentation fades it from one
  screen's value to the next; an interactive pop that is cancelled keeps the top screen's.
- Each screen's own value counts; a pushed screen without it is `"default"`.
- Any other value is `"default"`. Engines before 0.7.27 ignore `statusBar`.

## Event Triggers

See [actions.md — Event Triggers](../actions.md#event-triggers) for full reference.

| Event | Description |
|-------|-------------|
| `appear` | The screen is built, before its first frame ([when appear runs](../actions.md#when-appear-runs)) |
| `didAppear` | The screen is on top and its presentation transition has finished (viewDidAppear); a `delay` counts from then ([when didAppear runs](../actions.md#when-didappear-runs)) |
| `disappear` | Screen has disappeared (viewDidDisappear) |
| `timer` | Fires once after a `delay` (seconds) |
| `keyboardWillShow`, `keyboardWillHide`, `keyboardWillChangeFrame` | The keyboard moves; `keyboard` holds its frame, duration and curve. See [keyboard events](../actions.md#keyboard-events) |

```json
"onEvent": [
  { "event": "appear", "action": { "type": "executeFunction", "function": "loadData" } },
  { "event": "timer", "delay": 1.5, "action": { "type": "updateVariable", "variableName": "isReady", "value": true } }
]
```

## Example

```json
{
  "type": "screen",
  "content": {
    "navigationBar": {
      "title": "Profile",
      "rightAction": {
        "label": "Edit",
        "action": { "type": "navigation", "nextScreen": "editProfile" }
      }
    },
    "variables": {
      "userName": { "type": "string", "initialValue": "" }
    },
    "inputParameters": {
      "userId": { "type": "string", "required": true }
    },
    "onEvent": [
      { "event": "appear", "action": { "type": "executeFunction", "function": "loadUser" } }
    ],
    "children": [ ]
  }
}
```
