# StackView

Linear layout container backed by `UIStackView` (a wrapping stack is a flow container; see [Wrapping](#wrapping)). Arranges children along a single axis without requiring position constraints on each child.

> **Layout constraint:** Position along the main axis and cross-axis alignment are managed by the stack itself — children should not declare position. The only layout fields that take effect on a direct child of a `stackView` are:
>
> - Top-level `width` / `height` shorthand.
> - `constraints[]` entries with `type: width` or `type: height` — including self-dimension clamps (omit `target`) and sibling-dimension equality (`target: "<sibling-id>"`, `attribute: "width|height"`). These enable priority-bearing flexible spacers and lockstep-equal sibling sizes inside a stack — see [Layout · Constraints in UIStackView Arranged Subviews](../layout.md#constraints-in-uistackview-arranged-subviews).

A direct child may carry `defer` to be built after its screen is shown, with a placeholder in its slot until then. See [Deferred sections](../components.md#deferred-sections).

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.axis` | string | `"vertical"` | Stack direction: `"vertical"` or `"horizontal"` |
| `properties.spacing` | number | `0` | Points of space between arranged subviews |
| `properties.alignment` | string | `"fill"` | Cross-axis alignment (see below) |
| `properties.distribution` | string | `"fill"` | How children fill the stack axis (see below). Ignored when `wrap` is on |
| `properties.wrap` | boolean | `false` | Horizontal stacks only: children keep their own width and break onto a new line when the next one does not fit. See [Wrapping](#wrapping) |
| `properties.lineSpacing` | number | `spacing` | With `wrap`: points between lines |
| `properties.lineAlignment` | string | `"leading"` | With `wrap`: where each line sits along the axis: `"leading"`, `"center"` or `"trailing"` |
| `properties.backgroundColor` | string | transparent | Hex color behind all children, e.g. `"#1C1C1E"` |
| `properties.cornerRadius` | number | none | Corner radius in points; clips children to rounded bounds |
| `children` | Component[] | | Arranged subviews |
| `style` | ViewStyle | | Container styling (material, alpha, etc.) |
| `style.layoutMargins` | object | all `0` | Padding inside the stack: `top`, `leading`, `bottom`, `trailing` in points. See [Layout margins](#layout-margins) |
| `layout` | Layout | | Position and size of the stack itself |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility) |

## Layout margins

`style.layoutMargins` insets the arranged subviews from the stack's edges (UIKit
`directionalLayoutMargins` with `isLayoutMarginsRelativeArrangement`):

```json
{
  "type": "stackView",
  "content": {
    "properties": { "axis": "vertical", "spacing": 8 },
    "style": { "layoutMargins": { "top": 12, "leading": 16, "bottom": 12, "trailing": 16 } },
    "layout": { "constraints": [
      { "type": "leading", "target": "superview" },
      { "type": "trailing", "target": "superview" }
    ] },
    "children": []
  }
}
```

- Each key is optional and defaults to `0`. `leading` and `trailing` follow the layout
  direction (left and right in left-to-right languages).
- Children are laid out inside the margins: alignment, distribution and `spacing` apply to
  the inset area. A stack that sizes to its content grows by the margins.
- The background (`properties.backgroundColor`, `style.material`) and `cornerRadius` still
  cover the whole stack frame, margins included.
- Hidden children take no space and add no spacing, as without margins. A stack whose
  children are all hidden is as large as its margins.
- An engine older than this property ignores it: the children touch the stack's edges.

## Wrapping

> Since 0.7.25 on iOS and Android. Engines up to 0.7.24 ignore `wrap`,
> `lineSpacing` and `lineAlignment`: the stack stays one horizontal row and
> squeezes its children into it.

`properties.wrap: true` on a horizontal stack lays the children out left to right
(in the layout direction) and starts a new line when the next child does not fit,
like words in a paragraph. Use it for option chips (sizes, colours, tags) whose set
is fixed in the screen JSON. For chips built from data, use a
[`flow` collection](../collections.md#flow).

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.wrap` | boolean | `false` | Turn wrapping on (horizontal stacks; a vertical stack ignores it) |
| `properties.spacing` | number | `0` | Points between items on the same line |
| `properties.lineSpacing` | number | `spacing` | Points between lines |
| `properties.alignment` | string | `"fill"` | Where items sit across the axis inside a line: `"top"`, `"center"`, `"bottom"` or `"fill"` (stretched to the line's tallest item) |
| `properties.lineAlignment` | string | `"leading"` | Where each line sits along the axis: `"leading"`, `"center"` or `"trailing"` |

Rules:

- **Width.** Each child is as wide as its content (it hugs, as a label or a view
  with a label pinned inside does), or as its own `width` / width constraint when it
  has one. A child wider than the stack is capped at the stack's width (inside
  `style.layoutMargins`); a label in it then wraps or truncates by its
  `numberOfLines`.
- **Lines.** Items are placed in order. An item that does not fit after the last
  one on the line starts the next line; an item never splits. `spacing` is the gap
  between neighbours on a line, `lineSpacing` the gap between lines. A line is as
  tall as its tallest item.
- **Height.** The stack hugs its lines: its height is the sum of the line heights,
  the `lineSpacing` between them and the vertical layout margins. Give it no height
  of its own. It grows and shrinks when an item's text or visibility changes and
  when its width changes (rotation, a wider window).
- **Width of the stack.** It takes its width from its layout, like any view: pinned
  `leading` + `trailing`, a `width`, or a vertical stack parent. Without one it is
  as wide as its items on one line, never wider than its container.
- **Hidden children** take no space and add no spacing.
- **`distribution`** does not apply: items keep their own width, and spare room on
  a line goes where `lineAlignment` puts it.
- **Right-to-left.** Items flow from the leading edge in the layout direction:
  right to left in right-to-left languages, where `"leading"` lines hug the right
  edge.
- Children follow the stack child rules above: no positions; `width` / `height`
  and width / height constraints apply.

### Example — size chips

```json
{
  "type": "stackView",
  "id": "sizeChips",
  "content": {
    "properties": {
      "axis": "horizontal",
      "wrap": true,
      "spacing": 8,
      "lineSpacing": 8,
      "alignment": "center",
      "lineAlignment": "leading"
    },
    "layout": {
      "constraints": [
        { "type": "leading", "target": "superview", "constant": 16 },
        { "type": "trailing", "target": "superview", "constant": -16 },
        { "type": "top", "target": "superview", "constant": 16 }
      ]
    },
    "children": [
      { "type": "view", "templateId": "SizeChip", "variables": { "title": "XS" } },
      { "type": "view", "templateId": "SizeChip", "variables": { "title": "S" } },
      { "type": "view", "templateId": "SizeChip", "variables": { "title": "M" } },
      { "type": "view", "templateId": "SizeChip", "variables": { "title": "One size" } },
      { "type": "view", "templateId": "SizeChip", "variables": { "title": "EU 38" } }
    ]
  }
}
```

`SizeChip` is a `view` with a corner radius whose label is pinned 14 pt from its
leading and trailing edges and 8 pt from its top and bottom, `numberOfLines: 1`:
the chip hugs its title. On a 343 pt wide stack the chips fill the first line and
the rest wrap under it, 8 pt apart both ways.

## Alignment Values

| Value | Description |
|-------|-------------|
| `fill` | Stretch children to fill the cross axis (default) |
| `center` | Center children on the cross axis |
| `top` | Align to top (horizontal stack) |
| `bottom` | Align to bottom (horizontal stack) |
| `leading` | Align to leading edge (vertical stack) |
| `trailing` | Align to trailing edge (vertical stack) |

## Distribution Values

| Value | Description |
|-------|-------------|
| `fill` | First child fills extra space (default) |
| `fillEqually` | All children get equal size |
| `fillProportionally` | Children fill proportionally to intrinsic size |
| `equalSpacing` | Equal spacing between children |
| `equalCentering` | Equal center-to-center distance |

## Example — Vertical Stack

```json
{
  "type": "stackView",
  "content": {
    "properties": {
      "axis": "vertical",
      "spacing": 12
    },
    "layout": {
      "width": 280,
      "constraints": [
        { "type": "centerX", "target": "superview" },
        { "type": "centerY", "target": "superview" }
      ]
    },
    "children": [
      {
        "id": "row1",
        "type": "label",
        "content": { "properties": { "text": "First Item" } }
      },
      {
        "id": "row2",
        "type": "label",
        "content": { "properties": { "text": "Second Item" } }
      }
    ]
  }
}
```

## Example — Horizontal Stack

```json
{
  "type": "stackView",
  "content": {
    "properties": {
      "axis": "horizontal",
      "spacing": 16,
      "alignment": "center",
      "distribution": "equalSpacing"
    },
    "layout": {
      "width": 300,
      "height": 60,
      "constraints": [
        { "type": "centerX", "target": "superview" },
        { "type": "centerY", "target": "superview" }
      ]
    },
    "children": [
      {
        "id": "icon",
        "type": "icon",
        "content": {
          "properties": { "type": "symbol", "name": "star.fill" },
          "layout": { "width": 24, "height": 24 }
        }
      },
      {
        "id": "label",
        "type": "label",
        "content": { "properties": { "text": "Horizontal Stack" } }
      }
    ]
  }
}
```
