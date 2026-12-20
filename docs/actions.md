# Actions & Events

Actions are triggered by user interactions or lifecycle events.

> **Forwarding events to the host?** See [events.md](events.md) for the `.emit` action and the typed `App8.Instance.subscribe(...)` API. See [analytics.md](analytics.md) for the analytics bus.

## Action Triggers

### Component Actions

```json
{
  "actions": {
    "tap": { "type": "navigation", "nextScreen": "details" }
  }
}
```

A trigger may also list **multiple actions** to run in JSON order:

```json
{
  "actions": {
    "tap": [
      { "type": "emit",       "name": "checkout.started", "payload": { "cart": "{{cartId}}" } },
      { "type": "navigation", "nextScreen": "confirm" }
    ]
  }
}
```

### Trigger Types

| Trigger | Components | When Fired |
|---------|------------|------------|
| `tap` | Button, View | User taps |
| `longPress` | Button, View | User long-presses. A `contextMenu` on the same component replaces it ([context-menu.md](context-menu.md)) |
| `onTextChange` | TextField, TextView | Text value changes |
| `onItemTap` | Collection | Collection item tapped |
| `onRefresh` | Collection | Pull-to-refresh triggered |
| `onLoadMore` | Collection | Pagination threshold reached |
| `onSelectionChange` | Collection | Selection changed |
| `onScrollThreshold` | ScrollView | Scroll crosses a configured threshold |
| `onAnnotationTap` | Map | Map annotation tapped |
| `onRegionChange` | Map | Visible map region changed |
| `onUserLocationUpdate` | Map | User location updated |
| `onVideoReady` | Video | Item is ready to play (before first frame) |
| `onVideoStart` | Video | Playback starts (first time it begins playing) |
| `onVideoPause` | Video | Playback pauses |
| `onVideoComplete` | Video | A non-looping clip plays to its end |
| `onVideoLoop` | Video | A looping clip completes a cycle (overlay `$loopCount`) |
| `onVideoStall` | Video | Playback stalls waiting to buffer |
| `onVideoError` | Video | The item fails to load/decode (overlay `$error`) |
| `onTimeMark` | Video | Playback crosses a configured `marks` time (overlay `$markId`) |

> Every trigger in this table also accepts an `analytics:` map alongside `actions:` — the engine fires the analytics binding regardless of whether `actions` is present. See [`analytics.md`](analytics.md).

---

## Navigation Actions

### Navigate to Screen

```json
{
  "type": "navigation",
  "nextScreen": "profileScreen",
  "params": { "userId": "{{selectedId}}" },
  "presentation": "push"
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `nextScreen` | string | | Screen ID to navigate to |
| `params` | object | | Parameters to pass |
| `presentation` | Presentation | `push` | Presentation style |
| `transition` | Transition | | Custom screen transition — see [transitions.md](transitions.md) |
| `onFailure` | Action / Action[] | | Runs when the screen cannot open: an [anchored popup](transitions.md#anchored-popup) whose anchor is not on screen. Since 0.7.27 |

### Presentation Styles

| Style | Description |
|-------|-------------|
| `push` | Standard navigation push (default) |
| `sheet` | iOS-style bottom sheet with detents |
| `fullScreen` | Full screen modal |
| `formSheet` | Smaller modal (iPad-optimized) |
| `pageSheet` | Page sheet modal |
| `crossDissolve` | Full screen modal with a fade transition |

### Examples

```json
{
  "type": "navigation",
  "nextScreen": "details"
}
```

```json
{
  "type": "navigation",
  "nextScreen": "editProfile",
  "presentation": "sheet"
}
```

```json
{
  "type": "navigation",
  "nextScreen": "fullScreenImage",
  "params": { "imageUrl": "{{item.imageUrl}}" },
  "presentation": "fullScreen"
}
```

### Dismiss Modal

Close the current modal screen.

```json
{
  "type": "dismiss"
}
```

`result` hands a value to the action that opened the modal (its `onResult`), and
`count` closes more than one modal level: see
[Result from a modal](navigation.md#result-from-a-modal) (0.7.27).

#### Dismiss, then navigate

In one action list, a `navigation` after `dismiss` waits until the modal has
finished dismissing, then runs from the **presenting** screen: a push lands on the
presenting screen's navigation stack, a modal presentation is presented by it, and
`isBack` pops that stack. The result is the same on every platform: the modal goes
away first, then the new screen appears, with no frame where both animate at once.

```json
{
  "actions": {
    "tap": [
      { "type": "dismiss" },
      { "type": "navigation", "nextScreen": "noteDetails", "params": { "noteId": "{{note.id}}" } }
    ]
  }
}
```

Precisely: after a `dismiss`, the list pauses before its next `navigation` action
until the modal is gone, then continues in order with that navigation. Actions
between the two run right away. Run variable updates **before** `dismiss`, and do
not read the modal screen's own variables in the `navigation` or anything after it:
the modal is gone by the time they run. To carry
a value from the modal into the next screen, bind it first with [`with`](#with),
whose values are evaluated once, before the dismissal:

```json
{
  "type": "with",
  "values": { "noteId": "{{draftNote.id}}" },
  "actions": [
    { "type": "dismiss" },
    { "type": "navigation", "nextScreen": "noteDetails", "params": { "noteId": "{{noteId}}" } }
  ]
}
```

### Change a sheet's detents

Gives the sheet the screen is in new [detents](navigation.md#sheet) while it is shown, and
moves it to one of them, as UIKit's `sheetPresentationController.animateChanges` with new
`detents` and `selectedDetentIdentifier`. A sheet that shrinks to a receipt once the
receipt is pushed inside it, or grows back for the next step:

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{ "type": "setSheetDetents", "detents": ["content"] }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `detents` | array | | The sheet's new detents, each as in [navigation's `detents`](navigation.md#sheet) (`"medium"`, `"large"`, a number of points, `"content"` or an expression) |
| `selected` | string / number / expression | | The detent the sheet moves to, one of `detents`. Default: the detent it rests at when that is still listed, else the first |
| `animated` | boolean | `true` | `false`: the sheet takes its new height at once |
| `grabber` | boolean / expression | | Shows (`true`) or hides (`false`) the sheet's grabber in the same change, as setting `prefersGrabberVisible` inside `animateChanges`: it fades with the sheet's move. Not written: the grabber stays as it is |
| `contentOf` | string | | A screen id: a `content` detent is that screen's height instead of the height of the screen on top, while the screen that ran the action is still on top of the sheet. For a sheet that shrinks to the next screen before pushing it, as UIKit code that measures a view controller it has not shown yet (since 0.7.27). Once another screen is on top, or after a change without it, the top screen is measured again |
| `still` | boolean / expression | `false` | `true`: the screen that ran the action is held as it was drawn while the sheet moves to its new detent: it is not laid out again at the new height, it moves with the sheet's top edge and the sheet's bottom edge crops it, as UIKit code that puts a `snapshotView` of the leaving screen in the sheet before `animateChanges`. For a screen that leaves as the sheet shrinks (a list that fades out while the sheet collapses to the next screen). Not written: the screen lays out again at each height as the sheet moves, as a live view in `animateChanges` (what is pinned to its bottom stays on the sheet's bottom edge) |

- It acts on the native sheet (`presentation` `sheet`, `pageSheet` or `formSheet`) the
  screen is in: the sheet's own screen or a screen pushed inside it. On a screen that is in
  no sheet (a root screen, a full-screen modal, a popup or sheet made with a `transition`)
  it does nothing.
- The sheet moves on the system's sheet spring, the screens pushed in it with it; the
  dimming keeps its strength. The dimming is at its full strength at every detent the
  sheet now has: it fades only while the sheet is dragged below the lowest of them, as
  before, so a sheet shrunk to a small detent dims the screen under it as much as it did
  at `large`. Run from a screen's `appear`, the move plays alongside the
  push or presentation that brings the screen in.
- After it, a `content` detent is the height of the screen on top of the sheet's own
  stack, not of the sheet's first screen: a receipt pushed in the sheet sizes it, and the
  sheet follows the screen on top as screens are pushed and popped inside it. Pin the
  screen's last child to its bottom, as for [a sheet as tall as its
  content](navigation.md#sheet-as-tall-as-its-content).
- The person can still drag the sheet between the new detents; a drag down past the
  lowest one dismisses it as before.
- To shrink the sheet to a screen before it is pushed (the list fades out while the sheet
  collapses to the receipt, then the receipt is pushed):
  `[{ "type": "setSheetDetents", "detents": ["content"], "contentOf": "receipt" }, { "type": "wait", "seconds": 0.15, "then": [{ "type": "navigation", "nextScreen": "receipt" }] }]`.
  With `"still": true` the list keeps its layout as the sheet shrinks (its bottom button
  leaves through the sheet's bottom edge instead of riding it up).
- To change the height for the screen under a pushed one, change it before the pop:
  `[{ "type": "setSheetDetents", "detents": ["large"] }, { "type": "navigation", "isBack": true }]`.
  Run after the pop, the action belongs to a screen that is no longer in the sheet and
  does nothing.

```json
{
  "type": "screen",
  "id": "receipt",
  "content": {
    "onEvent": [
      { "event": "appear", "action": { "type": "setSheetDetents", "detents": ["content"] } }
    ]
  }
}
```

Since 0.7.27 on the web renderer; iOS (`animateChanges`) and Android (the bottom sheet's
new anchors) planned. An engine that does not know it skips it (see [unknown action
types](#unknown-action-types)) and the sheet keeps the detents it was opened with; iOS and
Android engines before 0.7.27 reject the screen instead.

### Complete Flow

Finish current flow and navigate to another flow.

```json
{
  "type": "completeFlow",
  "destination": "main"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `destination` | string | Flow ID to navigate to |
| `transition` | Transition | How the destination flow comes in, in place of the flow's own `transition` (see [Flow transitions](navigation.md#flow-transitions)). Since 0.7.27 |

### Select Tab

Switch to a tab in TabBarScreen.

By ID:
```json
{
  "type": "selectTab",
  "tabId": "profile"
}
```

By index:
```json
{
  "type": "selectTab",
  "tabIndex": 2
}
```

| Property | Type | Description |
|----------|------|-------------|
| `tabId` | string / expression | The tab's `id` |
| `tabIndex` | number / expression | The tab's position among the tabs shown (hidden tabs do not count, see [hidden tabs](components/tab-bar-screen.md#hidden-tabs)) |
| `reselect` | boolean | When the tab is already selected, do what a repeated tap on the platform bar does: pop the tab to its root, else scroll its screen to the top ([reselecting](navigation.md#reselecting-the-selected-tab)). Default `false`: selecting the selected tab does nothing. Since 0.7.27 |

A `selectTab` to a hidden tab, or to a tab the tab bar does not have, does
nothing. Engines up to 0.7.26 ignore `reselect`.

A custom tab bar ([`barStyle.component`](components/tab-bar-screen.md#custom-bar-component))
gives its items `reselect: true` so a second tap on a tab behaves as on the
system bar:

```json
{ "type": "selectTab", "tabId": "{{item.id}}", "reselect": true }
```

---

## Variable Actions

### Update Single Variable

```json
{
  "type": "updateVariable",
  "variableName": "count",
  "value": "{{count + 1}}"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `variableName` | string | Variable to update |
| `value` | any/expression | New value |
| `key` | string/expression | Optional. With an `object` variable: set only this key, keep the others. E.g. `"key": "{{product.handle}}"` writes one product's chosen variant into `selectedVariants` |
| `animation` | object | Optional, since 0.7.27 (web; iOS planned). A number goes to the new value through every value between, once per display frame. See [Animated value](#animated-value) |

#### Animated value

With `animation`, a `number` variable does not jump: from its current value to the new one it
takes every value in between, one per display frame, on the descriptor's curve (an
[animation descriptor](animations.md#anatomy) or `{ "id": … }` from the registry; `duration`,
`delay`, `curve` / `cubicBezier` / `spring`). Everything that reads the variable follows it frame
by frame: a count-up label, a progress fill, a position.

`animation.start` (a date-time or milliseconds since 1970, an expression) puts the beginning of
that timeline at an instant: an action run later starts part-way, where the value would be by now,
and one run after the end sets the value. A fill that started when a request was sent, 10 seconds
long, opened 1.5 seconds later shows 15 % at once and goes on from there:

```json
{ "type": "updateVariable", "variableName": "fill", "value": 1,
  "animation": { "duration": 10, "curve": "linear", "start": "{{sentAt}}" } }
```

```json
{ "type": "updateVariable", "variableName": "balance", "value": "{{inbox.balance}}",
  "animation": { "duration": 1, "curve": "easeOut" } }
```

- The variable holds the values on the way, so round where it is shown:
  `"{{formatNumber(round(balance))}}"`. A shape's `progress` bound to it needs no
  `animationDuration` of its own (`0`).
- A value that is not a number (now or next), or no `animation`: set at once.
- Any other write to the variable (another `updateVariable`, a binding) stops the
  animation where it is; a new animated write starts from the current value.
- On a screen variable it stops when the screen closes; an app variable goes on.
- Engines before 0.7.27 set the value at once.

### Increment Number

```json
{
  "type": "incrementVariable",
  "variableName": "count",
  "by": 1
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `variableName` | string | | Variable to increment |
| `by` | number/expression | 1 | Amount to add. Accepts an expression that gives a number, e.g. `"{{line.quantity}}"` |

### Toggle Array Value

Add value if missing, remove if present.

```json
{
  "type": "toggleArrayValue",
  "variableName": "selectedIds",
  "value": "{{item.id}}"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `variableName` | string | Array variable |
| `value` | any/expression | Value to toggle |

For arrays of objects, use `matchBy` to identify entries by key (e.g. `"matchBy": "id"`).

### Append To Array

Append a value to the end of an array variable (no de-duplication).

```json
{
  "type": "appendToArray",
  "variableName": "messages",
  "value": "{{draftText}}"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `variableName` | string | Array variable |
| `value` | any/expression | Value to append |

### Increment Array Item

Adjust a numeric field of the object in an array matched by `matchBy` — one
action for a cart's add, +, − and remove-at-zero.

```json
{
  "type": "incrementArrayItem",
  "variableName": "cart",
  "matchBy": "key",
  "value": { "key": "{{product.handle}}", "title": "{{product.title}}", "unitPrice": "{{product.priceValue}}" },
  "by": 1
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `variableName` | string | | Array variable |
| `matchBy` | string | | Object key that identifies an item |
| `value` | object / any | | The full object (its `matchBy` key matches; appended with `field = by` when missing and `by > 0`) or just the key value |
| `field` | string | `"quantity"` | Numeric field to adjust |
| `by` | number/expression | `1` | Amount to add (negative to decrement); an expression must give a number. An item whose field drops to `0` or below is removed |

Object `value`s may contain `{{expressions}}` at any depth; they resolve when the
action runs.

When the resolved match key is `null` or missing (an object `value` without its
`matchBy` key, or a key expression that resolves to `null`), the action does
nothing: no item is added, adjusted or removed.

### Insert Array Item

Insert a value at a position in an array variable.

```json
{
  "type": "insertArrayItem",
  "variableName": "recentSearches",
  "value": "{{query}}",
  "index": 0
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `variableName` | string | | Array variable |
| `value` | any/expression | | Value to insert. Objects may contain expressions at any depth |
| `index` | number/expression | `0` | Position of the new element. `0` prepends. A negative index counts from the end: `-1` appends, `-2` inserts before the last element. The index is clamped to `[0, count]`, so a large index appends |

### Upsert Array Item

Replace the object whose `matchBy` key equals the value's, or add it when there is
none: a "recently viewed" list, a saved address book, a per-item note.

```json
{
  "type": "upsertArrayItem",
  "variableName": "recentlyViewed",
  "matchBy": "id",
  "value": { "id": "{{photo.id}}", "title": "{{photo.title}}", "viewedAt": "{{now()}}" },
  "position": "start"
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `variableName` | string | | Array variable |
| `matchBy` | string | | Object key that identifies an element |
| `value` | object | | The new element. Its `matchBy` key is the match key |
| `position` | string | `"end"` | Where a new element goes when nothing matches: `"start"` or `"end"` |

- The **first** element whose `matchBy` key equals `value[matchBy]` is replaced by
  `value` exactly: fields of the old element that `value` does not have are dropped,
  and the element keeps its position.
- No match: `value` is inserted at `position`.
- A `null` or missing match key makes the action a no-op (same rule as
  `incrementArrayItem`).

### Remove Array Item

Remove elements by key, or one element by position.

```json
{
  "type": "removeArrayItem",
  "variableName": "tasks",
  "matchBy": "key",
  "value": "{{task.key}}"
}
```

```json
{
  "type": "removeArrayItem",
  "variableName": "recentSearches",
  "index": -1
}
```

| Property | Type | Description |
|----------|------|-------------|
| `variableName` | string | Array variable |
| `matchBy` | string | With `value`: object key that identifies elements |
| `value` | any/expression | With `matchBy`: the key value. **Every** element whose `matchBy` key equals it is removed. An object `value` uses its own `matchBy` key, as in `incrementArrayItem` |
| `index` | number/expression | Remove the element at this position instead. Negative counts from the end (`-1` is the last element). Out of range: no-op |

When both `index` and `matchBy` are present, `index` wins. A `null` or missing
match key, or an `index` out of range, makes the action a no-op.

### Array action rules

These rules hold for `appendToArray`, `insertArrayItem`, `upsertArrayItem`,
`removeArrayItem`, `incrementArrayItem` and `patchArrayItem`:

- On a [query variable](operations.md#changing-items) they change the array in its `data`.
- A variable whose value is `null` (or not set yet) counts as an empty array.
- `matchBy` keys compare the same way in every array action: equal strings, equal
  numbers or equal booleans match.
- Each action writes a new array to the variable once, so readers update once per
  action.

### Update Multiple Variables

```json
{
  "type": "updateMultipleVariables",
  "updates": {
    "isLoading": false,
    "hasError": true,
    "errorMessage": "Failed to load"
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `updates` | object | Key-value pairs to update |

### Reset Variables

Reset variables to initial values.

```json
{
  "type": "resetVariables",
  "scope": "screen"
}
```

Restores each variable to its **initial value** — the value it had right after definition (an `initialValue` expression, datasource or navigation param is restored to what it resolved to then). Variables are never removed; computed variables recompute.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `scope` | Scope | `screen` | Which variables to reset |

### Scope Values

Scopes are relative to the component running the action.

| Value | Description |
|-------|-------------|
| `component` | That component's own local variables |
| `screen` | Its own, every enclosing component's and the screen's variables (everything except app-level) |
| `app` | App-level variables |
| `all` | All of the above |

---

## State Actions

### Set Component State

```json
{
  "type": "setState",
  "stateName": "active",
  "animated": true
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stateName` | string | | State to transition to |
| `animated` | boolean | true | Animate transition |

See [states.md](states.md) for state definitions.

### Seek Video

```json
{ "type": "seekVideo", "component": "intro", "to": 0 }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `component` | string | | The `id` of a `video` component on the screen (an expression is resolved) |
| `to` | number / expression | `0` | Seconds into the clip, clamped to its length |

A playing video goes on from there; a paused one shows that frame and stays paused.
Since 0.7.27; see [position and control](components/video.md#position-and-control).

### Scroll To

Moves a `scrollView` or a `collection` of the screen to its start, its end, an offset or
(a collection) an item.

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{ "type": "scrollTo", "component": "linkList", "to": "end", "animated": true }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `component` | string | | The `id` of a `scrollView` or `collection` on the screen (an expression is resolved) |
| `to` | `"start"` / `"end"` / number / expression | `"start"` | `"start"`: the top (a horizontal one: its leading edge). `"end"`: the bottom (trailing edge). A number: points from the start |
| `item` | expression | | A collection only, instead of `to`: the item to show, compared with each item's identity as [`scrollToItem`](collections.md#scroll-to-an-item) does (the value at `changes.itemId`, else at `id`) |
| `position` | string | `"center"` | With `item`: where it rests, `"center"`, `"start"`, `"end"` or `"visible"` (the least scroll that shows it whole), as `scrollToItem` |
| `offset` | number / expression | `0` | Points added to the resting place |
| `animated` | boolean | `true` | `false`: jumps there |

- The content insets count as content: `"start"` rests at the top inset and `"end"` shows
  the bottom inset (iOS: the content height plus `adjustedContentInset.bottom` minus the
  bounds height). The resting place is held within the scroll range, so a scroll view
  whose content fits does not move.
- It runs once the screen has laid out the changes made before it in the same list: a row
  appended by the action before it is part of the content (iOS: `layoutIfNeeded`, then
  `setContentOffset(_:animated:)`).
- Already there, an `item` the list does not hold, or an `id` that is not a scroll view or
  collection on the screen: nothing happens. A scroll view with `autoScroll` or `zoom`
  ignores it.
- It scrolls along the component's own axis. A finger on the list does not stop it; a glide
  from a drag ends there.

A list that grew under a pinned button scrolls to its end, so the new row shows:

```json
[
  { "type": "appendToArray", "variableName": "links", "value": "{{newLink}}" },
  { "type": "scrollTo", "component": "linkList", "to": "end" }
]
```

Since 0.7.27 on the web renderer; iOS and Android: planned.

---

## Focus Actions

### Focus Specific Component

```json
{
  "type": "focus",
  "target": "emailField"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `target` | string | The id of a text field or text view on the same screen, or a path of ids (`"card.email"`) when the id is used more than once |

The id is looked up on the whole screen, not only under the component whose action runs: a
button outside the field's container can focus it. A path names the field's containers
from any of them down, or from the screen. When no field or more than one field matches, the
action does nothing (the engines log it). Before 0.7.27, iOS looked up an id only among the
children of the acting component.

A `focus` from a screen's `appear` event or an early timer works on a modal that is still
coming in (a popup, a sheet): the engine gives the focus as soon as the platform lets it,
at the latest when the presentation ends, so the keyboard comes up with the modal. Since 0.7.27.

A `focus` on a screen that is being pushed in (from its `appear` or a timer that fires
during the push) takes effect at once: the keyboard comes up alongside the push, as UIKit
raises it for a field that becomes first responder in `viewWillAppear`. For a keyboard that
comes up after the screen has arrived (UIKit's `viewDidAppear`), focus the field from the
screen's `didAppear` event:

```json
"onEvent": [{ "event": "didAppear", "action": { "type": "focus", "target": "email" } }]
```

A screen that is popped or dismissed lets its field go as the transition starts, so the
keyboard goes down with it. During a back swipe (iOS) the keyboard of the screen the finger
pops follows the finger: it sinks by the swipe's progress, rises back with a cancelled swipe
and leaves with a finished one. The web renderer since 0.7.27 (an earlier 0.7.27 web build
held a focus during a push until the push had landed).

### Focus Next

Move focus to next focusable component.

```json
{
  "type": "focusNext"
}
```

### Focus Previous

Move focus to previous focusable component.

```json
{
  "type": "focusPrevious"
}
```

### Dismiss Keyboard

Hide the keyboard.

```json
{
  "type": "dismissKeyboard"
}
```

---

## Feedback & System Actions

### Show Alert

Present a native alert.

```json
{
  "type": "showAlert",
  "alertTitle": "Delete item?",
  "alertMessage": "This cannot be undone.",
  "alertActions": [
    { "title": "Cancel", "style": "cancel" },
    { "title": "Delete", "style": "destructive", "action": { "type": "executeFunction", "function": "deleteItem" } }
  ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `alertTitle` | string | Alert title |
| `alertMessage` | string | Alert body text |
| `alertActions` | AlertAction[] | Buttons (`title`, `style`, optional `action`: one action or a list, run in order, optional `data`). A single object is read as a list of one |

`style` is one of `default`, `cancel`, `destructive`. `alertTitle`, `alertMessage` and
each `title` may be expressions.

`preferred: true` on one button makes it the alert's preferred button (UIKit's
`preferredAction`): iOS 26 fills it with the tint colour and draws its title semibold
in white; Return on a hardware keyboard chooses it. Only the first preferred button
counts; with `style: "cancel"` it is ignored. Since 0.7.27; earlier engines draw it as a
plain button.

**Buttons from a list.** An entry with `data` (an expression that gives an array) makes one
button per element, in order, with `item` (the element) and `index` (from 0) in scope for
its `title` and `action`, as in a collection's template. It can stand beside fixed
buttons. An empty or missing array makes none; when no button is left, the alert shows OK.
Since 0.7.27; earlier engines show one button with the `title` as written.

```json
{
  "type": "showAlert",
  "alertTitle": "Call",
  "alertActions": [
    { "data": "{{phones}}", "title": "{{item.label}}", "action": { "type": "openURL", "url": "tel:{{item.number}}" } },
    { "title": "Cancel", "style": "cancel" }
  ]
}
```

**Action sheet.** `"style": "actionSheet"` shows the buttons as an action sheet that
points at a component: `anchor` `{ "component": "<id>" }` (an expression is resolved),
else the component that ran the action. iOS 26 draws it as a popover beside that
component (`UIAlertController` `.actionSheet` with the popover's source view); earlier
iOS and a component that is not on screen show the sheet from the bottom. The popover
goes above the component when it fits, else beside it, else below; it draws no `cancel`
button: a tap outside closes it and runs that button's action. The popover is glass:
the card and its arrow (a right-angled triangle pointing at the component) are one shape
tinted by what lies behind them, the buttons are capsules that darken the glass, their
titles in the system font's medium weight (black, a `destructive` one in the system
red), and a soft shadow lies all round. The web renderer draws the same popover. Since
0.7.27; earlier engines show an alert.

`"anchor": "none"` presents the sheet with no source view. iOS 26 on an iPhone then draws
it as a card centred in the safe area, like an alert (320 pt wide, corner 34): the title
and message on top, every button stacked as a 48 pt capsule (8 pt apart, 16 pt around),
the `cancel` button last wherever it is listed, the screen dimmed behind it. A tap
outside runs the `cancel` button's action. A sheet whose component is not on screen is
drawn the same way. Web: done; iOS: planned (present without a source view).

```json
{
  "type": "showAlert",
  "style": "actionSheet",
  "anchor": { "component": "callButton" },
  "alertActions": [
    { "data": "{{phones}}", "title": "{{item.label}}", "action": { "type": "openURL", "url": "tel:{{item.number}}" } },
    { "title": "Cancel", "style": "cancel" }
  ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `style` | string | `"alert"` (default) or `"actionSheet"` |
| `anchor` | object / string | Action sheet: `{ "component": "<id>" }`, the component it points at, or `"none"`: no source view, a centred card. Default: the component that ran the action |

### Haptic

Trigger haptic feedback.

```json
{
  "type": "haptic",
  "hapticStyle": "success"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `hapticStyle` | string | `light`, `medium`, `heavy`, `success`, `warning`, `error`, `selection` |

### Request Review

Ask the system for its app review prompt.

```json
{ "type": "requestReview" }
```

No properties. The system decides whether the prompt shows: it limits how
often an app may ask, and in apps from TestFlight or in development it may show
nothing at all. So never tell the person that a prompt is coming, and do not
wait for an answer; the action has no result. Ask after a moment that went
well (an order received, a goal reached), not on launch.

- iOS: `AppStore.requestReview(in:)` for the active window scene.
- Android: Google Play's in-app review (planned).
- Web renderer: nothing is shown; the request is logged.

Since 0.7.27.

### Copy to Clipboard

Puts text on the system clipboard. The actions after it in the list run as usual
(a "Copied" label, a `wait` that hides it again):

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{ "type": "copyToClipboard", "value": "{{code}}" }
```

| Property | Type | Description |
|----------|------|-------------|
| `value` | expression | The text to copy. A number or boolean is copied as its text; an empty or missing value leaves the clipboard as it is |

| Platform | What it does |
|----------|--------------|
| iOS | `UIPasteboard.general.string` |
| Web renderer | `navigator.clipboard.writeText` (a page without clipboard access copies nothing) |

### Read the Clipboard

Reads the system clipboard: its text, a web link and a picture. Like `request`, it runs
after the rest of the action list, and its callbacks are dropped when the screen is gone.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{
  "type": "readClipboard",
  "onSuccess": [ { "type": "updateVariable", "variableName": "pasted", "value": "{{clipboard.url ?? clipboard.text}}" } ],
  "onError": [ { "type": "showAlert", "alertTitle": "Nothing to paste" } ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `check` | boolean/expression | `true`: only tells which kinds the clipboard holds, without reading them (no paste prompt). Default `false` |
| `onSuccess` | Action[] | Runs with `clipboard` in scope |
| `onError` | Action[] | Runs with `error` (`code`, `message`) in scope |

`clipboard` after a read:

| Key | Value |
|-----|-------|
| `text` | The text, or `null` |
| `url` | A web link (http or https): the clipboard's link, or the text when it is one link and nothing else; else `null` |
| `image` | A picture on the clipboard, stored as a [photo](photos.md#photo-references) (`photo://` reference); else `null`. The file never goes into a variable |

With `check: true`, `clipboard` is `{ "hasText", "hasUrl", "hasImage" }` (booleans); `hasUrl` is
also true for a text that looks like a web link.

`error.code` is `empty` (nothing on the clipboard) or `denied` (the person did not allow it, or
the platform gives no access).

| Platform | What it does |
|----------|--------------|
| iOS | `UIPasteboard.general`. Reading another app's clipboard shows the system's paste prompt by itself; "Don't Allow" ends in `denied`. `check` uses `hasStrings` / `hasURLs` / `hasImages` and `detectPatterns` (`probableWebURL`), which show no prompt. The picture is stored as JPEG (longest side 1600, quality 0.8) |
| Web renderer | `navigator.clipboard.read` (text only where the browser reads text only); the browser asks by itself. A browser cannot look without reading: `check` reads when the page already may, and ends in `denied` otherwise |

### Import an Image

Loads a picture from an `http` or `https` address into the [photo store](photos.md): `onSuccess`
gets `photo`, whose reference operations can send as a file ([sending files](operations.md#sending-files)). Like
`request`, it runs after the rest of the action list.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{
  "type": "importImage",
  "url": "{{product.imageUrl}}",
  "maxDimension": 1200,
  "resultVariable": "picked",
  "onSuccess": [ { "type": "runOperation", "operation": "uploadAvatar", "params": { "file": "{{photo.ref}}" } } ],
  "onError": [ { "type": "showAlert", "alertTitle": "The picture could not be loaded" } ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `url` | string/expression | The picture's address. Only `http` and `https` |
| `maxDimension`, `quality`, `aspectRatio` | number/expression | As [`capturePhoto`](photos.md#capturephoto): longest side (default 1600), JPEG quality (default 0.8), centre crop |
| `resultVariable` | string | Receives the `photo://` reference |
| `onSuccess` | Action[] | Runs with `photo` in scope: `ref`, `width`, `height`, `createdAt`, `source` (`"url"`) |
| `onError` | Action[] | Runs with `error` (`code`, `message`) in scope |

- Only pictures: a response that is not an image, or that does not decode as one, ends in `notAnImage`.
- At most 25 MB: a larger body ends in `tooLarge` (the download stops there).
- Without the app's credentials: no cookies, no stored credentials, no app headers.
- File bodies keep their rule: a variable holds the reference, never the picture.

`error.code`: `invalidURL` (not http or https), `notAnImage`, `tooLarge`, `network` (the address
did not answer, answered with an error status, or, on the web, does not allow other pages to read it).

### Share

Opens the system share sheet with a link, text and pictures.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{
  "type": "share",
  "items": [
    { "url": "{{inviteLink}}" },
    { "text": "Join the list" },
    { "image": "{{coverURL}}" }
  ],
  "onSuccess": { "type": "updateVariable", "variableName": "shared", "value": true },
  "onCancel": []
}
```

| Property | Type | Description |
|----------|------|-------------|
| `items` | Item[] | What to share, in order. Each item is one of `{ "url" }` (a link), `{ "text" }`, `{ "image" }` (an `https` URL or an asset name), `{ "video" }` (a `video://` reference of [`captureVideo`](photos.md#capturevideo); any other value is left out). Expressions work in every value; an item whose value is empty is left out |
| `onSuccess` | Action \| Action[] | Runs when the person shared (picked a target and it finished) |
| `onCancel` | Action \| Action[] | Runs when the sheet closed without sharing |

The rest of the action list continues straight away, like `request`. Nothing opens when
no item has a value.

| Platform | What it does |
|----------|--------------|
| iOS | `UIActivityViewController` over the top screen; pictures are loaded first (a picture that does not load is left out) |
| Web renderer | `navigator.share` where the browser has it (pictures as files when it can share files); elsewhere the first link (else the text) is copied to the clipboard and `onSuccess` runs |

### Flight

A picture of a component flies above the screen to another component's frame, or in place,
then is removed. The behaviour is in [animations.md](animations.md#flight).

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{ "type": "flight", "from": "wishCover", "to": "profileTabIcon", "duration": 0.6, "curve": "easeIn", "hideSource": true }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `from` | string | | The `id` of the component whose picture flies (an expression is resolved); inside a list, the instance in the item that ran the action; looked up on this screen, then on the screens under it (a sheet's presenter); hidden instances are skipped, alpha 0 ones count after the seen ones (a waypoint) |
| `to` | string / object | | The `id` of a component to land on (the picture fits inside its frame, aspect kept), or a frame `{ "x", "y", "width", "height" }` in screen points; none: it stays at `from`'s frame |
| `duration` | number | `0.4` | Seconds |
| `delay` | number | `0` | Seconds before it starts |
| `curve` | string | `"easeInOut"` | `linear`, `easeIn`, `easeOut` or `easeInOut`; or give `cubicBezier`, `spring`, or a whole `animation` descriptor, as in [animations.md](animations.md#anatomy) |
| `scaleTo` | number / object | `1` | Scale at the end, on top of the fit; `{ "min", "max" }` draws one per run |
| `rotateTo` | number / object | `0` | Degrees at the end, clockwise; `{ "min", "max" }` draws one per run |
| `opacityTo` | number | `1` | Opacity at the end, 0 to 1 |
| `hideSource` | boolean | `false` | Hide the component itself while its picture flies; it shows again when the picture is removed |
| `cornerRadiusTo` | number | | Corner radius it lands with, in points as drawn; none: the `to` component's, else its own. It starts with the source's |
| `path` | object | | `{ "control": { "x", "y" } }`: fly along a quadratic curve whose control point is this offset (points) from the straight path's midpoint; none: straight |
| `seed` | integer | | Draws the ranges from this seed, so every run is the same |
| `onComplete` | action / array | | Runs after it lands and the picture is removed |

Since 0.7.27 on the web renderer; iOS and Android: planned.

### Snapshot

Draws a component as it is now into a picture file: a card to share, a code to save.

> Since 0.7.27. iOS is planned; the web renderer and Android answer `onError` with
> `reason: "unsupported"`.

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{
  "type": "snapshot",
  "target": "shareCard",
  "scale": 3,
  "format": "png",
  "onSuccess": [
    { "type": "share", "items": [ { "image": "{{result.url}}" } ] }
  ],
  "onError": [ { "type": "updateVariable", "variableName": "snapshotFailed", "value": true } ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `target` | string | The `id` of the component to draw, on the current screen |
| `scale` | number/expression | Pixels per point, 1 to 3. Default: the screen's scale |
| `format` | string | `"png"` (default, keeps transparency) or `"jpeg"` (no transparency, smaller) |
| `onSuccess` | Action \| Action[] | Runs with `result`: `url` (the picture file), `width` and `height` (pixels) |
| `onError` | Action \| Action[] | Runs with `reason` (also as `error.code`): `notFound` (no visible component with that id), `empty` (it has no size), `unsupported` (this engine cannot draw one), `failed` |

Like `request`, it runs after the rest of the action list.

- It draws the component and its children as they are on screen at that moment,
  also the parts a parent clips (a long card inside a scroll view comes out whole),
  without what lies behind it or over it.
- Secure text fields and video frames come out empty; maps and web views may too.
- `result.url` is a temporary file of the app, kept until the app quits. The
  `image` item of [`share`](#share), [sending files](operations.md#sending-files) in
  operations, and saving to Photos take it. Store it nowhere: it is gone next time.

| Platform | What it does |
|----------|--------------|
| iOS | `UIGraphicsImageRenderer` over the component's layer (`drawHierarchy` where it is on screen), written to the caches folder |
| Web renderer | Nothing is drawn: `onError` with `reason: "unsupported"` |

### Wait

Runs `then` after a delay. The rest of the list does not wait.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{ "type": "wait", "seconds": 2, "id": "copied", "then": [
  { "type": "updateVariable", "variableName": "copied", "value": false }
] }
```

| Property | Type | Description |
|----------|------|-------------|
| `seconds` | number / expression | The delay. Negative or missing is 0 (the next turn of the run loop) |
| `then` | Action \| Action[] | Runs when the delay is over, in the scope the `wait` ran in |
| `id` | string | Optional. A `wait` with the same `id` on the same screen that is still waiting is stopped and starts again: tapping "Copy" twice hides the label 2 seconds after the second tap |
| `scope` | string | `"screen"` (default): the `wait` ends with its screen. `"app"`: `then` runs when the screen that started it has closed, with the values the action had when it started; an `id` then names the wait across the app. Since 0.7.27 |

A `wait` ends with its screen: when the screen closes before the delay is over, `then`
does not run.
With `"scope": "app"` it does not: `then` runs all the same, with the limits of an
[app-scope request](#request): only app work there (app variables, `runOperation`,
`request`, `emit`, `haptic`), and it ends without running when the app's session ends
(an account change). A screen reminder that outlives the screen:

```json
{ "type": "wait", "seconds": 30, "scope": "app", "id": "sync", "then": { "type": "runOperation", "operation": "syncNotes" } }
```

### Open URL

Open a URL. `url` supports expressions.

```json
{
  "type": "openURL",
  "url": "https://example.com/{{slug}}",
  "urlPresentation": "sheet"
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `url` | string/expression | | URL to open |
| `urlPresentation` | string | `external` | `external` (system handler), `sheet`, or `fullScreen` (in-app Safari) |
| `returnURL` | string/expression | | Since 0.7.27: makes this a [web flow](#web-flow-with-a-return), the address the site sends the user back to |
| `onReturn` | action(s) | | Web flow: runs when the site sends the user back, with `returned` in scope |
| `onCancel` | action(s) | | Web flow: runs when the user closes it |

An `http` or `https` URL whose host is in the app's `linkHosts` and whose path
matches one of its [`routes`](routes.md) opens that route inside the app
instead (since 0.7.27). Every other URL opens as described above.

#### Web flow with a return

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines open the
> page and never run `onReturn` or `onCancel`.

A web flow is a site page the user finishes something on (pays, signs in, confirms) and
that then sends them back to the app. With `returnURL` the page opens in the app (a sheet;
`fullScreen` if asked), and the address it sends the user back to closes it and runs
`onReturn`:

```json
{
  "type": "openURL",
  "url": "{{payment.pageURL}}",
  "urlPresentation": "sheet",
  "returnURL": "https://example.com/paid",
  "onReturn": [
    { "type": "updateVariable", "variableName": "receipt", "value": "{{returned.query.receipt}}" },
    { "type": "navigation", "nextScreen": "thanks" }
  ],
  "onCancel": { "type": "showAlert", "alertTitle": "Payment not finished" }
}
```

- **The return.** A link counts when it is `returnURL` itself, or starts with it followed
  by `/`, `?` or `#` (with a `returnURL` that ends in one of these, any link that starts
  with it). Only while this flow is open: the flow closes, the link opens nothing else, and
  `onReturn` runs with `returned`:
  `{ "url": "<the whole link>", "query": { "<name>": "<value>" } }`. Values are text, as
  they came (decoded), never evaluated; a name given twice keeps the last value.
- **Cancel.** `onCancel` runs when the user closes the flow, and at once when `url` is not
  an `http(s)` address or `returnURL` is empty. Only one flow is open at a time: a second
  one runs its own `onCancel` at once and the first stays.
- **A URL still on its way.** When `url` is empty the flow opens with a spinner and loads
  the page as soon as the expression has a value (an app or screen variable another call is
  filling).
- **Callbacks** run only while the screen that opened the flow is there (a closed screen's
  flow still takes its link). When the app's session ends
  ([account change](variables.md#persisted-variables)) the flow closes and nothing runs.
- **Where links come from.** iOS: a `returnURL` with its own scheme (`myapp://paid`) uses
  the system's web sign-in sheet, which sees the return itself; an `https` one uses the
  in-app browser, and the host hands the link over with `open(link:)` as for any link
  ([routes.md](routes.md)). Web renderer: the host hands it to `AppRuntime.open(link)`.

### Open Route

Navigate by one of the app's [`routes`](routes.md), as a link to that path
would.

```json
{ "type": "openRoute", "path": "/items/{{item.id}}" }
```

| Property | Type | Description |
|----------|------|-------------|
| `path` | string/expression | Path, with an optional query string. A path no route matches does nothing |

### Flow

Shows the first step of one of the app's [`flows`](flows.md) whose `when` is true,
or runs the flow's `done` when no step is left. Since 0.7.27.

```json
{ "type": "flow", "flow": "setup", "from": "name" }
```

| Property | Type | Description |
|----------|------|-------------|
| `flow` | string | The id of a flow in `app.json` `flows` |
| `from` | string | A step id: only the steps after it are looked at |

### Request Notification Permission

Ask the user for permission to send notifications (the system prompt), then run
`onGranted` or `onDenied`. The prompt shows only the first time; after the user
has answered, the action answers at once with the stored choice (iOS and
Android don't ask twice). The rest of the action list continues straight away,
like `request`: put what depends on the answer in `onGranted` / `onDenied`.

```json
{
  "type": "requestNotificationPermission",
  "onGranted": [
    { "type": "toggleArrayValue", "variableName": "remindedIds", "value": "{{item.id}}" },
    { "type": "haptic", "hapticStyle": "success" }
  ],
  "onDenied": []
}
```

| Property | Type | Description |
|----------|------|-------------|
| `onGranted` | Action \| Action[] | Runs when notifications are allowed (now, or earlier) |
| `onDenied` | Action \| Action[] | Runs when the user declines (now, or earlier) |

| Platform | What it does |
|----------|--------------|
| iOS | `UNUserNotificationCenter.requestAuthorization(options: [.alert, .sound, .badge])` when the status is `.notDetermined`; otherwise reads the current status. Provisional and ephemeral count as granted. Registering for remote pushes is up to the host |
| Android | 13+ (API 33): the `POST_NOTIFICATIONS` runtime permission dialog (the engine's manifest declares the permission). Older versions: granted when `NotificationManagerCompat.areNotificationsEnabled()` |
| Web renderer | A simulated system prompt drawn the platform's way; the answer is kept per app (`app8:<appId>:permission.notifications` in `localStorage`) |

To remember a per-item answer, write to a persisted app
variable in `onGranted` (see [variables.md → Persisted Variables](variables.md#persisted-variables)).

### Request Permission

Asks for one permission with the system prompt, then runs `onSuccess` or `onError`.
The rest of the action list continues straight away, like `request`.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{
  "type": "requestPermission",
  "permission": "contacts",
  "onSuccess": { "type": "navigation", "nextScreen": "findFriends" },
  "onError": { "type": "updateVariable", "variableName": "contactsRefused", "value": "{{error.code}}" }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `permission` | string | `notifications` or `camera` (the engine's own), or a name the host handles: `contacts`, `photos`, `microphone`, … |
| `onSuccess` | Action \| Action[] | Runs when the permission is given, now or earlier |
| `onError` | Action \| Action[] | Runs when it is not, with `error` in scope: `error.code` is `denied` (refused now or earlier) or `unavailable` (the host does not handle it or declares no usage text, or the device has no such thing); `error.message` is for developers |

- The prompt shows only while [`system.permissions`](variables.md#system-values) says
  `notDetermined`. After an answer the action answers at once with it; to change a
  refusal the user goes to Settings ([`openSettings`](#open-settings)).
- **Who asks.** The engine asks for notifications and the camera. Every other name goes
  to the host ([permissions from the host](host-integration.md#permissions-from-the-host)),
  which shows the system prompt and answers; without that, `onError` runs at once with
  `unavailable` and a message that names what the host lacks.
- **Usage texts.** The camera prompt shows the host's usage text; without one the camera
  is never asked for (`unavailable`). Notifications need none.

| Platform | What it does |
|----------|--------------|
| iOS | `UNUserNotificationCenter` and `AVCaptureDevice` (video, with `NSCameraUsageDescription` in the host's `Info.plist`); every other name through the data source's `App8PermissionSource`. The engine uses no contacts, photo library or microphone API, so a host needs those usage texts only if it handles them |
| Web renderer | Notifications and camera: a simulated system prompt drawn the platform's way, the answer kept per app (`app8:<appId>:permission.<name>` in `localStorage`); the camera's text from the host's `permissionTexts`. Every other name through `AppRuntime.permissionSource`; the dev tools set one that simulates the device the same way |

`requestNotificationPermission` stays as it is: it is `requestPermission` with
`notifications`, with `onGranted` / `onDenied`.

### Open Settings

Opens the app's page in the system Settings app, where the user can change a
permission. Back in the app, [`system.permissions`](variables.md#system-values) has
the new values.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{ "type": "openSettings" }
```

| Platform | What it does |
|----------|--------------|
| iOS | `UIApplication.openSettingsURLString` |
| Web renderer | The host's `openSettings` hook; without one nothing happens |

### Capture Photo

`capturePhoto` opens the camera or the photo library, stores the photo on the device
and returns a `photo://` reference to keep in a persisted variable and show in an
`image`; `deletePhoto` removes one. Full reference: [photos.md](photos.md).

```json
{
  "type": "capturePhoto",
  "source": "camera",
  "camera": "front",
  "aspectRatio": 1,
  "resultVariable": "avatar",
  "onCancel": [],
  "onError": { "type": "updateVariable", "variableName": "photoError", "value": "{{error.code}}" }
}
```

```json
{ "type": "deletePhoto", "ref": "{{avatar}}" }
```

---

## Function Actions

### Execute Backend Function

Invoke a named function by reference.

```json
{
  "type": "executeFunction",
  "function": "submitForm",
  "params": {
    "email": "{{email}}",
    "password": "{{password}}"
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `function` | string | Function name |
| `params` | object | Parameters to pass |

> **Engine support**: `executeFunction` is a **no-op in the core engine** — it is reserved for higher-level delivery SDKs (e.g. the cloud SDK) that wire function names to real handlers. If you only use App8Engine directly, this action does nothing. **To trigger host-side logic, use [`emit`](events.md)** — it dispatches a typed event to the host event bus, which is the supported integration point. See [host-integration.md](host-integration.md).

---

## Control Flow Actions

### forEach

Run nested actions once per element of an array.

```json
{
  "type": "forEach",
  "items": "{{selectedTasks}}",
  "as": "task",
  "index": "i",
  "actions": [
    { "type": "incrementArrayItem", "variableName": "tasks", "matchBy": "key", "value": { "key": "{{task.key}}" }, "field": "count", "by": 1 }
  ]
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `items` | expression | | The array to walk |
| `as` | string | `"item"` | Name of the current element inside `actions` |
| `index` | string | | Optional name of the current position (0-based) inside `actions` |
| `actions` | Action / Action[] | | Actions to run for each element |

- `items` is evaluated **once**, before the first iteration. Actions that change the
  source variable during the loop do not add, skip or repeat iterations.
- Iterations run in order. Each iteration runs its `actions` like an action list,
  to the end, before the next iteration starts. Asynchronous actions (such as
  [`request`](#request)) start in their iteration and do not hold up the next one.
- The element and index names shadow outer names of the same name (an `item` from a
  collection, a screen variable) inside the nested actions only. They are read-only:
  variable actions still write to real variables.
- `null` or a non-array `items` runs nothing. An empty array runs nothing.
- `forEach` can be nested; give the inner loop a different `as`.

### with

Bind names for nested actions.

```json
{
  "type": "with",
  "values": { "book": "{{item.book}}", "count": 1 },
  "actions": [
    { "type": "upsertArrayItem", "variableName": "readingList", "matchBy": "key", "value": { "key": "{{book.id}}", "title": "{{book.title}}", "count": "{{count}}" } }
  ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `values` | object | Names and their values. Values are literals or expressions; objects and arrays resolve expressions at any depth, and a whole-string expression keeps its type |
| `actions` | Action / Action[] | Actions that run with `values` in scope |

`values` is evaluated **once**, against the current scope, before the first nested
action runs. Inside `actions` the names shadow outer names of the same name; outside
`with` they do not exist. Like loop names they are read-only.

`with` lets one reusable action list receive different inputs at each place it is
used: a [prefab](prefabs.md) param supplies the list once, and each call site wraps
it in a `with` that binds the names the list reads.

### if

Run one of two action lists depending on a condition.

```json
{
  "type": "if",
  "condition": "{{selectedSize != null}}",
  "then": [ { "type": "haptic", "style": "success" } ],
  "else": [ { "type": "navigation", "nextScreen": "sizePicker", "presentation": "sheet" } ]
}
```

| Property | Type | Description |
|----------|------|-------------|
| `condition` | expression → [boolean](variables.md#boolean-coercion) | Evaluated **once**, when the `if` action runs |
| `then` | Action / Action[] | Actions to run when `condition` is true |
| `else` | Action / Action[] | Optional. Actions to run when `condition` is false |

- The condition follows the DSL's [boolean coercion](variables.md#boolean-coercion), like
  every other boolean: `true`, a non-zero number, `"true"`, `"1"` and non-empty arrays or
  objects are true; any other string (including `"M"`) is false. Compare strings
  explicitly: `{{selectedSize != null}}`. A condition that cannot be evaluated runs `else`.
- Exactly one branch runs (or none, when the condition is false and there is no `else`).
  The chosen branch runs like an action list, in order, in the current scope: loop
  names from [`forEach`](#foreach) and names from [`with`](#with) stay visible.
- Changing a variable the condition reads, from inside a branch, does not re-run the
  `if` or switch branches.
- `if` nests inside `forEach`, `with` and other `if` actions, and they nest inside it.
- Inner actions keep their own analytics and event semantics: an `emit` in a branch
  emits exactly as it would outside the `if`. The `if` itself emits nothing.
- Engines released before `if` reject the screen that contains it (iOS and Android: a
  decode error; the web renderer skips the action). Engines from this release on skip
  action types they do not know (see [Unknown action types](#unknown-action-types)).

---

## Network Actions

### request

Make an HTTP request from the DSL.

```json
{
  "type": "request",
  "method": "DELETE",
  "url": "https://api.example.com/v1/items/{{item.id}}",
  "headers": { "Accept": "application/json" },
  "body": { "note": "{{note}}" },
  "resultVariable": "lastResponse",
  "onSuccess": [
    { "type": "removeArrayItem", "variableName": "items", "matchBy": "id", "value": "{{item.id}}" }
  ],
  "onError": [
    { "type": "updateVariable", "variableName": "errorMessage", "value": "{{response.body.message}}" }
  ]
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `method` | string | `"GET"` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `url` | string/expression | | Absolute `https://` or `http://` URL. Interpolates like `openURL` |
| `headers` | object | | Header names and values. Values accept expressions |
| `body` | any | | JSON body: an object, an array or an expression. Objects and arrays resolve expressions at any depth. Sent as `application/json`. A file or a form: see [sending files](operations.md#sending-files) |
| `resultVariable` | string | | Variable that receives the `response` object |
| `onSuccess` | Action / Action[] | | Runs after a 2xx response |
| `onError` | Action / Action[] | | Runs after any other status, a network failure, a timeout or a host rejection |
| `progressVariable` | string | | Variable that follows the call from `0` to `1`: the share of the body sent so far, `1` when the answer has arrived. Since 0.7.27 |
| `scope` | string | `"screen"` | `"screen"`: the callbacks end with the screen that started the call (the lifetime rule below). `"app"`: the call and its callbacks go on when that screen is gone. Since 0.7.27 |
| `id` | string | | A name for the call, for [`cancelRequest`](#cancelrequest). A call with the same `id` that is still running is cancelled when this one starts. Since 0.7.27 |
| `session` | string | | `"none"`: the call goes out while the session is closed, between the host's `endSession` and `startSession` (sign-in). Other calls wait for the next session. See [account change](host-integration.md#account-change). Since 0.7.27 |

**The `response` object.** While `onSuccess` or `onError` run, `response` is in scope:

| Field | Type | Description |
|-------|------|-------------|
| `response.status` | number | HTTP status code. `0` for a network failure, a timeout or a host rejection |
| `response.body` | any | The body parsed as JSON; the raw string when it is not JSON; `null` when empty or when there was no response |
| `response.headers` | object | Response headers, names lowercased (`response.headers["content-type"]`). `{}` when there was no response |

`resultVariable` receives the same object, written before `onSuccess` / `onError`
run. It follows the [`updateVariable`](#update-single-variable) rules for which
variable it writes.

Rules:

- **Success** is a 2xx status. Everything else is an error, including 3xx that
  are not followed, 4xx, 5xx and status `0`. Redirects are followed.
- **Body.** `GET` requests send no body (a `body` on a `GET` is ignored). For the
  other methods, a present `body` is serialized as JSON and the engine sets
  `Content-Type: application/json`.
- **Timeout** is 30 seconds. A timeout is an error with status `0`.
- **Asynchronous.** `request` starts the request and the rest of the action list
  continues immediately, without waiting for the response. Put actions that depend
  on the response in `onSuccess` / `onError`.
- **Lifetime.** `onSuccess` and `onError` run only while the screen that started the
  request is still alive (on a navigation stack or presented). When the screen has
  been removed, the callbacks are dropped, and so is a `resultVariable` write to a
  screen or component variable. A `resultVariable` that is an **app** variable is
  always written, even when the screen is gone. Other work that must outlive the
  screen belongs in the host: [`emit`](events.md) an event instead, or use
  `"scope": "app"`.
- **App scope** (since 0.7.27). With `"scope": "app"` the call goes on when the screen
  that started it is gone, and `resultVariable`, `progressVariable`, `onSuccess` and
  `onError` still run, with the values the action had when it started. Only app work
  belongs there: app variables, [`runOperation`](operations.md#runoperation),
  `request`, `emit`, `haptic`. A screen variable written there is not on screen any
  more; the [linter](#request-lint) reports one. Several calls run at once, each on its
  own. An app-scope call ends, without running its callbacks or writing anything,
  when the app's session ends: the host's `App8.endSession()` at an account
  change ([account change](host-integration.md#account-change)). Calls do not go
  on after the app is closed: there is no background upload.
- **Progress** (since 0.7.27). `progressVariable` is set to `0` when the call starts,
  grows while the body is sent (a file upload shows its progress), and is `1` when the
  answer arrives, before `onSuccess` or `onError`. A call without a body goes from `0`
  to `1`. A cancelled call leaves it where it was.
- **Host hook.** Before it is sent, every request goes through the host's
  `prepareRequest` hook, which can add authorization, rewrite the URL or reject the
  request (an error with status `0`). See
  [host-integration.md](host-integration.md#http-requests-from-the-dsl).
- Never put secrets (API keys, tokens) in the bundle; the host adds them in
  `prepareRequest`.

An upload that goes on when its screen closes, with its progress in an app variable:

```json
{
  "type": "request",
  "method": "PUT",
  "url": "https://api.example.com/v1/notes/{{note.id}}/picture",
  "body": { "file": "{{photo.ref}}", "contentType": "image/jpeg", "image": { "shorterSide": 1500, "quality": 0.9 } },
  "scope": "app",
  "id": "upload-{{note.id}}",
  "progressVariable": "uploadProgress",
  "onSuccess": { "type": "patchArrayItem", "variableName": "notes", "matchBy": "id", "value": "{{note.id}}", "set": { "picture": "{{response.body.url}}" } },
  "onError": { "type": "updateVariable", "variableName": "uploadFailed", "value": true }
}
```

<a id="request-lint"></a>
The linter reports an app-scope `request` or `wait` whose callbacks write a screen
variable, navigate or change the screen (`navigation`, `dismiss`, `setState`, `focus`).

### cancelRequest

Stops a running `request` by its `id`. Its `onSuccess` and `onError` do not run, its
`resultVariable` is not written and its `progressVariable` stays where it was.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip it.

```json
{ "type": "cancelRequest", "id": "upload-{{note.id}}" }
```

| Property | Type | Description |
|----------|------|-------------|
| `id` | string/expression | The `id` of the request. No running request with it: nothing happens |

### reloadDatasource

Fetch a datasource again and update every variable bound to it.

```json
{
  "type": "reloadDatasource",
  "source": "datasources/items"
}
```

| Property | Type | Description |
|----------|------|-------------|
| `source` | string | The datasource path, exactly as written in the variables' `source` field |
| `onSuccess` | Action / Action[] | Optional. Runs after the variables are updated |
| `onError` | Action / Action[] | Optional. Runs after the fetch failed |

The engine asks the host data source for fresh data for `source` once
([`reloadDatasource(screenId:datasourceId:)`](host-integration.md#datasources), with
the id of the screen that runs the action; it defaults to `getDatasource`, and a data
source that caches bypasses its cache there), then writes the result into every variable
whose `source` is that path: app variables and the variables of every screen that
is currently alive. Computed variables and collections that read them update as
usual. Persisted app variables store the new value.

Like `request`, the reload is asynchronous: the action list continues immediately.
Put actions that need the fresh data in `onSuccess`, which runs once every bound
variable has its new value. When the fetch fails, the variables keep their values,
the engine logs a `datasource.reload.failed` warning, and `onError` runs. Both
follow the `request` lifetime rule: they run only while the screen that started the
reload is still alive.

A common pair: delete on the server, then refresh the list.

```json
{
  "type": "request",
  "method": "DELETE",
  "url": "https://api.example.com/v1/items/{{item.id}}",
  "onSuccess": { "type": "reloadDatasource", "source": "datasources/items" }
}
```

---

## Event Triggers

Screen lifecycle and timer events.

### Event Structure

```json
{
  "onEvent": [
    {
      "event": "eventType",
      "action": { }
    }
  ]
}
```

`action` is one action or a list of actions run in order, as on every trigger. Engines before
0.7.27 dropped an `onEvent` whose `action` was a list on iOS, without a message.

```json
{
  "onEvent": [
    {
      "event": "appear",
      "action": [
        { "type": "updateVariable", "variableName": "isLoading", "value": true },
        { "type": "executeFunction", "function": "loadData" }
      ]
    }
  ]
}
```

### Event Types

| Event | When |
|-------|------|
| `appear` | The screen is built, before its first frame (see [When appear runs](#when-appear-runs)) |
| `didAppear` | The screen is on top and its presentation transition has finished; again each time it comes back on top (see [When didAppear runs](#when-didappear-runs)) |
| `disappear` | Screen will disappear |
| `timer` | Timer fired |
| `keyboardWillShow` | The keyboard starts to come up, or its height changes while it is up (see [Keyboard events](#keyboard-events)) |
| `keyboardWillHide` | The keyboard starts to go down |
| `keyboardWillChangeFrame` | The keyboard's frame is about to change: before each show and hide, and when its height changes while up (another keyboard type, the emoji keyboard, the prediction bar, an accessory) |

### Keyboard Events

The keyboard events run on the visible screen with `keyboard` in scope, as UIKit's keyboard notifications give it:
`keyboard.frame` (`x`, `y`, `width`, `height`, the end frame on the screen, an `inputAccessory` included),
`keyboard.isVisible` (after the move), `keyboard.duration` (seconds) and `keyboard.curve` (`"keyboard"`).
`keyboardWillChangeFrame` runs first, then `keyboardWillShow` or `keyboardWillHide`. A new height while the keyboard
is up (the emoji keyboard is 53 points taller than the letters with their prediction bar) also runs both
`keyboardWillChangeFrame` and `keyboardWillShow`, as UIKit posts them (iOS 26.5: with a duration of 0 for the emoji
keyboard, which changes without animation). A keyboard dismissed by a
finger (`keyboardDismissMode: "interactive"`) sends nothing while it follows the finger and `keyboardWillHide`
when it is released. Layout that reads `system.keyboard` moves by itself; use the events for steps.

```json
{
  "onEvent": [
    {
      "event": "keyboardWillShow",
      "action": { "type": "updateVariable", "variableName": "keyboardTop", "value": "{{keyboard.frame.y}}" }
    }
  ]
}
```

### When appear runs

A screen's `appear` actions run while the engine builds the screen, before its first frame is drawn
(App8 iOS starts a screen's `onEvent` as it binds the screen's root view; a `timer` without a `delay`
runs then too). What they write at once is in the first frame: an `alpha` of `{{loaded ? 1 : 0}}`
set to `true` by `appear` draws at 1 from the start, with nothing fading in, a title or a list made
from a variable `appear` sets is there when the screen slides in, and a shared transition finds
the keys it makes. Actions that wait (a `request`, `wait`, a navigation, `focus`) start then and
finish later, as everywhere; everything after the first of them runs in order after it.

> Since 0.7.27 on the web renderer, which before ran `appear` a moment after the screen was
> first drawn (a value set there faded in over 0.6 s). It runs there the leading actions that only
> write variables (`updateVariable`, `updateMultipleVariables`, `incrementVariable`, the array
> actions, and `if` / `with` / `forEach` made only of those) while it renders the screen, and the
> rest after the screen is mounted.

### When didAppear runs

`didAppear` runs once the screen is shown and still, as UIKit's `viewDidAppear`: after a push has
landed, a sheet or a modal has finished coming up, a tab is selected, and on the first screen once
the app shows it. `appear` has run long before (while the screen was built). Use it for what must
start when the person can see the whole screen, such as a countdown that closes a sheet 5 seconds
after it has finished presenting, instead of guessing the transition's length with a timer.

```json
{
  "onEvent": [
    { "event": "appear", "action": { "type": "updateVariable", "variableName": "progress", "value": 0 } },
    {
      "event": "didAppear",
      "action": { "type": "updateVariable", "variableName": "progress", "value": 1, "animation": { "duration": 5, "curve": "linear" } }
    },
    { "event": "didAppear", "delay": 5, "action": { "type": "dismiss" } }
  ]
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `delay` | number | 0 | Seconds after the transition has finished before the action runs |
| `action` | Action | | What runs |

- It runs again each time the screen comes back on top and settles: a screen pushed over it is
  popped, a full-screen modal over it is closed, its tab is selected again, a back swipe that was
  let go of is cancelled. Guard the action with a variable when it must run once.
- A `delay` counts while the app runs (it waits while the app is paused) and is dropped when the
  screen stops being the top one before it ends: a screen pushed over it, a sheet over it, the
  screen closed. It starts again from the beginning on the next `didAppear`.
- On a host that does not navigate (a design canvas, a still preview) it runs a frame after the
  screen is first drawn.

> Since 0.7.27 on the web renderer. iOS and Android planned (iOS `viewDidAppear` of the screen's
> controller, Android once the screen's enter transition ends). Engines that do not know it reject
> the screen (iOS and Android decode `appear`, `disappear` and `timer` only): set
> `minEngineVersion` 0.7.27 when a bundle uses it.

### On Appear

```json
{
  "onEvent": [
    {
      "event": "appear",
      "action": { "type": "executeFunction", "function": "loadData" }
    }
  ]
}
```

### On Disappear

```json
{
  "onEvent": [
    {
      "event": "disappear",
      "action": { "type": "executeFunction", "function": "cleanup" }
    }
  ]
}
```

### Timer Event

```json
{
  "onEvent": [
    {
      "event": "timer",
      "delay": 2.0,
      "interval": 5.0,
      "repeats": true,
      "action": { "type": "executeFunction", "function": "refresh" }
    }
  ]
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `delay` | number | 0 | Initial delay in seconds |
| `interval` | number | | Repeat interval (if repeats) |
| `repeats` | boolean | false | Whether to repeat |

---

## Unknown action types

An action whose `type` the engine does not know (written for a newer DSL) is skipped: it
runs nothing, the engine logs one diagnostic naming the type, and the actions after it in
the list and the rest of the screen work as usual. Engines before this release rejected the
whole screen (iOS and Android: a decode error); the web renderer has always skipped them.

## Action Arrays

Execute multiple actions in sequence, in JSON order. [`request`](#request) and
[`reloadDatasource`](#reloaddatasource) start their work and let the list continue
(their results arrive later). After a [`dismiss`](#dismiss-then-navigate), the list
pauses before its next `navigation` until the modal is gone.

```json
{
  "actions": {
    "tap": [
      { "type": "updateVariable", "variableName": "isLoading", "value": true },
      { "type": "executeFunction", "function": "submit" },
      { "type": "dismissKeyboard" }
    ]
  }
}
```

---

## Complete Examples

### Login Form Submit

<!-- @dsl-type: Component -->
```json
{
  "type": "button",
  "content": {
    "properties": {
      "text": "Sign In",
      "isEnabled": "{{email.length > 0 && password.length > 0}}"
    },
    "actions": {
      "tap": [
        { "type": "dismissKeyboard" },
        { "type": "updateVariable", "variableName": "isLoading", "value": true },
        {
          "type": "executeFunction",
          "function": "signIn",
          "params": {
            "email": "{{email}}",
            "password": "{{password}}"
          }
        }
      ]
    }
  }
}
```

### Like Button Toggle

<!-- @dsl-type: Component -->
```json
{
  "type": "button",
  "content": {
    "properties": {
      "icon": "{{likedIds.includes(item.id) ? 'heart.fill' : 'heart'}}"
    },
    "actions": {
      "tap": {
        "type": "toggleArrayValue",
        "variableName": "likedIds",
        "value": "{{item.id}}"
      }
    }
  }
}
```

### Form Field Navigation

Use `returnKeyType` to configure the keyboard return key. Focus flows to the next field automatically based on field order, or use explicit focus actions on buttons:

```json
{
  "children": [
    {
      "type": "textField",
      "id": "emailField",
      "content": {
        "properties": {
          "returnKeyType": "next",
          "bindVariable": "email"
        }
      }
    },
    {
      "type": "textField",
      "id": "passwordField",
      "content": {
        "properties": {
          "returnKeyType": "done",
          "bindVariable": "password",
          "isSecure": true
        }
      }
    },
    {
      "type": "button",
      "content": {
        "properties": { "text": "Submit" },
        "actions": {
          "tap": [
            { "type": "dismissKeyboard" },
            { "type": "executeFunction", "function": "submit" }
          ]
        }
      }
    }
  ]
}
```

Focus can also be controlled explicitly:

```json
{
  "type": "button",
  "content": {
    "properties": { "text": "Focus Password" },
    "actions": {
      "tap": { "type": "focus", "target": "passwordField" }
    }
  }
}
```

### Modal Dismiss with Confirmation

```json
{
  "type": "button",
  "content": {
    "properties": { "text": "Cancel" },
    "actions": {
      "tap": [
        { "type": "resetVariables", "scope": "screen" },
        { "type": "dismiss" }
      ]
    }
  }
}
```

### Tab Navigation with State

```json
{
  "type": "button",
  "content": {
    "properties": { "text": "Go to Profile" },
    "actions": {
      "tap": [
        { "type": "selectTab", "tabId": "profile" },
        { "type": "updateVariable", "variableName": "profileTab.shouldRefresh", "value": true }
      ]
    }
  }
}
```

### Screen Load with Timer

```json
{
  "type": "screen",
  "content": {
    "onEvent": [
      {
        "event": "appear",
        "action": { "type": "executeFunction", "function": "loadInitialData" }
      },
      {
        "event": "timer",
        "delay": 0,
        "interval": 30,
        "repeats": true,
        "action": { "type": "executeFunction", "function": "refreshData" }
      }
    ]
  }
}
```
