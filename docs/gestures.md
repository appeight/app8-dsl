# Gestures

`content.gestures` binds **continuous** interaction quantities to variables. It
sits alongside `actions` but is a different concept:

| | `actions` | `gestures` |
|---|---|---|
| Fires | a one-shot **action** (navigate, setVariable, emit…) | a continuous **variable write** |
| Trigger | discrete recognition (`tap`, `longPress`) | a dragging recognizer (`pan`) |
| Output | runs an `Action` | streams raw numbers into variables |

A gesture is a **raw primitive**: it emits geometry-free quantities (translation,
velocity, location) and writes them straight into variables. Turning those into a
meaningful value — a slider "progress", a parallax offset, a rubber-band amount —
is **your** job, expressed with an [expression](variables.md) or a
[computed variable](variables.md), not baked into the gesture. This keeps the
primitive generic: the same `pan` drives sliders, knobs, scrubbers, drag-to-set
dials, and anything else.

> The binding convention is the same one used by `scrollOffsetVariable` and
> [`bindVariable`](forms.md): each value is a **bare variable name** (no `{{ }}`),
> and the engine writes to it as the interaction updates.

## `pan`

A drag recognizer. Every field is optional — only the variables you name get
written. Values are in the gesture view's own coordinate space.

| Field | Writes | Units |
|-------|--------|-------|
| `translationX` / `translationY` | cumulative drag since it began (see [Where translation counts from](#where-translation-counts-from)) | points |
| `velocityX` / `velocityY` | current drag velocity | points / second |
| `locationX` / `locationY` | touch position within the view's bounds | points |

```json
"content": {
  "gestures": {
    "pan": { "locationY": "dragY", "velocityY": "flingVelocity" }
  }
}
```

A `pan` that binds `locationX`/`locationY` also responds to a **tap** (a tap is a
zero-distance drag), so tap-to-set works for free. The recognizer coexists with an
`actions.tap` on the same component.

> **Where it applies:** `gestures` is recognized on `view` components (and anything
> built on the view container); a [`pinch`](#pinch) also on an `image`. It is accepted but inert on specialized components
> like `collection` and `map`, which manage their own gestures — declare the
> `gestures` block on a wrapping `view` instead.

> **Future:** `swipe` and `rotate` slot in beside `pan` and `pinch` as additional
> recognizers under `gestures`.

## Pan actions

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> ignore the three lists (a `pan` with only actions does nothing there).

A `pan` can also run [actions](actions.md) as the drag goes:

| Field | Runs |
|-------|------|
| `onBegan` | once, when the finger has moved far enough to be a drag (about 10 points) |
| `onChanged` | on every move after that |
| `onEnded` | once, when the finger lifts (or the system cancels the drag) |

Each list runs with `pan` in scope, in the view's own points:

| Reference | Value |
|-----------|-------|
| `pan.x` / `pan.y` | where the finger is, from the view's top leading corner (not clamped: the finger may leave the view) |
| `pan.translation.x` / `pan.translation.y` | how far the finger has moved since the drag began |
| `pan.velocity.x` / `pan.velocity.y` | how fast it moves, points per second |

The view's size is in scope too, as [`view.width` and `view.height`](variables.md#reserved-view-geometry).

### Where translation counts from

Translation (`translationX`/`translationY` and `pan.translation`) counts from
where the drag **began**, not from where the finger went down, as
`UIPanGestureRecognizer.translation(in:)`: the slop is not part of it. The
drag begins once the finger is more than 10 points from the touch down along
x **or** along y (the slop is per axis: a 45° drag begins at (10, 10), about
14 points away), and translation counts from the point on the finger's path
where it crossed that line. A finger that goes down at y 300 and lifts at
y 420 reads a translation of 110, slow or fast, in any direction, also for a
view inside a scroll view. At `onBegan` the translation is 0 or the bit of the
last move past the line; before the drag begins a bound translation reads 0.
So a banner that follows `pan.translation.y` trails the finger by 10 points:
add 10 in the expression only when it must sit under the finger exactly.

Until the finger has moved past the slop the touch belongs to the view's
children, so a tap on a child still runs the child's `tap`. Once the drag
begins it belongs to the pan; when it ends, no tap fires. A pan with only
action lists binds neither axis, so it takes drags in any direction; bind a
variable on one axis (for example `translationX`) to make it take only
drags along that axis. Its variables keep working as before beside the lists.

```json
"gestures": {
  "pan": {
    "onChanged": [
      { "type": "updateVariable", "variableName": "dragged", "value": "{{pan.translation.y}}" }
    ],
    "onEnded": [
      { "type": "updateVariable", "variableName": "open", "value": "{{pan.translation.y > 80 || pan.velocity.y > 600}}" },
      { "type": "updateVariable", "variableName": "dragged", "value": 0 }
    ]
  }
}
```

### A selection that follows the finger

In a [custom tab bar component](components/tab-bar-screen.md#custom-bar-component)
a pan on the bar can select the tab under the finger while it moves. The bar
moves its selection to each new tab with its usual animation (the
`selectionProgress` it draws from), so the selection follows the finger and
settles on the tab where the finger lifts. A tap on a tab still selects it.

```json
{
  "id": "slidingBar",
  "type": "view",
  "content": {
    "layout": { "top": 0, "leading": 12, "trailing": -12, "bottom": 0 },
    "gestures": {
      "pan": {
        "onChanged": [
          {
            "type": "selectTab",
            "tabId": "{{tabs[min(max(floor(pan.x / (view.width / length(tabs))), 0), length(tabs) - 1)].id}}"
          }
        ]
      }
    },
    "children": [
      {
        "type": "collection",
        "id": "barItems",
        "content": {
          "properties": {
            "data": "{{tabs}}",
            "layout": { "type": "grid", "columns": 4, "itemHeight": 52, "scrollEnabled": false }
          },
          "template": {
            "type": "label",
            "id": "barItem",
            "content": {
              "properties": { "text": "{{item.label}}" },
              "style": { "text": { "fontSize": 12, "alignment": "center", "color": "{{item.index == selectedIndex ? '#111111' : '#8A8A8A'}}" } },
              "accessibility": { "label": "{{item.label}}", "traits": ["tab"] },
              "actions": { "tap": [{ "type": "selectTab", "tabId": "{{item.id}}", "reselect": true }] }
            }
          },
          "layout": { "top": 0, "leading": 0, "trailing": 0, "bottom": 0 }
        }
      }
    ]
  }
}
```

`tabs` holds the tabs shown, so the expression divides the bar into as many
equal slots as there are tabs; `min` and `max` keep the index inside the
list when the finger leaves the bar. `selectTab` to the tab already selected
does nothing, so the action runs on every move without effect until the
finger crosses into the next slot.

## `pinch`

> Since 0.7.27 on the web renderer; iOS and Android are planned. Earlier engines
> ignore it.

A two-finger pinch on a `view` or an `image`. One finger does nothing (a list or
pager under it still scrolls); when the second finger comes down the pinch takes
both, and the component's taps and the scroll view around it let go of the touch.

| Field | Writes / does |
|-------|---------------|
| `scale` | variable: the distance between the fingers over their distance when the pinch began (`1` at the start, above 1 apart) |
| `locationX` / `locationY` | variables: the midpoint between the fingers, in the view's points from its top leading corner |
| `zoom` | `true`, or `{ "maxScale": 3 }`: the component zooms in place under the fingers ([In-place zoom](#in-place-zoom)) |
| `onBegan` / `onChanged` / `onEnded` | actions, when the second finger comes down, on every move, and when the fingers lift (or the system cancels the touch) |

The action lists run with `pinch` in scope: `pinch.scale` (as `scale` above),
`pinch.x` and `pinch.y` (the midpoint), and the view's size as
[`view.width` and `view.height`](variables.md#reserved-view-geometry).

### In-place zoom

With `zoom` the component itself grows under the fingers and goes back when they
lift, as a product photo in a gallery does. Nothing is laid out again: the zoom
is drawn on top of the component's own frame and transform properties.

- The point the fingers came down on stays under their midpoint: the component
  scales about its centre by the zoom and moves by
  `(1 - zoom) * (anchor - centre) + (midpoint - anchor)` on each axis.
- From `1` to `maxScale` (default `3`, at least `1`; an expression, for example
  from the photo's pixel size) the zoom follows the fingers. Past `maxScale` and
  below `1` it resists: an overflow of `x` adds `d * (1 - 1 / (0.55 * x / d + 1))`,
  with `d = 2` above and `d = 0.5` below.
- It is drawn above its neighbours, but inside the nearest scroll view or list,
  which still clips it.
- When the fingers lift it springs back to its own frame (0.3 s, damping 0.9:
  iOS `UIView.animate(withDuration: 0.3, usingSpringWithDamping: 0.9)`). A pinch
  that starts during the spring back catches it where it is.
- Use `onBegan` / `onEnded` to change the look while it is zoomed (for example a
  variable that drops the photo's corner radius).

```json
{
  "type": "image",
  "id": "galleryPhoto",
  "content": {
    "properties": { "url": "{{item.url}}" },
    "gestures": {
      "pinch": {
        "zoom": { "maxScale": "{{min(item.width / 390, item.height / 520) / 3}}" },
        "onBegan": [{ "type": "updateVariable", "variableName": "zooming", "value": true }],
        "onEnded": [{ "type": "updateVariable", "variableName": "zooming", "value": false }]
      }
    }
  }
}
```

Platforms: web since 0.7.27. iOS planned: a `UIPinchGestureRecognizer` on the
view, its `transform` set to the scale then the translation above, the clipping
of its ancestors up to the list cell turned off while it zooms.

## Recipe: a custom vertical slider (glass brightness capsule)

This is the canonical example of composing a bespoke control from primitives — **no
custom component needed**. A glass capsule whose fill rises from the bottom and whose
value you drag or tap to set:

```json
{
  "type": "screen",
  "id": "brightness-demo",
  "content": {
    "variables": {
      "dragY": { "type": "number", "initialValue": 100 },
      "brightness": { "type": "number", "computed": "{{ max(0, min(100, (200 - dragY) / 2)) }}" }
    },
    "children": [
      {
        "id": "capsule",
        "type": "view",
        "content": {
          "gestures": { "pan": { "locationY": "dragY" } },
          "style": {
            "material": [
              { "id": "g", "type": "visualEffect", "content": { "glass": "normal", "container": true } },
              { "id": "c", "type": "corner", "content": { "radius": "capsule" } }
            ]
          },
          "layout": {
            "constraints": [
              { "type": "centerX", "target": "superview" },
              { "type": "centerY", "target": "superview" },
              { "type": "width", "constant": 90 },
              { "type": "height", "constant": 200 }
            ]
          },
          "children": [
            {
              "id": "fill",
              "type": "view",
              "content": {
                "style": { "material": [ { "id": "f", "type": "fill", "content": { "solid": "#EAF4FFE6" } } ] },
                "layout": {
                  "height": "{{ brightness * 2 }}",
                  "constraints": [
                    { "type": "leading", "target": "superview" },
                    { "type": "trailing", "target": "superview" },
                    { "type": "bottom", "target": "superview" }
                  ]
                }
              }
            },
            {
              "id": "sun",
              "type": "icon",
              "content": {
                "properties": { "type": "symbol", "name": "sun.max.fill" },
                "style": { "symbolFontSize": 28, "color": "#FFC400" },
                "layout": { "constraints": [
                  { "type": "centerX", "target": "superview" },
                  { "type": "bottom", "target": "superview", "constant": -24 }
                ] }
              }
            }
          ]
        }
      }
    ]
  }
}
```

How the pieces fit:

1. **Drag input** — `gestures.pan` writes the raw touch Y (`dragY`, 0 at top) on the
   capsule. Dragging *or* tapping updates it.
2. **Mapping (your UX, at the component level)** — `brightness` is a
   [computed variable](variables.md): `(200 - dragY) / 2`, clamped to 0–100. The `200`
   is the capsule's known height. (For a flexibly-sized control, reference
   [`view.height`](variables.md) instead of a literal.)
3. **Fill from the bottom** — the `fill` child's `height` expression `{{ brightness * 2 }}`
   re-resolves whenever `brightness` changes, growing the fill up from the pinned bottom.
4. **Glass that morphs** — `container: true` hosts the fill + icon *inside* the glass, and
   `"radius": "capsule"` gives the true glass capsule edge.
5. **React elsewhere** — anything bound to `{{ brightness }}` (an overlay's `alpha`, a label)
   updates live as you drag.

See [styles.md](styles.md#glass-as-a-content-container) for container glass and
[variables.md](variables.md) for computed variables and `view.*` geometry.
