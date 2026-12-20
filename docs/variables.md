# Variables & Expressions

Variables hold dynamic data. Expressions evaluate to values at runtime.

## Variable Definition

```json
{
  "variables": {
    "variableName": {
      "type": "string",
      "initialValue": "default",
      "computed": "{{expression}}"
    }
  }
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | VariableType | Yes | Data type |
| `initialValue` | any | No | Initial value. Without one: `""`, `0`, `false`, `[]`, and `null` for an `object` (iOS up to 0.7.26: `{}`) |
| `computed` | string | No | Expression for computed variables |
| `query` | object | No | Live result of an [operation](operations.md#queries), with its loading and error status |
| `source` | string | No | Datasource path to load value from (e.g. `"datasources/listings"`) |
| `schema` | string | No | Datasource path documenting the expected object shape for nav params |
| `preview` | VariablePreview | No | Sample value used only during standalone `renderScreen()` — never in production flows |
| `persist` | boolean | No | App scope only. Keep the value across app launches. See [Persisted Variables](#persisted-variables) |
| `onChange` | Action / Action[] | No | Actions run when the value changes. See [On change](#on-change) |

---

## Variable Types

| Type | Swift Equivalent | Example Values |
|------|-----------------|----------------|
| `string` | String | `"hello"`, `""` |
| `number` | NSNumber/Int/Double | `42`, `3.14`, `-10` |
| `boolean` | Bool | `true`, `false` |
| `array` | [Any] | `[1, 2, 3]`, `["a", "b"]` |
| `object` | [String: Any] | `{ "key": "value" }` |

### Examples

```json
{
  "variables": {
    "userName": { "type": "string", "initialValue": "" },
    "count": { "type": "number", "initialValue": 0 },
    "isLoggedIn": { "type": "boolean", "initialValue": false },
    "items": { "type": "array", "initialValue": [] },
    "user": { "type": "object", "initialValue": {} }
  }
}
```

---

## Variable Scopes

Variables exist in three scopes, searched from innermost to outermost.

### App Scope

Defined in `app.variables` (in a standalone `app.json`: a top-level `variables`
object). Available everywhere, and kept for the app instance's lifetime — e.g. a
shopping cart that a product screen fills and a cart tab reads.

```json
{
  "app": {
    "variables": {
      "currentUser": { "type": "object", "initialValue": null },
      "isAuthenticated": { "type": "boolean", "initialValue": false }
    }
  }
}
```

### Screen Scope

Defined in `screen.content.variables`. Available within that screen.

```json
{
  "type": "screen",
  "content": {
    "variables": {
      "searchQuery": { "type": "string", "initialValue": "" },
      "results": { "type": "array", "initialValue": [] }
    }
  }
}
```

The variables live as long as the screen. A screen that is closed (popped or dismissed)
and opened again starts from its declared `initialValue`s and the navigation's `params`,
as a new screen. A `wait` of the closed screen ends with it and never runs on the new
one. A screen still on the stacks (a tab, a screen under a pushed one)
keeps its values. Each instance of a screen on the stacks has its own: a screen pushed over
itself (a product opening a related product) starts from its declared values and that push's
`params`, and the instance under it keeps its values, its scroll position and its waits until
it closes. Web renderers before 0.7.27 kept a closed screen's values for its next opening and
gave every open instance of a screen one set of values.

### Component Scope

Defined within a component. Local to that component.

A write from inside the component (an `updateVariable` action, a control's
`bindVariable`, a video's `outputVariables`) to a name the component
declares lands on the component's own variable, which it then reads; any other
name is written where it is declared above (screen, then app). Each instance
keeps its own values: a collection item's template that declares `isPlaying`
has one per item. The web renderer since 0.7.27 (before, such writes went to
the screen and the component kept its initial value); iOS gives each component
its own store.

### Scope Lookup Order

```
component → screen → app
```

When referencing `{{userName}}`, the system looks in:
1. Component's local variables
2. Screen's variables
3. App's variables

### System values

`system` holds the device's settings, read like any object (since 0.7.27). A variable of your own named `system`
wins over it.

| Name | Value |
|------|-------|
| `system.region` | The region set on the device, an ISO 3166 code (`"GB"`, `"JP"`); `""` when it has none. The web renderer takes the browser's language (`en-GB` is `"GB"`; a language alone gives its likely region) |
| `system.keyboard.isVisible` | `true` while the on-screen keyboard is up |
| `system.keyboard.height` | The keyboard's height above the bottom safe area, in points; `0` when it is down. An `inputAccessory` counts in it |
| `system.keyboard.frame` | `{ x, y, width, height }`: the keyboard's frame on the screen, in points, accessory included; while it is down the frame below the screen (`y` = the screen's height) with the last height |
| `system.keyboard.duration` | Seconds of the keyboard's current or last move (0.3833 on iOS 26) |
| `system.keyboard.curve` | Its curve: `"keyboard"`, UIKit's keyboard curve (curve 7, settling like a critically damped spring by `duration`) |

`system.keyboard` is live: constraint constants, styles, states and conditions that read it follow the keyboard,
and a layout change it causes moves with the keyboard, on its own duration and curve. A bar pinned above the keyboard:

```json
{
  "type": "view",
  "id": "composer",
  "content": {
    "layout": {
      "height": 56,
      "constraints": [
        { "type": "leading", "target": "superview" },
        { "type": "trailing", "target": "superview" },
        { "type": "bottom", "target": "safeArea", "constant": "{{0 - system.keyboard.height}}" }
      ]
    }
  }
}
```

A scroll view or collection that ends on such a bar is lifted with it; the engine then shows the focused field
above its new bottom and adds nothing for the keyboard, so the content moves once (see
[a layout that moves with the keyboard](components/scroll-view.md#a-layout-that-moves-with-the-keyboard)).

`bottom` to `safeArea` with `{{0 - system.keyboard.height}}`, or `bottom` to the `keyboard` target, is the keyboard
layout guide (`UIKeyboardLayoutGuide`): it is the bottom safe area while the keyboard is down and the keyboard's top
while it is up, and follows a keyboard dismissed interactively by the finger. Screens that must react in steps (scroll
a list, start an animation) use the [keyboard events](actions.md#keyboard-events).

The web renderer reads the keyboard from the browser's visual viewport. The dev simulator draws the iOS keyboard
(keys, prediction bar, light and dark, per device width and keyboard type) while a field has the focus when its URL
has `&keyboard=1`; taps on its keys type into the field. `&region=GB` draws a region's keys (the currency; the
`URL` keyboard's domain key is `.com` in both, as iOS 26.5 draws it), US by default; the `URL` keyboard has no
dictation key; the prediction bar shows neutral stand-in words (I / The / I’m before a sentence, the typed word in
quotes and two common words that start with it); `&keyboards=2` draws a device with another keyboard besides emoji (a globe under
the keys and an emoji key in the bottom row) where one keyboard is the default.

```json
{
  "type": "label",
  "id": "shipsTo",
  "content": {
    "properties": { "text": "Ships to {{regionFlag(system.region)}} {{regionName(system.region)}}" }
  }
}
```

#### Permissions

`system` is read-only: actions do not write it.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines leave
> `system` empty.

| Name | Values | Description |
|------|--------|-------------|
| `system.permissions.notifications` | `notDetermined`, `denied`, `authorized` | Notifications |
| `system.permissions.camera` | same, or `unavailable` | The camera. `unavailable` when the host declares no usage text for it |
| `system.permissions.contacts` | same, or `unavailable` | The contacts, [from the host](host-integration.md#permissions-from-the-host) |
| `system.permissions.photos` | same, or `unavailable` | The photo library, from the host |
| `system.permissions.microphone` | same, or `unavailable` | The microphone, from the host |

- `notDetermined`: never asked; [`requestPermission`](actions.md#request-permission)
  shows the system prompt. `denied`: the user (or a device policy) refused; only the
  Settings app can change it ([`openSettings`](actions.md#open-settings)).
  `unavailable`: the app cannot ask for it (the host does not handle it).
- The engine holds notifications and the camera itself. Every other permission comes
  from the host ([permissions from the host](host-integration.md#permissions-from-the-host)):
  without it they are `unavailable`.
- The values are live: they change after `requestPermission`, and when the user comes
  back to the app from Settings.

```json
{
  "type": "label",
  "content": { "properties": {
    "text": "{{system.permissions.contacts == 'denied' ? 'Allow contacts in Settings' : 'Find friends'}}"
  } }
}
```

---

## Boolean coercion

Every boolean in the DSL (an `if` condition, `isHidden`, a button's `isEnabled`, a
toggle's `isOn` and bound variable, and every other boolean property) turns a value
into true or false with this one rule:

| Value | Result |
|-------|--------|
| `true` / `false` | itself |
| a number | `true` unless it is `0` |
| `"true"`, `"1"` (any letter case for `"true"`) | `true` |
| any other string (`"false"`, `"0"`, `""`, `"yes"`, `"M"`) | `false` |
| an array or object | `true` when it is not empty |
| `null` | `false` |

A **missing** value and an expression that **cannot be evaluated** (an unknown
variable, a syntax error) do not count as false: the property keeps its default
(`isEnabled` stays `true`, `isHidden` stays `false`). An `if` whose condition cannot be
evaluated runs its `else`. To test a string for content, compare it:
`{{selectedSize != null && selectedSize != ''}}`.

Inside an expression, the operators `!`, `&&`, `||`, `?:` and the predicates of
`filter` / `find` / `first` read their operands by **truthiness**, a looser rule:

| Value | Truthy |
|-------|--------|
| `true` / `false` | itself |
| a number | unless it is `0` |
| a string | unless it is `""` (so `"false"` and `"0"` are truthy here) |
| an array or object | when it is not empty |
| `null`, missing | no |

`&&`, `||` and `!` always give `true` or `false`, which the boolean coercion then
reads as itself. So `"condition": "{{url}}"` with `url` = `"https://…"` is
**false** (a string other than `"true"` / `"1"`), while `"{{!!url}}"` and
`"{{url != null && url != ''}}"` are true. Prefer the comparison; it says what is
meant.

## Expression Syntax

Expressions use `{{...}}` syntax.

### Variable Reference

```json
"text": "{{userName}}"
```

### Nested Property Access

```json
"text": "{{user.profile.name}}"
"text": "{{config.settings.theme}}"
```

### Array Indexing

```json
"text": "{{items[0].title}}"
"text": "{{users[selectedIndex].name}}"
```

### Object Key Access

Brackets with a string read an object's property by key. The key can be any
expression, so it works for maps keyed by an item id:

```json
"text": "{{selectedVariants[item.handle]}}"
"text": "{{selectedVariants[item.handle] != null ? selectedVariants[item.handle] : item.variant}}"
```

A missing key gives `null`. A number inside brackets on an object reads the key
of that number as a string (`{{counts[3]}}` reads `counts["3"]`).

### Array and Object Literals

JSON-style array and object literals are values like any other, anywhere an
expression takes a value: a collection's `data`, a function argument, an action value.

```json
"data": "{{[ {\"title\": \"A\"}, {\"title\": \"B\"} ]}}"
"data": "{{[ {'title': 'New', 'count': newCount}, {'title': 'All', 'count': length(items)} ]}}"
"text": "{{join(['a', 'b', 'c'], ', ')}}"
"value": "{{merge(item, {'selected': true})}}"
```

- Arrays: `[` values separated by commas `]`. Objects: `{` `key: value` pairs separated
  by commas `}`. Keys are strings in single or double quotes, or bare names
  (`{title: 'A'}`). Values are any expression, including nested literals.
- Trailing commas are not allowed. `{}` and `[]` are empty literals.
- Braces inside an expression do not end it: `{{ {'a': {'b': 1}} }}` is one expression.
  The `}}` that ends the expression is the first one outside quotes and literals.
- A whole-string expression keeps its type: `"{{[1, 2]}}"` is an array, not text.

### Reserved `view` geometry

Inside a component's own expressions, the reserved `view` object exposes that
component's current measured size, re-read on every resolve:

| Reference | Value |
|-----------|-------|
| `view.width` | the component's current width (points) |
| `view.height` | the component's current height (points) |
| `view.centerX` / `view.centerY` | half the width / height |

```json
"height": "{{ brightness / 100 * view.height }}"
"alpha":  "{{ dragY / view.height }}"
```

This lets a control map a raw [gesture](gestures.md) quantity into a fraction
without hard-coding pixel sizes. Notes:

- `view` is the component's **own** size. Referencing the same axis you are sizing
  (a `width` expression that reads `view.width`) is circular and unsupported —
  reference the cross axis, a parent's known dimension, or a literal instead.
- Geometry-driven expressions re-resolve on variable changes and, for layout
  `width`/`height`, on resize. Other geometry-dependent properties update on the
  next variable change.

### Reserved `screen` size

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> resolve it to nothing.

`screen` holds the size of the app's window in points. It can be read anywhere,
and what reads it updates when the window changes size.

| Reference | Value |
|-----------|-------|
| `screen.width` | width of the window |
| `screen.height` | height of the window |
| `screen.safeArea.top`, `.bottom`, `.left`, `.right` | the window's safe area: what the status bar and the home indicator cover. Navigation bars and tab bars do not count |
| `screen.sensorHousing.x`, `.y`, `.width`, `.height` | the box of the camera housing at the top of the screen (the Dynamic Island or the notch); zeros without one. See [Sensor housing](#sensor-housing). Since 0.7.27 |
| `screen.cornerRadius` | the radius of the display's own corners; 0 on a square screen. See [Display corners](#display-corners). Since 0.7.27 |

```json
"height": "{{ screen.width * 0.6 }}"
"width": "{{ screen.width < 380 ? 140 : 160 }}"
```

An app variable named `screen` takes its place. Prefer constraints and
percentages where they express the same layout.

### Sensor housing

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier
> engines resolve it to nothing.

`screen.sensorHousing` is the box of the camera and sensor housing at the top
of the screen, in the window's points: the Dynamic Island, or the notch. It is
all zeros on a screen without one (a home button phone, an iPad) and in a
window wider than tall. Use it to place something beside or under the housing:

```json
"layout": { "top": "{{ screen.sensorHousing.y + screen.sensorHousing.height + 8 }}", "centerX": 0 }
```

It reads in [numbers that follow the screen](#numbers-that-follow-the-screen)
like the rest of `screen`.

The engine works it out from public facts only: the window's size and its top
safe area. A known screen takes its row in this table:

| Window (points) | Safe area top | y | width | height |
|-----------------|---------------|---|-------|--------|
| 375 × 812 | 50 | 0 | 174 | 37.33 |
| 390 × 844 | 47 | 0 | 161.33 | 33.67 |
| 428 × 926 | 47 | 0 | 161.33 | 33.67 |
| 393 × 852 | 59 | 11.33 | 125 | 36.67 |
| 430 × 932 | 59 | 11.33 | 125.33 | 36.67 |
| 402 × 874 | 62 | 14 | 125.33 | 36.67 |
| 440 × 956 | 62 | 14 | 125.33 | 36.67 |
| 420 × 912 | 68 | 20 | 125.33 | 36.67 |

Any other window is estimated from its top safe area: under 30 points there
is no housing; from 30 to 54 a notch 162 points wide, `safe area top − 13`
tall, at the top; from 55 a Dynamic Island 125.33 × 36.67 points whose top is
`safe area top − 48`. The housing is centred across the width in every case:
`x` is `(screen.width − width) / 2`.

Phones that share a window size and safe area are not told apart, so a model
whose housing differs from the others of its size gets the row above (the
notch of the first 390 × 844 phones was wider; a later 402 × 874 phone has a
narrower island). The web renderer uses the simulated device's own housing.

### Display corners

> Since 0.7.27 on the web renderer; iOS and Android are planned. Earlier
> engines resolve it to nothing.

`screen.cornerRadius` is the radius of the display's rounded corners in
points: 0 on a screen with square corners (a home button phone). A card inset
by `m` from the bottom and the sides of the screen looks concentric with the
display when its bottom corners take the display's radius less the inset:

<!-- @dsl-skip: styles.json fragment -->
```json
{ "id": "cardShape", "type": "material", "content": [
  { "id": "top", "type": "corner", "content": { "radius": 30, "corners": ["topLeft", "topRight"] } },
  { "id": "bottom", "type": "corner", "content": { "radius": "{{ max(screen.cornerRadius - 10, 0) }}", "corners": ["bottomLeft", "bottomRight"] } }
] }
```

It reads in [numbers that follow the screen](#numbers-that-follow-the-screen)
like the rest of `screen`, so a radius, a margin or a constant may use it.
It is the display's radius whatever the window's size and orientation.

The engine works it out from public facts only: the window's size and its top
safe area. A known screen takes its row in this table:

| Window (points) | Safe area top | Corner radius |
|-----------------|---------------|---------------|
| 320 × 568, 375 × 667, 414 × 736 | 20 | 0 |
| 375 × 812 | 44 | 39 |
| 375 × 812 | 50 | 44 |
| 414 × 896 | 44 | 39 |
| 414 × 896 | 48 | 41.5 |
| 390 × 844 | 47 | 47.33 |
| 428 × 926 | 47 | 53.33 |
| 393 × 852 | 59 | 55 |
| 430 × 932 | 59 | 55 |
| 402 × 874 | 62 | 62 |
| 440 × 956 | 62 | 62 |
| 420 × 912 | 68 | 62 |

Any other window is 0 when its bottom safe area is 0 (a home button screen),
and otherwise takes the row of the known phone closest to it in width. The web
renderer uses the simulated device's own display radius; an Android device
gives its display's corner radius in dp.

### Numbers that follow the screen

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> drop the number.

Layout and style properties that are plain numbers also take an expression when
it reads nothing but `screen`. This suits an app that uses tighter spacing or
smaller text on small phones:

```json
"constraints": [
  { "type": "top", "target": "superview", "constant": "{{ screen.height < 700 ? 16 : 24 }}" }
]
```

To scale a whole app, compute one app variable from `screen` and use it in these
numbers:

```json
"variables": {
  "unit": { "type": "number", "computed": "{{ screen.height < 700 ? 0.85 : 1 }}" }
}
```

```json
"contentInsets": { "top": "{{ 20 * unit }}", "left": "{{ 16 * unit }}" }
```

It works in screens, components and styles, for these properties. The engine finds them by
name, in every object of a screen, component or style, wherever the object sits:

| Group | Properties |
|-------|------------|
| Position | `leading`, `trailing`, `top`, `bottom`, `left`, `right`, `constant`, `inset`, `separatorInset`, `length` |
| Spacing | `spacing`, `itemSpacing`, `lineSpacing`, `indicatorSpacing` |
| Sizes | `itemWidth`, `itemHeight`, `estimatedItemWidth`, `estimatedItemHeight`, `estimatedWidth`, `estimatedHeight`, `size`, `indicatorSize`, `lineWidth`, `columns` |
| Text | `fontSize`, `symbolFontSize`, `lineHeight`, `letterSpacing`, `numberOfLines` |
| Shape | `radius`, `cornerRadius`, `blurRadius` |
| Bars (0.7.27) | `bottomOffset`, `sideInset`, and `height` inside `barStyle` |
| Presentation (0.7.27) | `margin` (a single number as well as each edge), `corner`, `maxHeight`, and `width` and `height` inside a transition's `presentation`; `width` and `height` inside an anchored popup's `pointer`; each entry of a sheet's `detents` |
| More (0.7.27) | `insets`, and `width` and `height` inside a context menu `preview`; `x` and `y` inside a shadow's `offset`; `value` inside a `lineHeight` or `letterSpacing` object; `imagePadding`, `minItemWidth`, `minHeight`, `trackLineWidth`, `loopGap`, `startOffset` |

The Bars row works on iOS and the web renderer since 0.7.27. The Presentation
and More rows work on the web renderer since 0.7.27; on iOS they are planned, and
until then iOS reads such an expression as it did before (a whole margin as 0, a
detent as `large`).

A sheet that is a fixed share of the screen and a popup whose margin shrinks on
small phones:

```json
{ "type": "navigation", "nextScreen": "edit", "presentation": "sheet",
  "detents": ["{{ screen.height * 0.45 }}", "large"] }
```

```json
"transition": { "preset": "popup", "presentation": { "margin": "{{ 10 * unit }}", "corner": "{{ 20 * unit }}" } }
```

A detent may read only `screen` and app variables computed from it, like every
number here; `"NN%"` stays the way to give a share of the largest height.

The engine works these numbers out when it loads the document, so an expression
here cannot read other variables, `item` or `view`. On iOS an open screen keeps
its numbers when the window changes size. `width` and `height` take any
expression and follow it live.

---

### Measured layout

> Since 0.7.27 on the web renderer; iOS and Android are planned. Earlier engines have no
> `layout`: an expression that reads it fails and the property keeps its default.

`layout.<id>.width` and `layout.<id>.height` are the size, in points, that the screen's
layout gave the component with that `id`. Any expression of the screen can read them
(properties, `isHidden`, a stack's `spacing`, constraint constants and dimensions,
`computed` variables). `layout['<id>']` reads an id that is not a plain name.

| Reference | Value |
|-----------|-------|
| `layout.<id>.width` | the component's laid-out width |
| `layout.<id>.height` | the component's laid-out height: a label's height is the height of its wrapped lines |

Use it when a decision needs a size only the layout knows, such as a text with no line
limit: a block that switches to a compact spacing, and then hides its picture, when it no
longer fits the room above the keyboard.

```json
"variables": {
  "need":    { "type": "number",  "computed": "{{layout.emptyTitle.height + layout.emptyMessage.height + 50}}" },
  "compact": { "type": "boolean", "computed": "{{64 + need + 3 * 16 + 48 > layout.emptyRoom.height}}" },
  "noIcon":  { "type": "boolean", "computed": "{{64 + need + 3 * 8 + 24 > layout.emptyRoom.height}}" }
}
```

Here `emptyRoom` is a clear view pinned from the search field's bottom to the keyboard
(`{ "type": "bottom", "target": "keyboard" }`), the stack's `spacing` is
`{{compact ? 8 : 16}}` and the icon's `isHidden` is `{{noIcon}}`.

How it updates:

- The screen is laid out with the sizes of its previous layout. When the new layout gives
  a size that something reads a different value (by half a point or more), the screen is
  laid out once more with the new sizes before it is drawn. Nothing is drawn with the
  old sizes, and nothing animates between the two layouts.
- One re-layout per change, never more. The sizes the second layout gives are not fed
  back. So read sizes that do not depend on the decision: a label at a fixed width (its
  height depends on its text and width only), a view pinned between fixed edges. An
  expression that changes the size it reads (a block whose own height sets its own
  spacing) settles on what the second layout drew, and the engine logs a warning.
- Changes that lay the screen out again update the sizes: a variable, the keyboard
  opening, closing or changing height, the window size, a font loading.
- Before the screen's first layout every size reads `0`. An id that is not on the screen,
  or a component the layout did not place (inside a list item, inside a hidden stack),
  reads `0`. A hidden component reads the size the layout gave it: in a stack, `0`
  along the stack's axis, as `UIStackView` collapses a hidden arranged view. Write a size
  the decision hides (the icon's 64 points) as a number, not as `layout.icon.height`.
- The first component with the id, in the screen's order, is the one measured. Components
  inside list items are laid out per item and are not readable here; inside an item,
  [`view`](#reserved-view-geometry) gives the component's own size.
- A variable named `layout` takes its place.

iOS: the screen's view controller reads the frames of the components its expressions name
in `viewDidLayoutSubviews`; when a read size changed it writes the new `layout` value and
calls `setNeedsLayout` once, with a guard so the layout pass that follows does not write
again (the rule above).

### Expressions that fail

An expression can fail: it reads a name that is not defined (yet), such as an app
variable a query has not filled, or it calls a function with the wrong values. The raw
`{{…}}` text never reaches the screen:

- An `initialValue` that fails gives the variable its type's empty value (`""`, `0`,
  `false`, `[]`; an object is `null`), with a warning in the log.
- An action value (`updateVariable` and the other variable actions) that is one whole
  `{{…}}` and fails writes nothing: the variable keeps its value, and the log says why.
- Inside a longer text, a part that reads a name that is not defined reads as empty
  (`"Note: {{me.note}}"` gives `"Note: "`), as in a label's text.

- A condition that fails (`if`, `isHidden`, `isEnabled`) is neither true nor false: the `if`
  action runs `else`, and a property keeps its default (shown, enabled). See
  [Using Parameters](#using-parameters) for a parameter that was not passed.

Write the expression so that it does not fail when it can: `{{me && me.note ? me.note : ''}}`
reads `me` only once it exists. Since 0.7.27; before, iOS kept the raw text of an
`initialValue` that failed, and the web renderer kept the raw text of an action value.

```json
{
  "type": "screen",
  "content": {
    "variables": {
      "note": { "type": "string", "initialValue": "{{profile && profile.note ? profile.note : ''}}" }
    }
  }
}
```

## Operators

### Arithmetic

| Operator | Description | Example |
|----------|-------------|---------|
| `+` | Addition | `{{count + 1}}` |
| `-` | Subtraction | `{{total - discount}}` |
| `*` | Multiplication | `{{price * quantity}}` |
| `/` | Division | `{{total / count}}` |
| `%` | Modulo | `{{index % 2}}` |

```json
"value": "{{count + 1}}"
"width": "{{baseWidth * 2 - padding}}"
"isEven": "{{index % 2 == 0}}"
```

### Comparison

| Operator | Description | Example |
|----------|-------------|---------|
| `==` | Equal (loose — `5 == '5'` is true) | `{{status == 'active'}}` |
| `!=` | Not equal (loose) | `{{type != 'hidden'}}` |
| `===` | Strictly equal (same type **and** value) | `{{count === 0}}` |
| `!==` | Strictly not equal | `{{value !== null}}` |
| `<` | Less than | `{{count < 10}}` |
| `>` | Greater than | `{{count > 0}}` |
| `<=` | Less or equal | `{{age <= 18}}` |
| `>=` | Greater or equal | `{{score >= 50}}` |

> **Loose vs. strict**: `==` coerces types before comparing (`5 == "5"` → true), which is convenient for values that arrive as strings. `===` requires the same underlying type (`5 === "5"` → false). Reach for `===`/`!==` when a type distinction is meaningful.

```json
"isEnabled": "{{count > 0}}"
"isMatch": "{{status == 'active'}}"
```

### Logical

| Operator | Description | Example |
|----------|-------------|---------|
| `&&` | And | `{{a && b}}` |
| `\|\|` | Or | `{{a \|\| b}}` |
| `!` | Not | `{{!isHidden}}` |

```json
"isHidden": "{{!isVisible}}"
"canSubmit": "{{hasEmail && hasPassword}}"
"showWarning": "{{hasError || isExpired}}"
```

### Ternary

```json
"icon": "{{isLiked ? 'heart.fill' : 'heart'}}"
"color": "{{isError ? '#FF0000' : '#00FF00'}}"
"text": "{{count == 1 ? 'item' : 'items'}}"
```

### String Concatenation

```json
"label": "{{'Count: ' + count}}"
"greeting": "{{'Hello, ' + userName + '!'}}"
```

---

## Built-in Functions

### String Functions

| Function | Description | Example | Result |
|----------|-------------|---------|--------|
| `length` | String length (property form) | `{{name.length}}` | `5` |
| `uppercase(s)` | Uppercase | `{{uppercase(name)}}` | `"ADA"` |
| `lowercase(s)` | Lowercase | `{{lowercase(name)}}` | `"ada"` |
| `trim(s)` | Strip leading/trailing whitespace | `{{trim(input)}}` | `"hi"` |
| `replace(s, from, to)` | Replace all occurrences | `{{replace(phone, '-', '')}}` | `"5551234"` |
| `split(s, sep)` | Split into an array (empty `sep` → characters) | `{{split(csv, ',')}}` | `["a","b"]` |
| `substring(s, start)` | Substring from `start` to end | `{{substring(code, 2)}}` | |
| `substring(s, start, len)` | Substring of length `len` | `{{substring(code, 0, 4)}}` | |
| `startsWith(s, prefix)` | Prefix test | `{{startsWith(url, 'https')}}` | `true` |
| `endsWith(s, suffix)` | Suffix test | `{{endsWith(file, '.png')}}` | `true` |
| `includes(s, search)` | Substring test (empty `search` → true) | `{{includes(name, query)}}` | `true` |
| `match(s, pattern)` | Regex test (returns boolean) | `{{match(email, '^[^@]+@[^@]+$')}}` | `true` |

```json
"isEmpty": "{{email.length == 0}}"
"display": "{{uppercase(name)}}"
"clean": "{{trim(replace(phone, '-', ''))}}"
"isImage": "{{endsWith(lowercase(fileName), '.png')}}"
```

> **Function form only**: case conversion is `uppercase(name)` / `lowercase(name)` — the JavaScript-style method forms `name.toUpperCase()` / `name.toLowerCase()` are **not** supported. (`.length` is the one property-style accessor.)

> **Live search**: `includes(name, query)` returns `true` when `query` is empty, so a filter expression like `{{filter(items, includes(lowercase(item.name), lowercase(query)))}}` shows everything until the user starts typing.

> **`match()` & regex safety**: `match` returns a boolean (not the matched text). Patterns are bounded in length and screened for catastrophic-backtracking shapes (e.g. `(a+)+`) — a rejected or non-matching pattern simply returns `false`. Authoring tools warn about a literal pattern that is refused (nested repeats such as `(a+)+` or `([a-z]+)*`, or longer than 200 characters).

### Array Functions

| Function | Description | Example |
|----------|-------------|---------|
| `length(array)` | Array length | `{{length(items)}}` |
| `array.length` | Array length (property form) | `{{items.length}}` |
| `array.includes(value)` | Contains value | `{{items.includes('apple')}}` |
| `filter(array, predicate)` | Filter by predicate | `{{filter(items, item.active == true)}}` |
| `map(array, expression)` | Transform each element | `{{map(items, item.name)}}` |
| `find(array, predicate)` | First match or nil | `{{find(items, item.id == selectedId)}}` |
| `first(array)` | First element or nil | `{{first(items)}}` |
| `first(array, predicate)` | First matching element or nil | `{{first(items, item.done == false)}}` |
| `last(array)` | Last element or nil | `{{last(items)}}` |
| `last(array, predicate)` | Last matching element or nil | `{{last(items, item.done == false)}}` |
| `sort(array)` | Sorted ascending (numbers numerically, strings lexically) | `{{sort(scores)}}` |
| `sort(array, ascending)` | Sorted; pass `false` for descending | `{{sort(scores, false)}}` |
| `sortBy(array, key)` | Objects sorted by the value at `key` (a dot path such as `'price.amount'`), ascending. See [sortBy](#sortby) | `{{sortBy(products, 'price')}}` |
| `sortBy(array, key, ascending)` | Same; pass `false` for descending | `{{sortBy(products, 'name', false)}}` |
| `groupRows(array, key)` | Objects grouped by the value of the field `key`: a list of `{ "key": …, "items": […] }` in order of first appearance. See [groupRows](#grouprows). Since 0.7.27 | `{{groupRows(tasks, 'day')}}` |
| `random(min, max)` | A random number between `min` and `max`: with two whole numbers a whole number, both ends included; otherwise a decimal from `min` up to (not including) `max`. Only in an action value or an initial value. See [Random](#random). Since 0.7.27 | `{{random(1, 6)}}` |
| `shuffle(list)` | A new list with the items of `list` in random order. Only in an action value or an initial value. See [Random](#random). Since 0.7.27 | `{{shuffle(tips)}}` |
| `parseJSON(text)` | The value a JSON text holds (object, array, text, number, boolean or `null`); null when `text` is not text or not JSON. See [parseJSON](#parsejson). Since 0.7.27 | `{{parseJSON(payload).items}}` |
| `reverse(array)` | Reversed copy | `{{reverse(items)}}` |
| `slice(array, start)` | Sub-array from `start` to end | `{{slice(items, 1)}}` |
| `slice(array, start, end)` | Sub-array `[start, end)` | `{{slice(items, 0, 3)}}` |
| `concat(a, b, …)` | Concatenate two or more arrays | `{{concat(pinned, others)}}` |
| `join(array, separator)` | Join elements into a string | `{{join(tags, ', ')}}` |
| `sum(array)` | Sum of the numeric elements | `{{sum(map(cart, item.unitPrice * item.quantity))}}` |

```json
"count": "{{items.length}}"
"hasItem": "{{selectedIds.includes(item.id)}}"
"topThree": "{{slice(sort(scores, false), 0, 3)}}"
"tagLine": "{{join(item.tags, ' · ')}}"
```

> **Non-mutating**: `sort`, `sortBy`, `reverse`, `slice`, `concat` and `merge` return new values — they never modify the source variable. Use them freely inside computed variables and `data` bindings.

#### sortBy

`sortBy(array, key, ascending = true)` sorts an array of objects by one field:

- `key` is a string: a field name or a dot path (`'price.amount'`).
- Numbers compare numerically, strings lexically by Unicode code point
  (locale-independent: `'B' < 'a'`, `'Z' < 'é'`).
- Ascending puts numbers before strings; descending reverses the order of the present
  values (strings first, then numbers, largest first). Missing values, `null`, booleans,
  objects and arrays count as missing and sort **last** in both directions.
- The sort is stable: elements with equal keys (and missing ones) keep their order, in both
  directions.
- An `array` that is not an array returns it unchanged; elements that are not objects count
  as missing.

#### groupRows

`groupRows(array, key)` groups an array of objects by one field, for a list of
sections drawn by a nested `repeat` or a collection of groups:

```json
{
  "variables": {
    "taskGroups": { "type": "array", "computed": "{{groupRows(tasks, 'day')}}" }
  }
}
```

With `tasks` = `[{ "day": "Mon", "title": "Plan" }, { "day": "Tue", "title": "Call" }, { "day": "Mon", "title": "Review" }]`
it gives `[{ "key": "Mon", "items": [Plan, Review] }, { "key": "Tue", "items": [Call] }]`.

- Groups come in the order their key first appears; items keep their order.
- `key` is a field name. Keys compare as `uniqueBy` compares them: `1` and `"1"` are
  different keys; elements without the field (or not objects) share one group with key `null`.
- An `array` that is not an array gives `[]`.
- Engines before 0.7.27 do not know `groupRows`: the expression fails and the value stays empty.

#### Random

`random(min, max)` and `shuffle(list)` draw anew each time they run, so they run only where
they run once: in an action's value (`updateVariable` and the other variable actions) and in
a variable's `initialValue`. A screen's variable draws when the screen opens; an app variable
when the app starts.

```json
{
  "type": "screen",
  "id": "tips",
  "content": {
    "variables": {
      "order": { "type": "array", "initialValue": "{{shuffle(allTips)}}" },
      "dice": { "type": "number", "initialValue": 1 }
    },
    "children": [
      {
        "type": "button",
        "id": "roll",
        "content": {
          "properties": { "text": "Roll" },
          "actions": { "tap": [ { "type": "updateVariable", "variableName": "dice", "value": "{{random(1, 6)}}" } ] }
        }
      }
    ]
  }
}
```

- `random` of two whole numbers gives a whole number, both ends included (`random(1, 6)`
  gives 1 to 6). Otherwise it gives a decimal from `min` up to, not including, `max`. The
  two ends may come in either order. Anything but two numbers fails.
- `shuffle` returns a new list; the list it reads is unchanged. Not a list: it fails.
- Anywhere else (a text, a property, `computed`, `isHidden`, a condition a screen draws
  with) they fail as an [expression that fails](#expressions-that-fail): a screen must draw
  the same picture every time it is drawn. Bundle lint warns (`expr.randomOutsideAction`).
- Engines before 0.7.27 do not know them: the expression fails.

#### parseJSON

`parseJSON(text)` reads a JSON text, as a value that arrives as a string (a message
payload, a stored setting, a field of an answer):

```json
{
  "variables": {
    "prefs": { "type": "object", "computed": "{{parseJSON(storedPrefs)}}" }
  }
}
```

With `storedPrefs` = `"{\"size\": \"M\", \"colours\": [\"red\", \"blue\"]}"`,
`{{prefs.colours[1]}}` is `"blue"`.

- The result is plain data: a string in it that looks like `{{…}}` stays that text and is
  never evaluated.
- Not text, or text that is not JSON: null. A JSON `null` is null too.
- Numbers without a fraction read as whole numbers, others as decimals.
- Engines before 0.7.27 do not know `parseJSON`: the expression fails and the value stays empty.

### Higher-Order Array Functions

`filter`, `map`, `find`, and `first` accept a predicate/expression as the second argument. The loop variable is always named `item`.

```json
"data": "{{filter(products, item.price <= maxPrice)}}"
"data": "{{filter(tasks, item.done == false)}}"
"text": "{{first(tasks, item.priority == 'high').title}}"
"names": "{{map(users, item.name)}}"
"match": "{{find(items, item.id == selectedId)}}"
```

The predicate is a normal expression — it can reference outer variables alongside `item`:

```json
"data": "{{filter(items, item.categoryId == selectedCategory.id)}}"
"data": "{{filter(items, item.price > minPrice && item.price < maxPrice)}}"
```

Combine with other functions:

```json
"text": "{{length(filter(tasks, item.done == false))}} active"
"text": "Next: {{first(tasks, item.done == false && item.priority == 'high').title}}"
```

> **Note**: `item` is a synthetic loop variable — it only exists inside the predicate. Do not declare a screen variable named `item`.

> **Nil safety**: `find` and `first` return nil when no match is found. Property access on nil (e.g. `{{first(items, ...).title}}`) returns an empty string rather than crashing.

### Type Functions

| Function | Description | Example |
|----------|-------------|---------|
| `parseInt(string)` | Parse integer | `{{parseInt(input)}}` |
| `parseFloat(string)` | Parse float | `{{parseFloat(input)}}` |
| `toString(value)` | Convert to string. Arrays/objects become compact JSON with sorted keys (`[1,"a"]`, `{"a":1}`) | `{{toString(count)}}` |
| `isArray(value)` | Check if array | `{{isArray(data)}}` |

### Object Functions

| Function | Description | Example |
|----------|-------------|---------|
| `keys(object)` | Get keys | `{{keys(user)}}` |
| `values(object)` | Get values | `{{values(user)}}` |
| `merge(a, b)` | Two objects: a shallow merge, `b`'s values win. Two arrays: `a` followed by `b` (as `concat`). Anything else: `a` | `{{merge(defaults, overrides)}}` |

### Math Functions

| Function | Description | Example |
|----------|-------------|---------|
| `round(n)` | Round to integer | `{{round(price)}}` |
| `round(n, decimals)` | Round to decimal places | `{{round(ratio, 2)}}` |
| `floor(n)` | Floor | `{{floor(ratio)}}` |
| `ceil(n)` | Ceiling | `{{ceil(ratio)}}` |
| `abs(n)` | Absolute value | `{{abs(diff)}}` |
| `min(a, b)` | Minimum | `{{min(x, y)}}` |
| `max(a, b)` | Maximum | `{{max(x, y)}}` |

### Formatting Functions

Use these to convert raw data values into human-readable display strings.

#### Date & Time

| Function | Description | Example output |
|----------|-------------|----------------|
| `formatDate(isoString, style)` | Format ISO date string | `"Jan 12, 2026"` |
| `formatTime(isoString)` | Format time, 12-hour | `"2:30 PM"` |
| `formatTime(isoString, '24h')` | Format time, 24-hour | `"14:30"` |
| `formatDuration(seconds)` | Seconds → stopwatch string | `"1:30"`, `"1:01:01"` |
| `formatMinutes(minutes)` | Minutes → compact duration | `"15 min"`, `"1h 30min"` |
| `ageInYears(isoDateString)` | Age in whole years | `35` |
| `daysBetween(startIso, endIso)` | Days between two dates (absolute) | `5` |
| `timeAgo(isoString)` | Relative time string | `"2 hours ago"` |
| `daysUntil(isoDateString)` | Days until date (negative = overdue) | `16`, `-2` |

**`formatDate` style values:**

| Style | Output |
|-------|--------|
| `"short"` | `"Jan 12"` |
| `"medium"` | `"Jan 12, 2026"` |
| `"long"` | `"January 12, 2026"` |
| `"weekday"` | `"Monday, Jan 12"` |
| `"weekdayShort"` | `"Mon"` |
| any `DateFormatter` pattern | pass-through |

**`timeAgo` output:**

| Elapsed | Output |
|---------|--------|
| < 1 min | `"just now"` |
| < 60 min | `"N minutes ago"` |
| < 24 h | `"N hours ago"` |
| 1 day | `"yesterday"` |
| 2+ days | `"N days ago"` |

**Examples:**

```json
"text": "{{formatDate(trip.startDate, 'medium')}}"
"text": "{{formatDate(appointment.date, 'weekday')}}"
"text": "{{formatTime(appointment.scheduledAt)}}"
"text": "{{formatDuration(elapsedSeconds)}}"
"text": "{{formatMinutes(recipe.prepTime + recipe.cookTime)}}"
"text": "{{ageInYears(dog.dateOfBirth)}} yrs"
"text": "{{daysBetween(trip.startDate, trip.endDate)}} days"
"text": "{{timeAgo(post.createdAt)}}"
```

**`daysUntil` for conditional display:**

```json
"text": "{{daysUntil(vaccination.nextDueDate) < 0 ? 'Overdue' : daysUntil(vaccination.nextDueDate) < 30 ? 'Due soon' : 'Up to date'}}"
```

#### Clock, date arithmetic and the week

Dates are strings: a date `"2026-11-25"` (`yyyy-MM-dd`, a calendar day in the device time zone) or an ISO 8601 date-time with `Z` or an offset (`"2026-11-25T09:30:00Z"`, `"…+01:00"`). Since 0.7.27 a number counts too: milliseconds since 1 January 1970 UTC (`1795599000000` is `"2026-11-25T09:30:00Z"`), an instant like a date-time, so `addDays` on it gives a date-time. A date function given anything else (another string, a boolean, `null`) returns `null`; engines before 0.7.27 return `null` for a number.

| Function | Description | Example output |
|----------|-------------|----------------|
| `now()` | The current instant, UTC, to the millisecond (since 0.7.27; whole seconds before). A whole second has no fraction | `"2026-11-25T09:30:00.250Z"` |
| `timestamp()` / `timestamp(date)` | Milliseconds since 1 January 1970 UTC: of now, or of a date or date-time (`null` for anything else). For countdowns and elapsed times: `ceil((endsAt - timestamp()) / 1000)` seconds left, with `endsAt` a number. Since 0.7.27 | `1795599000250` |
| `today()` | Today's date in the device time zone | `"2026-11-25"` |
| `addDays(date, n)` | `n` days later (`n` truncated, may be negative). Keeps the input's shape: a date gives a date (`n` calendar days on), a date-time gives a date-time `n × 24 h` later | `"2026-12-02"` |
| `addHours(date, n)` | `n` hours later, as a UTC date-time | `"2026-11-25T11:30:00Z"` |
| `startOfDay(date)` | Midnight of the date's day in the device time zone, as a UTC date-time | `"2026-11-24T23:00:00Z"` |
| `startOfWeek(date)` | The first day of the date's week, where the week starts on the locale's first weekday. Keeps the input's shape like `addDays`: a date gives a date, a date-time gives the start of that day as a UTC date-time (like `startOfDay`). Since 0.7.16 | `"2026-11-23"` (de-AT), `"2026-11-22"` (en-US) |
| `weekdayIndex(date)` | The date's position in its week, `0`–`6`, where `0` is the locale's first weekday (a Monday is `0` in de-AT, `1` in en-US). Since 0.7.16 | `2` (de-AT), `3` (en-US) |

`now()` and `today()` re-evaluate when the screen appears and on every `timer` tick; there is no running clock.
`timestamp()` (with no argument) reads the clock like `now()`. Date-times keep their milliseconds through
`addHours` and `addDays` (`addHours(now(), 1)`). For something that should move every frame (a fill
over a time span, a count-up), use an [animated value](actions.md#animated-value) rather than a fast timer.
Since 0.7.27 an expression that reads only the day (`today()`, `daysUntil`, `ageInYears`, without `now()`
in it) is evaluated again only when the calendar day, the time zone or the locale has changed since it
was last evaluated: at the next screen appearance or tick after midnight, or when the app comes back to
the front. One with `now()` or `timeAgo` in it (also `daysUntil(now())`, `formatDate(now(), …)`) follows
every tick. Engines up to 0.7.26 evaluated every `today()` reader on every tick.

**First weekday.** `startOfWeek` and `weekdayIndex` follow the device's region (and the user's "first day of week" setting where the platform has one), not the app's language: Monday in most of Europe (`de-AT`, `de-DE`, `en-GB`, `fr-FR`), Sunday in the US, Canada, Brazil and Japan (`en-US`, `pt-BR`, `ja-JP`), Saturday in some Middle Eastern regions (`ar-EG`, `fa-IR`). They use the CLDR week data of each platform's calendar. The weekday of a date-time is the weekday in the device time zone. Examples for Wednesday 25 November 2026:

| Expression | en-US (Sunday) | de-AT (Monday) |
|------------|----------------|----------------|
| `startOfWeek('2026-11-25')` | `"2026-11-22"` | `"2026-11-23"` |
| `weekdayIndex('2026-11-25')` | `3` | `2` |
| `startOfWeek('2026-11-29')` (a Sunday) | `"2026-11-29"` | `"2026-11-23"` |
| `weekdayIndex('2026-11-29')` | `0` | `6` |
| `startOfWeek('2027-01-01')` (a Friday) | `"2026-12-27"` | `"2026-12-28"` |

`addDays(startOfWeek(d), weekdayIndex(d))` is always `d` for a date `d`.

**Recipe: a week strip.** Seven days of the current calendar week, starting on the locale's first weekday, with today highlighted:

```json
"variables": {
  "weekDays": { "type": "array", "computed": "{{map([0, 1, 2, 3, 4, 5, 6], addDays(startOfWeek(today()), item))}}" },
  "todayIndex": { "type": "number", "computed": "{{weekdayIndex(today())}}" }
}
```

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{weekDays}}" },
    "template": {
      "type": "label",
      "content": {
        "properties": { "text": "{{formatDate(item, 'EEE')}} {{formatDate(item, 'd')}}" },
        "style": { "text": { "color": "{{item == today() ? '#111111' : '#9CA3AF'}}" } }
      }
    }
  }
}
```

`todayIndex` is today's slot in `weekDays` (for a selected index or a scroll position). Engines before 0.7.16 do not know these functions: the expression fails and the text or list comes out empty.

#### Number & Currency

| Function | Description | Example output |
|----------|-------------|----------------|
| `formatCurrency(amount)` | Locale currency | `"$24.99"` |
| `formatCurrency(amount, 'EUR')` | Currency with code | `"€24.99"` |
| `formatNumber(number)` | Thousands separator | `"6,250"` |
| `formatNumber(number, 'percent')` | Percentage | `"86%"` |

**Examples:**

```json
"text": "{{formatCurrency(listing.price)}}"
"text": "{{formatNumber(stats.totalVolume)}} lbs"
"text": "{{formatNumber(accuracy, 'percent')}} accuracy"
```

#### String

| Function | Description | Example output |
|----------|-------------|----------------|
| `plural(count, singular, plural)` | Pluralize with count | `"1 glass"`, `"5 glasses"` |

**Examples:**

```json
"text": "{{plural(glassesConsumed, 'glass', 'glasses')}} of {{dailyGoal}}"
"text": "{{plural(cartItems.length, 'item', 'items')}}"
"text": "{{plural(remaining, 'card left', 'cards left')}}"
```

#### Translation

| Function | Description | Example |
|----------|-------------|---------|
| `i18n(key)` | Look up a translation for the active locale | `{{i18n('cart.title')}}` |

`i18n(key)` resolves `key` against the loaded translation bundle for the current locale, returning the key itself on a miss. Use it when translated text is computed or combined with variables. For static translatable text, prefer the `{"$i18n": "key"}` marker. Both are covered in [localization.md](localization.md).

```json
"text": "{{i18n(item.statusKey)}}"
"text": "{{count}} {{i18n(count == 1 ? 'unit.item' : 'unit.items')}}"
```

#### Regions

| Function | Description | Example |
|----------|-------------|---------|
| `regionName(code)` | A region's name in the user's language, from its ISO 3166 code (any letter case). `""` for anything else | `{{regionName('GB')}}` → `"United Kingdom"` (en), `"Vereinigtes Königreich"` (de) |
| `regionFlag(code)` | The region's flag (an emoji of two regional indicator letters). `""` for anything but two letters | `{{regionFlag('JP')}}` → 🇯🇵 |

Codes are the ISO ones: the United Kingdom is `GB` (`UK` is not a code; lint `inputs.regionCode` says so).
Since 0.7.27; the device's own region is [`system.region`](#system-values).

> Date, number, and currency formatters (`formatDate`, `formatCurrency`, `formatNumber`) also follow the active locale automatically — see [localization.md](localization.md).

---

## Persisted Variables

An app-scope variable with `"persist": true` keeps its value across launches:
a cart, a wishlist, a chosen variant per product.

```json
{
  "variables": {
    "cart": { "type": "array", "initialValue": [], "persist": true },
    "wishlist": { "type": "array", "initialValue": [], "persist": true },
    "selectedVariants": { "type": "object", "initialValue": {}, "persist": true }
  }
}
```

- The engine loads stored values before the first screen renders. A stored value
  replaces `initialValue`. A stored value whose JSON type does not match `type`
  is dropped, and `initialValue` is used (diagnostics: `variable.persist.typeMismatch`).
- Writes are saved after each change (debounced, at most every 0.5s, and on
  app background).
- Storage is per app, as JSON. The app id is `app.id` in app.json (`{"app": {"id": "my-app", "name": "My App"}}`); without it the engine uses `app.bundleId`, then the host's bundle / package id:
  - iOS: `UserDefaults` suite `app8.<appId>`, key `var.<name>`.
  - Android: Jetpack DataStore (Preferences) file `app8_<appId>`, key `var.<name>`.
  - Web: `localStorage` key `app8:<appId>:var.<name>`.
- `persist` on a screen or component variable, or on a `computed` variable, is
  ignored with a `variable.persist.scope` warning.
- `resetVariables` resets a persisted variable to `initialValue` and clears its
  stored value.
- Do not persist secrets. Storage is not encrypted.
- Photos: a persisted variable can hold a `photo://` reference from
  [`capturePhoto`](photos.md); the photo file lives as long as some persisted
  variable mentions it ([cleanup](photos.md#cleanup)).
- Stored values belong to the device, not to a user. A host with sign-in calls
  `App8.clearPersistedData()` (iOS) / `App8.clearPersistedData(context)`
  (Android) when its signed-in user changes, so the next user's apps start from
  `initialValue`. Close running app instances first. The same call deletes the
  apps' stored [photos](photos.md#reset). It also ends the app's session (since 0.7.27): app-scope
  [requests](actions.md#request) and waits stop and write nothing more. Call it only
  after the host has changed its credentials, or use the two steps `App8.endSession()`
  and `App8.startSession()` ([account change](host-integration.md#account-change)).

## On change

> Since 0.7.27 on iOS and the web renderer. Android: planned. Older engines ignore it.

`onChange` runs actions after each change of the variable's value, whoever wrote it, with
`oldValue` and `value` in scope:

```json
{
  "variables": {
    "quantity": {
      "type": "number",
      "initialValue": 1,
      "onChange": [
        { "type": "updateVariable", "variableName": "note", "value": "{{oldValue}} to {{value}}" }
      ]
    }
  }
}
```

- It does not run for the initial value, and not when a write gives a value equal to the
  one before (compared deeply, as for [computed](#computed-variables) values).
- A change made by its own actions does not run them again.
- An app variable's actions run on the screen on show; a screen or component variable's in
  its own scope.
- Not on a `computed` variable: put it on a variable the computation reads.

## Computed Variables

Computed variables automatically recalculate when dependencies change.

- A computed value is evaluated when a variable it reads changes, not when it is read. A
  value that comes out the same as before (lists and objects compared by content, in order,
  with their types) is not passed on, so the lists and labels showing it do not redraw.
  Since 0.7.27 (the web renderer evaluated on every read, iOS passed every list on).
- **Write a value used twice once.** A part written twice in one expression is evaluated
  twice, and inside `map` or `filter` once for every item: a filter whose condition repeats
  the list it filters costs the square of the list's length. Give the part its own computed
  variable and read that:

```json
{
  "variables": {
    "dated": { "type": "array", "computed": "{{map(events, merge(item, {'days': daysUntil(item.date)}))}}" },
    "upcoming": { "type": "array", "computed": "{{sortBy(filter(dated, item.days >= 0), 'days')}}" }
  }
}
```

```json
{
  "variables": {
    "firstName": { "type": "string", "initialValue": "" },
    "lastName": { "type": "string", "initialValue": "" },
    "fullName": {
      "type": "string",
      "computed": "{{firstName + ' ' + lastName}}"
    }
  }
}
```

### Definition Order

**You don't need to order variables manually.** The engine resolves dependencies and initializes variables in the correct order automatically, regardless of how they appear in the JSON object. A computed variable that references sibling variables will always be initialized after them, even if it's listed first in the definition.

```json
{
  "variables": {
    "displayedTasks": {
      "type": "array",
      "computed": "{{currentFilter == 'all' ? tasks : filter(tasks, item.done == false)}}"
    },
    "currentFilter": { "type": "string", "initialValue": "all" },
    "tasks": { "type": "array", "initialValue": [] }
  }
}
```

In this example, `displayedTasks` is listed first but depends on `currentFilter` and `tasks`. The engine detects this and initializes `currentFilter` and `tasks` first.

#### An expression as `initialValue`

An `initialValue` written as an expression is evaluated **once**, when the variable is defined, in the scope that exists then: app variables, `system`, `screen`, the screen's navigation params, and the variables of the same `variables` object it reads (those are defined first, as for `computed`). Variables that read nothing of their batch are defined in name order. A lone `{{…}}` keeps the type of its value (a number, a boolean, an object); text around it makes a string. Unlike `computed`, the variable does not follow what it read: it changes only when written. `resetVariables` restores the value the expression had at definition. A screen opened again with new params evaluates the expressions that read those params again.

```json
{
  "variables": {
    "pageSize": { "type": "number", "initialValue": 20 },
    "limit": { "type": "number", "initialValue": "{{pageSize * 2}}" },
    "title": { "type": "string", "initialValue": "{{itemName}} ({{limit}})" }
  }
}
```

`limit` starts at `40` (a number), `title` at `"Desk (40)"` when the screen opens with `itemName: "Desk"`. Writing `pageSize` later leaves `limit` as it is.

### Form Validation Example

```json
{
  "variables": {
    "email": { "type": "string", "initialValue": "" },
    "password": { "type": "string", "initialValue": "" },
    "isEmailValid": {
      "type": "boolean",
      "computed": "{{email.length > 0}}"
    },
    "isPasswordValid": {
      "type": "boolean",
      "computed": "{{password.length >= 8}}"
    },
    "isFormValid": {
      "type": "boolean",
      "computed": "{{isEmailValid && isPasswordValid}}"
    }
  }
}
```

> **Note**: Computed variables cannot be modified directly via actions.

---

## Object Variables with Schema

When a screen accepts an object via navigation params, use `schema` to document its expected shape. This links the variable to a datasource definition so tooling and the engine know what fields to expect.

```json
"variables": {
  "listing": {
    "type": "object",
    "schema": "datasources/listings"
  }
}
```

The `schema` field is informational — it doesn't validate or populate the variable at runtime. Values arrive via navigation params as usual.

---

## Preview Hints

`preview` provides a sample value for standalone rendering (e.g. opening a detail screen directly without navigating from a list). It is **only used during `renderScreen()` calls** — normal navigation always injects real params first, so preview never fires in production flows.

Two forms are supported:

### Literal value

```json
"city": {
  "type": "object",
  "schema": "datasources/cities",
  "preview": {
    "value": { "cityName": "San Francisco", "cityId": "sf", "population": "874,961", "country": "USA" }
  }
}
```

### Datasource item

Picks the item at `index` from a datasource's `data` array (defaults to `0`):

```json
"listing": {
  "type": "object",
  "schema": "datasources/listings",
  "preview": { "source": "datasources/listings", "index": 0 }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `value` | any | Literal sample value to inject |
| `source` | string | Datasource path to pick an item from |
| `index` | number | Index into the datasource array (default: `0`) |

> **Note**: `value` takes priority if both `value` and `source` are set.

---

## Input Parameters

Screens can accept input parameters from navigation.

### Defining Parameters

```json
{
  "type": "screen",
  "content": {
    "inputParameters": {
      "userId": { "type": "string", "required": true },
      "showHeader": { "type": "boolean", "required": false }
    }
  }
}
```

### Passing Parameters

```json
{
  "type": "navigation",
  "nextScreen": "userProfile",
  "params": {
    "userId": "{{selectedUserId}}",
    "showHeader": true
  }
}
```

### Using Parameters

Parameters are available as regular variables:

```json
"text": "{{userId}}"
"hidden": "{{!showHeader}}"
```

A label whose text reads a name that is not defined anywhere, such as a parameter the
`navigation` action did not pass, shows nothing in its place: `"Due {{dueDate}}"` reads
`Due `. Other errors in the expression (a syntax error) still show the text as written.
Before 0.7.27 the label showed the raw `{{dueDate}}`.

A parameter the `navigation` action did not pass is not defined at all: it is not `null`.
Every expression that reads it fails, `{{showHeader == null}}` and `{{!showHeader}}`
included, and the property keeps its default ([Expressions that fail](#expressions-that-fail)):

| Where | A condition that reads a parameter not passed |
|-------|-----------------------------------------------|
| `if` action | runs `else` |
| `isHidden` | the component is shown |
| `isEnabled`, `interaction.enabled` | enabled |
| a label's text | the part reads as empty |

To give a parameter a value when it is not passed, declare it as a screen variable of the
same name without `initialValue`. The passed value fills it; without one it holds its type's
empty value (`false`, `""`, `0`, `[]`, `null` for an object), and `{{!showHeader}}` is `true`.

```json
"inputParameters": { "showHeader": { "type": "boolean", "required": false } },
"variables": { "showHeader": { "type": "boolean" } }
```

Do not give such a variable an `initialValue`: App8 iOS then keeps the `initialValue` and
the passed value is not seen (the web renderer gives the passed value). Web renderers before
0.7.27 gave a screen variable without `initialValue` `null` instead of its type's empty value.

---

## Variable Binding

**Binding** creates a two-way reactive link between a UI input component and a named variable. When the user types, the variable updates. When the variable changes via an action, the field updates.

### `bindVariable` (input components)

`bindVariable` works the same way across every input component — [textField](components/text-field.md), [textView](components/text-view.md), [toggle](components/toggle.md), [slider](components/slider.md), [picker](components/picker.md), [datePicker](components/date-picker.md), and [pageControl](components/page-control.md). Each binds its natural type (string, boolean, number, or ISO-date string). See [forms.md](forms.md) for putting them together.

Set `bindVariable` to the **variable name** — no `{{}}` braces.

```json
{
  "type": "textField",
  "content": {
    "properties": {
      "placeholder": "Email",
      "bindVariable": "email"
    }
  }
}
```

The variable must be declared at the screen level:

```json
"variables": {
  "email": { "type": "string", "initialValue": "" }
}
```

Any label that references `{{email}}` updates live as the user types.

A text field or text view writes its text into the variable 50 ms after the last
keystroke, and at once before any action runs (a tap on a button, Return, `onSubmit`) and
when it loses focus: an action always reads what is in the field. Before 0.7.27, iOS wrote
it only after the 50 ms, and an action run within them read the text as it was before.

### Map Output Bindings

Map components write their runtime state into target variables. These are **write-only** — the map pushes values into the variable; use the variable name wrapped in `{{}}`.

| Property | Description |
|----------|-------------|
| `regionBinding` | Writes current visible map region into the variable |
| `selectedAnnotationBinding` | Writes the tapped annotation ID into the variable |
| `userLocationBinding` | Writes the user's current coordinate into the variable |

```json
"properties": {
  "regionBinding": "{{mapRegion}}",
  "selectedAnnotationBinding": "{{selectedId}}",
  "userLocationBinding": "{{userCoord}}"
}
```

### Full Example — Live Bound Input

```json
{
  "type": "screen",
  "content": {
    "variables": {
      "name": { "type": "string", "initialValue": "" }
    },
    "children": [
      {
        "id": "nameField",
        "type": "textField",
        "content": {
          "properties": { "placeholder": "Your name", "bindVariable": "name" },
          "layout": { "height": 48, "constraints": [
            { "type": "leading", "target": "superview", "constant": 24 },
            { "type": "trailing", "target": "superview", "constant": -24 },
            { "type": "top", "target": "superview", "constant": 120 }
          ]}
        }
      },
      {
        "id": "greeting",
        "type": "label",
        "content": {
          "properties": { "text": "Hello, {{name}}!" },
          "layout": { "constraints": [
            { "type": "top", "target": "sibling(nameField)", "attribute": "bottom", "constant": 16 },
            { "type": "centerX", "target": "superview" }
          ]}
        }
      }
    ]
  }
}
```

---

## Collection Item Variables

Inside collection templates, special variables are available.

| Variable | Description |
|----------|-------------|
| `{{item}}` | Current item data |
| `{{item.$index}}` | 0-based item index |
| `{{$parent}}` | Parent scope (screen variables) |
| `{{$parent.$parent}}` | Grandparent scope |

### Example

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{users}}" },
    "template": {
      "type": "view",
      "content": {
        "children": [
          {
            "type": "label",
            "content": {
              "properties": {
                "text": "{{item.$index + 1}}. {{item.name}}"
              }
            }
          },
          {
            "type": "button",
            "content": {
              "properties": {
                "icon": "{{$parent.likedIds.includes(item.id) ? 'heart.fill' : 'heart'}}"
              },
              "actions": {
                "tap": {
                  "type": "toggleArrayValue",
                  "variableName": "$parent.likedIds",
                  "value": "{{item.id}}"
                }
              }
            }
          }
        ]
      }
    }
  }
}
```

### Accessing Screen Variables from Template

Use `$parent` to access screen-level variables:

```json
"hidden": "{{!$parent.showDetails}}"
"text": "{{$parent.currency}} {{item.price}}"
```

---

## Expression Examples

### Conditional Display

```json
"isHidden": "{{!isLoggedIn}}"
"alpha": "{{isEnabled ? 1.0 : 0.5}}"
```

### Dynamic Text

```json
"text": "{{items.length}} {{items.length == 1 ? 'item' : 'items'}}"
"text": "{{isLoading ? 'Loading...' : 'Submit'}}"
```

### Dynamic Styles

```json
"style": {
  "tintColor": "{{isSelected ? '#007AFF' : '#999999'}}"
}
```

### Form Validation

```json
"isEnabled": "{{email.length > 0 && password.length >= 6}}"
```

### List Position

```json
"text": "{{item.$index + 1}} of {{$parent.items.length}}"
```
