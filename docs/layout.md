# Layout

Layout defines component position and size using dimension properties or explicit constraints.

## Layout Structure

```json
{
  "layout": {
    "width": 200,
    "height": 50,
    "leading": 20,
    "trailing": -20,
    "top": 100,
    "bottom": null,
    "ignoresSafeArea": false,
    "constraints": [],
    "contentHuggingPriority": { "h": "defaultLow", "v": "defaultHigh" },
    "contentCompressionResistancePriority": { "h": "required", "v": "defaultHigh" }
  }
}
```

| Field | Description |
|-------|-------------|
| `width`, `height` | Dimension shorthand. See [Dimensions](#dimensions). |
| `leading`, `trailing`, `top`, `bottom` | Edge shorthand to parent: the constant of an edge constraint, so an inset is negative for `trailing` and `bottom`. See [Position Properties](#position-properties). |
| `ignoresSafeArea` | When true, `top` is measured from the screen edge instead of the safe area. |
| `constraints` | Array of explicit constraints. See [Constraints](#constraints). |
| `contentHuggingPriority` | Per-axis hugging priority (resistance to growing past intrinsic). See [Hugging & Compression Resistance](#hugging--compression-resistance). |
| `contentCompressionResistancePriority` | Per-axis compression-resistance priority (resistance to shrinking below intrinsic). |

---

## Dimensions

Three types of dimension values:

| Type | Format | Example | Description |
|------|--------|---------|-------------|
| Fixed | number | `100` | Absolute value in points |
| Fraction | string | `"50%"` | Relative to parent |
| Expression | string | `"{{var}}"` | Variable-based |

### Fixed Dimensions

```json
{
  "layout": {
    "width": 200,
    "height": 50
  }
}
```

### Relative Dimensions

```json
{
  "layout": {
    "width": "80%",
    "height": "50%"
  }
}
```

A percentage of the parent's size. The long form is `{ "type": "fraction", "value": 0.8 }`.
iOS reads the percentage form since 0.7.26; use the long form for older engines.

### Expression Dimensions

```json
{
  "layout": {
    "width": "{{containerWidth - padding * 2}}",
    "height": "{{isExpanded ? 200 : 50}}"
  }
}
```

Expressions work for `width` and `height` of every component since 0.7.26. Up to
0.7.25 iOS resolved them only for `view` and ignored them elsewhere. To size by
the phone, read [`screen.width`](variables.md#reserved-screen-size).

A negative or null value is no length: the width or height constraint goes and
the content decides, as when the key is left out. An expression that changes
from a number to null drops the constraint, and a number brings it back; a
reused collection cell takes its new item's value. Since 0.7.27; earlier iOS
engines kept the last number.

```json
{ "layout": { "height": "{{item.subtitle ? null : 0}}" } }
```

---

## Position Properties

Position relative to the parent view. Each property is the constant of a
constraint from the component's edge to the same edge of its parent
(`component.edge = parent.edge + value`), as in [Constraints](#constraints):

| Property | Description |
|----------|-------------|
| `leading` | Offset of the leading edge from the parent's leading edge; positive moves it in |
| `trailing` | Offset of the trailing edge from the parent's trailing edge; an inset is negative (`-16` keeps it 16 points in) |
| `top` | Offset of the top edge from the parent's top edge (the safe area's unless `ignoresSafeArea`); positive moves it down |
| `bottom` | Offset of the bottom edge from the parent's bottom edge; an inset is negative (`-20` keeps it 20 points above) |

> **Note:** For centering, use constraints with `centerX` and `centerY` attributes. See [Constraints](#constraints) section.

### Horizontal Centering

Insets the same on both sides, with the width left to them:

```json
{
  "layout": {
    "leading": 20,
    "trailing": -20
  }
}
```

A fixed width is centred with a `centerX` constraint instead.

### Full Width with Margins

```json
{
  "layout": {
    "leading": 16,
    "trailing": -16
  }
}
```

### Positioned from Top

```json
{
  "layout": {
    "leading": 20,
    "trailing": -20,
    "top": 100,
    "height": 50
  }
}
```

### Positioned from Bottom

```json
{
  "layout": {
    "leading": 20,
    "trailing": -20,
    "bottom": -20,
    "height": 50
  }
}
```

---

## Size Properties

| Property | Description |
|----------|-------------|
| `width` | Component width |
| `height` | Component height |

### Intrinsic Size

Omit width/height for intrinsic sizing (label, button):

```json
{
  "type": "label",
  "content": {
    "properties": { "text": "Hello" },
    "layout": {
      "top": 100,
      "leading": 20
    }
  }
}
```

### Fixed Size

```json
{
  "layout": {
    "width": 200,
    "height": 50
  }
}
```

---

## Hugging & Compression Resistance

Auto Layout uses two per-axis priorities to decide which views grow or shrink when the parent has slack or overflow. They only have an effect on views that have an **intrinsic content size** (labels, images, icons, buttons, text fields, stack views with intrinsic-sized children, etc.).

| Property | Direction | Meaning |
|----------|-----------|---------|
| `contentHuggingPriority` | Resists growing past intrinsic | Higher = view stays close to intrinsic when there's slack |
| `contentCompressionResistancePriority` | Resists shrinking below intrinsic | Higher = view holds its intrinsic when there's overflow |

Each takes an object with `h` (horizontal axis) and/or `v` (vertical axis), values from the [Priorities table](#priorities).

```json
{
  "layout": {
    "contentHuggingPriority": { "h": "defaultLow", "v": "defaultHigh" },
    "contentCompressionResistancePriority": { "v": "required" }
  }
}
```

Either axis is optional — only specified axes are written; unspecified axes keep UIKit defaults (e.g. `UILabel`'s vertical hugging stays at 250).

### When you'd use it

When a vertical stack has slack to distribute, AL grows whichever arranged subview has the **lowest** vertical hugging. To stop a content view (label, image, etc.) from being stretched and instead push the slack into spacers, raise that content view's `contentHuggingPriority.v` above the spacers' equality priority.

```json
"headlineGroup": { "layout": { "contentHuggingPriority": { "v": "defaultHigh" } } }
```

Combined with a spacer that uses `= preferred @ defaultLow`, AL prefers stretching the spacer (cost 250) over breaking the group's hugging (cost 750). Same idea in reverse for `contentCompressionResistancePriority` under overflow.

### Wrappers and intrinsic content size

Each component wrapper in the engine forwards its `intrinsicContentSize` from its inner UIKit element (label, button, image view, stack view, etc.). That means hugging / CR priorities applied to the wrapper actually defend a real number when an ancestor stack distributes space — they aren't no-ops on the wrapper level.

Generic containers (`view`, `scrollView`, `collection`, `tableView`, `map`) intentionally have *no* intrinsic content size, so hugging / CR priorities on those have no effect unless the container's height or width is otherwise driven by constraints. Use sibling-dimension equality or self-dimension constraints when you need to pin a generic container's size.

---

## Constraints

For complex layouts, use explicit constraints.

### Constraint Structure

<!-- @dsl-skip: constraint structure placeholder -->
```json
{
  "type": "attributeName",
  "target": "targetType",
  "attribute": "targetAttribute",
  "constant": 0,
  "multiplier": 1.0,
  "op": "=",
  "priority": "required"
}
```

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `type` | Attribute | Yes | Attribute to constrain |
| `target` | Target | No | What to constrain to. **Omit** for a self-dimension constraint (only valid when `type` is `width` or `height`) |
| `attribute` | Attribute | No | Target's attribute (defaults to same as `type`). See [Attribute pairs](#attribute-pairs) |
| `constant` | number / expression / object | No | Offset value. An expression follows its variables live; `{ "value": …, "animation": … }` animates a change. See [Live constants](#live-constants) |
| `multiplier` | number | No | Multiplies the target's attribute (default 1): a dimension scales the target's dimension; on a position (edges, centres) it scales the target's position measured in the superview's bounds. See [Multipliers on positions](#multipliers-on-positions) |
| `op` | Relation | No | Relation between the two sides: `"="` (default), `"<="`, `">="` |
| `priority` | Priority | No | Constraint priority (default: required). See [Priorities](#priorities) |

### Attributes

| Value | Description |
|-------|-------------|
| `leading` | Left edge |
| `trailing` | Right edge |
| `top` | Top edge |
| `bottom` | Bottom edge |
| `centerX` | Horizontal center |
| `centerY` | Vertical center |
| `width` | Width dimension |
| `height` | Height dimension |

### Targets

| Value | Description |
|-------|-------------|
| `superview` | Parent view |
| `safeArea` | Superview's safe area layout guide |
| `safeArea(id)` | Safe area layout guide of the sibling component with that ID |
| `sibling(id)` | Another component by ID |
| `keyboard` | Keyboard frame |

A bare ID (`"target": "photo"`) is read as `sibling(photo)` by every engine,
for compatibility with older bundles. Write `sibling(id)`: a bare ID can't be
told apart from a keyword (a component named `superview` or `keyboard`), and
bundle lint and the web renderer warn on it (`constraint.bareTarget`, since
0.7.12).

### Attribute pairs

`type` and `attribute` must be on the same axis. These pairs relate as written:

| `type` | `attribute` |
|--------|-------------|
| `leading`, `trailing` | `leading`, `trailing`, `centerX` |
| `top`, `bottom` | `top`, `bottom`, `centerY` |
| `centerX` | `centerX`, `leading`, `trailing` |
| `centerY` | `centerY`, `top`, `bottom` |
| `width`, `height` | `width`, `height` |

Any other pair relates like to like (`type` to the same attribute). An edge on a
centre makes two halves without multipliers:

<!-- @dsl-skip: constraint fragment -->
```json
{ "type": "trailing", "target": "superview", "attribute": "centerX", "constant": -6 }
```

> Edges on a centre (`leading`/`trailing` → `centerX`, `top`/`bottom` → `centerY`)
> since 0.7.9 on iOS, Android and the web renderer. Engines up to 0.7.8 relate
> them like to like (the view spans the whole superview); `width` with
> `multiplier: 0.5` works on every version.

### Multipliers on positions

On a position (`leading`, `trailing`, `top`, `bottom`, `centerX`, `centerY`) the
multiplier scales the target's position measured from the superview's leading
or top edge, as UIKit does: `type = target.attribute × multiplier + constant`,
all in the superview's bounds. So a multiplier of 2 on `centerX` to the
superview's `centerX` puts the view's centre on the superview's trailing edge,
and `fx × 2` puts it at the fraction `fx` of the superview's width, wherever the
superview itself sits on screen. Hotspot markers at fractions of a frame:

<!-- @dsl-skip: constraint fragment -->
```json
{ "type": "centerX", "target": "superview", "multiplier": 1.24 },
{ "type": "centerY", "target": "superview", "multiplier": 0.70 }
```

This marker's centre is at 62% of the frame's width and 35% of its height. A
sibling target is measured in the same superview's bounds. A multiplier of 0 on a
position is ignored (UIKit rejects it), and safe-area guides take no multiplier.

> Since 0.7.17 on iOS and Android. Earlier engines ignored a multiplier on a
> position (the view sat as if it were 1: every marker in the middle); the web
> renderer applied it but also scaled the superview's own offset on screen. To
> support older engines, size an empty view from the frame's corner
> (`width` × 2fx, `height` × 2fy of the frame) and centre the marker on its
> trailing and bottom edges.

### Relations (`op`)

Default is `"="` (equality). The two inequality operators turn a constraint into a one-sided bound, which AL must respect but is free to satisfy with any value on the allowed side. Combine equality at low priority with an inequality at required priority to express "prefer X, but at least/at most Y."

| `op` | Meaning |
|------|---------|
| `"="` (default) | Equality — `a == b + constant` |
| `">="` | Greater-than-or-equal — `a >= b + constant` |
| `"<="` | Less-than-or-equal — `a <= b + constant` |

```json
{ "type": "height", "constant": 16, "op": ">=" }
{ "type": "height", "constant": 50, "priority": "defaultLow" }
```

The first installs `self.height >= 16 @ required` (a non-negotiable floor). The second installs `self.height = 50 @ defaultLow` (a preferred height that AL can break under pressure). Together they describe a flexible spacer.

### Priorities

Constraint priorities decide which constraints AL keeps satisfied first when there's a conflict. Lower-priority constraints break before higher-priority ones.

A priority value is either a **named** string or a **raw number**:

| Named | Numeric | Use for |
|-------|---------|---------|
| `"required"` | `1000` | Must be satisfied (default if `priority` is omitted) |
| `"defaultHigh"` | `750` | Strong preference — used by default UILabel CR and similar |
| `"defaultLow"` | `250` | Weak preference — default UIView hugging |
| `"fittingSizeLevel"` | `50` | Used for `systemLayoutSizeFitting` direction |
| `"dragThatCanResizeScene"` | `510` | macOS resize-while-dragging |
| `"dragThatCannotResizeScene"` | `490` | macOS drag without resize |
| `"sceneSizeStayPut"` | `500` | macOS scene size lock |
| any number | `e.g. 500` | Custom priority in `1…1000` |

```json
{ "type": "height", "constant": 50, "priority": "defaultHigh" }
{ "type": "height", "constant": 50, "priority": 500 }
```

### Live constants

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> take only expressions over `screen` (worked out once, see
> [Numbers that follow the screen](variables.md)) and drop a constraint whose
> constant reads anything else.

A `constant` may be an expression over any variable in scope. The constraint
follows it: when a variable changes, the view moves (and the views constrained
to it move with it). A change applies at once; wrap the value with an
`animation` to animate it, as for [per-property animations](animations.md#per-property-animations):

```json
{
  "type": "view",
  "id": "progressMarker",
  "content": {
    "layout": {
      "constraints": [
        { "type": "leading", "target": "superview", "constant": { "value": "{{progress * 300}}", "animation": { "duration": 0.3, "curve": "easeOut" } } },
        { "type": "top", "target": "superview", "constant": "{{expanded ? 120 : 64}}" },
        { "type": "width", "constant": 12 },
        { "type": "height", "constant": 12 }
      ]
    }
  }
}
```

- The value is a number of points. An expression that gives no number keeps the
  last value (0 at first).
- The first layout never animates. With reduced motion a change applies at once.
- Inside a list cell or a section header the expression reads the cell's `item` or
  the header's `section`.

### Self-Dimension Constraints

Omit `target` to constrain `width` or `height` of the view to a constant — useful for min/max clamps and priority-bearing preferred sizes.

```json
{
  "layout": {
    "constraints": [
      { "type": "height", "constant": 16, "op": ">=" },
      { "type": "height", "constant": 50, "priority": "defaultLow" }
    ]
  }
}
```

This view's height stays in `[16, ∞)`, prefers `50`, and yields toward the floor under pressure.

### Sibling Dimension Equality

Use a sibling target with `width` or `height` to match dimensions across components.

```json
{
  "layout": {
    "constraints": [
      { "type": "height", "target": "sibling(safeCard)", "attribute": "height" }
    ]
  }
}
```

This pins `self.height == safeCard.height @ required`. Combined with content-driven sizing on the target, it makes two siblings stay visually equal without hardcoding a value.

---

## Common Constraint Patterns

### Center in Parent

```json
{
  "layout": {
    "constraints": [
      { "type": "centerX", "target": "superview" },
      { "type": "centerY", "target": "superview" }
    ],
    "width": 200,
    "height": 100
  }
}
```

### Below Another Component

```json
{
  "layout": {
    "constraints": [
      { "type": "top", "target": "sibling(titleLabel)", "attribute": "bottom", "constant": 16 }
    ],
    "leading": 20,
    "trailing": -20
  }
}
```

### Above Keyboard

```json
{
  "layout": {
    "constraints": [
      { "type": "bottom", "target": "keyboard", "constant": -16 }
    ],
    "leading": 20,
    "trailing": -20,
    "height": 50
  }
}
```

The component stays 16pt above the keyboard. When keyboard is hidden, it uses the view's bottom safe area.
In a native sheet `safeArea` already ends at the keyboard while it is up; see
[With a field in the sheet](navigation.md#with-a-field-in-the-sheet).
This is UIKit's keyboard layout guide (`view.keyboardLayoutGuide.topAnchor`): a field's `inputAccessory` counts as
keyboard, and the component moves with the keyboard on its own duration and curve, and with the finger when a scroll
view dismisses the keyboard interactively. A layout the keyboard lifted comes down with it when the keyboard closes
(a `dismissKeyboard` before a popup): it slides, it does not jump to its rest at the first frame (web renderer since 0.7.27).

### Align with Sibling

```json
{
  "layout": {
    "constraints": [
      { "type": "leading", "target": "sibling(avatar)", "attribute": "trailing", "constant": 12 },
      { "type": "centerY", "target": "sibling(avatar)" }
    ]
  }
}
```

### Priority-Bearing Gap (Flexible Spacer)

A spacer view with a hard floor and a low-priority preferred height. AL holds the preferred value when there's slack and shrinks toward the floor under overflow.

```json
{
  "id": "spacerA",
  "type": "view",
  "content": {
    "properties": {},
    "layout": {
      "constraints": [
        { "type": "height", "constant": 16, "op": ">=" },
        { "type": "height", "constant": 50, "priority": "defaultLow" }
      ]
    }
  }
}
```

Lock multiple spacers to the same value with sibling-dimension equality so they grow and shrink in lockstep:

```json
{
  "id": "spacerB",
  "type": "view",
  "content": {
    "properties": {},
    "layout": {
      "constraints": [
        { "type": "height", "constant": 16, "op": ">=" },
        { "type": "height", "constant": 50, "priority": "defaultLow" },
        { "type": "height", "target": "sibling(spacerA)", "attribute": "height" }
      ]
    }
  }
}
```

### Match Sibling Height

Use to make two side-by-side views (e.g. cards in a row) visually equal regardless of which one's content is taller. The taller view drives its own height through its content chain; the shorter sibling matches via the equality and absorbs the surplus internally (e.g. via a flexible spacer at the bottom of its content stack).

```json
{
  "layout": {
    "constraints": [
      { "type": "height", "target": "sibling(safeCard)", "attribute": "height" }
    ]
  }
}
```

---

## Constraints in UIStackView Arranged Subviews

When a view is an arranged subview of a `stackView`, the stack manages its position automatically. Sizing along the cross axis follows the stack's `alignment`; sizing along the main axis follows its `distribution`. The layout fields that take effect on the child are:

- Top-level `width` / `height` shorthand.
- `constraints[]` entries with `type: width` or `type: height` — both self-dimension clamps (omit `target`) and sibling-dimension equality (`target: "sibling(<id>)"`, `attribute: "width|height"`).

A length along the stack's axis relative to the stack's own length (`height`
with `target: "superview"` in a vertical stack, `width` in a horizontal one) is
circular: the stack is as long as its children. Every engine gives it a priority
just under `defaultHigh` (749) when it is `required`, so it holds whenever it
can and yields to the arrangement and to the children's content sizes when it
can't. For a minimum height write `{ "type": "height", "constant": 36, "op": ">=" }`
(no target). Relations across axes (a height from the stack's width) stay as
written.

> Since 0.7.12. Up to 0.7.11 iOS kept it required, Auto Layout broke one of the
> stack's own constraints, and the stack's content could draw over the view
> above it; Android squeezed the next child to zero height.

This is what enables priority-bearing flexible spacers and lockstep-equal sibling sizes inside a stack:

```json
{
  "id": "rootStack",
  "type": "stackView",
  "content": {
    "properties": { "axis": "vertical", "alignment": "fill", "spacing": 0 },
    "children": [
      { "id": "header", "type": "view", "content": { "properties": {} } },
      {
        "id": "spacer",
        "type": "view",
        "content": {
          "properties": {},
          "layout": {
            "constraints": [
              { "type": "height", "constant": 16, "op": ">=" },
              { "type": "height", "constant": 50, "priority": "defaultLow" }
            ]
          }
        }
      },
      { "id": "footer", "type": "view", "content": { "properties": {} } }
    ]
  }
}
```

---

## Safe Area

Control how components interact with safe areas (notch, home indicator).

### Respect Safe Area (Default)

```json
{
  "layout": {
    "top": 0,
    "leading": 0,
    "trailing": 0,
    "ignoresSafeArea": false
  }
}
```

### Extend Under Safe Area

```json
{
  "layout": {
    "top": 0,
    "leading": 0,
    "trailing": 0,
    "ignoresSafeArea": true
  }
}
```

### Constrain to Safe Area Edge

Use `"target": "safeArea"` with `attribute` to anchor a component edge to the safe area boundary:

```json
{
  "layout": {
    "constraints": [
      { "type": "top",    "target": "superview" },
      { "type": "leading","target": "superview" },
      { "type": "trailing","target": "superview" },
      { "type": "bottom", "target": "safeArea", "attribute": "top" }
    ]
  }
}
```

This pins the bottom of the component to the **top** of the safe area — useful for a topbar that extends behind the status bar. Similarly, `"type": "top", "attribute": "bottom"` anchors to the bottom of the safe area for a bottom bar.

#### Pin to the top / bottom safe area

`safeArea` resolves to the **superview's** safe area layout guide. Anchor a
component just inside the safe area like this:

```json
{
  "layout": {
    "constraints": [
      { "type": "top",      "target": "safeArea" },
      { "type": "leading",  "target": "superview", "constant": 25 },
      { "type": "trailing", "target": "superview", "constant": -25 }
    ]
  }
}
```

```json
{
  "layout": {
    "constraints": [
      { "type": "bottom",   "target": "safeArea", "constant": -10 },
      { "type": "leading",  "target": "superview", "constant": 25 },
      { "type": "trailing", "target": "superview", "constant": -25 }
    ]
  }
}
```

The first pins the component's top to the top of the safe area; the second
keeps the component 10pt above the bottom safe area (home indicator).

#### Safe area of an adjacent component

`"target": "safeArea(id)"` resolves to the safe area layout guide of the
sibling component with that ID, mirroring `someView.safeAreaLayoutGuide` in
Swift Auto Layout. Use it to align a component against another view's safe
area rather than the superview's:

```json
{
  "layout": {
    "constraints": [
      { "type": "top",      "target": "safeArea(headerCard)", "attribute": "bottom", "constant": 12 },
      { "type": "leading",  "target": "safeArea(headerCard)", "attribute": "leading" },
      { "type": "trailing", "target": "safeArea(headerCard)", "attribute": "trailing" }
    ]
  }
}
```

The ID inside the parentheses is case-sensitive and resolved the same way as a
plain `sibling` target. Whitespace around it is ignored.

### Additional Safe Area Insets (Screen Level)

Declare `additionalSafeAreaInsets` on the screen's `content` to push scroll content away from overlaid bars. The engine applies these as `UIViewController.additionalSafeAreaInsets`, which automatically adjusts scroll views and safe-area-aware layouts.

```json
{
  "type": "screen",
  "content": {
    "additionalSafeAreaInsets": { "top": 60, "bottom": 60 },
    "children": [ ]
  }
}
```

Each edge is optional. The values are in points and correspond to the height of the bar that overlays that edge.

For buttons pinned to the bottom of a screen, prefer [`bottomBar`](navigation.md#bottom-bar): the engine measures the bar, sets the bottom inset and draws the platform's scroll-edge treatment.

**Full topbar + bottom bar pattern:**

```json
{
  "type": "screen",
  "content": {
    "additionalSafeAreaInsets": { "top": 60, "bottom": 60 },
    "children": [
      {
        "id": "list",
        "type": "collection",
        "content": {
          "layout": {
            "constraints": [
              { "type": "top",      "target": "superview" },
              { "type": "leading",  "target": "superview" },
              { "type": "trailing", "target": "superview" },
              { "type": "bottom",   "target": "superview" }
            ]
          }
        }
      },
      {
        "id": "topbar",
        "type": "view",
        "content": {
          "layout": {
            "constraints": [
              { "type": "top",      "target": "superview" },
              { "type": "leading",  "target": "superview" },
              { "type": "trailing", "target": "superview" },
              { "type": "bottom",   "target": "safeArea", "attribute": "top" }
            ]
          },
          "children": [
            {
              "id": "topbar-content",
              "type": "view",
              "content": {
                "layout": {
                  "height": 60,
                  "constraints": [
                    { "type": "leading",  "target": "superview" },
                    { "type": "trailing", "target": "superview" },
                    { "type": "bottom",   "target": "superview" }
                  ]
                }
              }
            }
          ]
        }
      },
      {
        "id": "bottombar",
        "type": "view",
        "content": {
          "layout": {
            "constraints": [
              { "type": "top",      "target": "safeArea", "attribute": "bottom" },
              { "type": "leading",  "target": "superview" },
              { "type": "trailing", "target": "superview" },
              { "type": "bottom",   "target": "superview" }
            ]
          },
          "children": [
            {
              "id": "bottombar-content",
              "type": "view",
              "content": {
                "layout": {
                  "height": 60,
                  "constraints": [
                    { "type": "top",      "target": "superview" },
                    { "type": "leading",  "target": "superview" },
                    { "type": "trailing", "target": "superview" }
                  ]
                }
              }
            }
          ]
        }
      }
    ]
  }
}
```

**Key points:**
- `topbar` spans from screen top → safe area top (covers status bar). Its `topbar-content` (height = inset value) is pinned to its bottom — the visible bar area.
- `bottombar` spans from safe area bottom → screen bottom (covers home indicator). Its `bottombar-content` (height = inset value) is pinned to its top.
- `additionalSafeAreaInsets` values must match the `height` of the respective content views.

---

## Common Layout Patterns

### Fill Parent

```json
{
  "layout": {
    "leading": 0,
    "trailing": 0,
    "top": 0,
    "bottom": 0
  }
}
```

### Card with Margins

```json
{
  "layout": {
    "leading": 16,
    "trailing": -16,
    "top": 16
  }
}
```

### Fixed-Size Button Centered

```json
{
  "layout": {
    "constraints": [
      { "type": "centerX", "target": "superview" }
    ],
    "bottom": -40,
    "width": 200,
    "height": 50
  }
}
```

### Form Field Stack

```json
{
  "children": [
    {
      "type": "textField",
      "id": "emailField",
      "content": {
        "layout": {
          "leading": 20,
          "trailing": -20,
          "top": 100,
          "height": 50
        }
      }
    },
    {
      "type": "textField",
      "id": "passwordField",
      "content": {
        "layout": {
          "constraints": [
            { "type": "top", "target": "sibling(emailField)", "attribute": "bottom", "constant": 16 }
          ],
          "leading": 20,
          "trailing": -20,
          "height": 50
        }
      }
    },
    {
      "type": "button",
      "content": {
        "layout": {
          "constraints": [
            { "type": "top", "target": "sibling(passwordField)", "attribute": "bottom", "constant": 24 }
          ],
          "leading": 20,
          "trailing": -20,
          "height": 50
        }
      }
    }
  ]
}
```

### Keyboard-Aware Submit Button

```json
{
  "type": "button",
  "content": {
    "properties": { "text": "Submit" },
    "layout": {
      "constraints": [
        { "type": "bottom", "target": "keyboard", "constant": -20 }
      ],
      "leading": 20,
      "trailing": -20,
      "height": 50
    }
  }
}
```

---

## Layout Debugging Tips

1. **Missing size**: If a component doesn't appear, ensure it has either explicit width/height or constraints that define size

2. **Conflicting constraints**: Don't set both `leading`/`trailing` and `width` unless centering

3. **Safe area issues**: Use `ignoresSafeArea: true` for full-bleed backgrounds

4. **Keyboard layout**: The `keyboard` target automatically handles keyboard show/hide animations

5. **Pinning a generic container's size**: Hugging and compression-resistance priorities only act on views that have an intrinsic content size — labels, images, icons, buttons, stacks with intrinsic-sized children. To control the size of a generic container (`view`, `scrollView`, `collection`), use a self-dimension constraint or sibling-dimension equality.

6. **Priority cascade under pressure**: AL breaks the lowest-priority constraint first. A common multi-level layout uses *outer* spacers at `= preferred @ defaultLow` (250), *inner* group spacers at a custom priority around 500, and content (labels, icons) keeping default CR (750). The thing you want to yield first should carry the lowest priority on its preferred-size constraint, with a `>= floor @ required` to set its minimum.
