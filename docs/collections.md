# Collections

Collections render dynamic lists, grids, and carousels from data.

> For layout choice, inset values, header patterns, and common mistakes, see [collections-best-practices.md](collections-best-practices.md).

## Basic Structure

```json
{
  "type": "collection",
  "content": {
    "properties": {
      "data": "{{items}}"
    },
    "layout": {
      "type": "vertical",
      "itemSpacing": 8
    },
    "template": { }
  }
}
```

The collection layout (the object with `type`) goes in `properties.layout` or, as
above, in `content.layout`. In `content.layout` it is told apart from a position by
its `type`, and the collection then has no constraints of its own: it fills its
parent. When `properties.layout` is present, `content.layout` positions the
collection as on any component. Both engines read both places (the web renderer
since 0.7.27; it drew a vertical list with self-sizing rows before).

---

## Data Sources

| Property | Type | Description |
|----------|------|-------------|
| `data` | expression | Dynamic data from a variable (e.g., `"{{users}}"`) |
| `sectionDefinitions` | array | Multiple independent data sources, one per section |

These two are **mutually exclusive**. Precedence: `sectionDefinitions` > `data`.

Use `data` when the array comes from a variable (use a variable with `initialValue` for static data). Use `sectionDefinitions` when each section has a completely independent data source (see [Multiple Independent Sections](#multiple-independent-sections)).

For grouping a **single** data source into sections, use `groupBy` instead (see [Sections](#sections)).

### Dynamic Data

```json
{
  "properties": {
    "data": "{{users}}"
  }
}
```

---

## Layout Types

### Vertical List

Standard scrolling list.

```json
{
  "layout": {
    "type": "vertical",
    "itemSpacing": 12,
    "separatorStyle": "inset"
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | string | | `"vertical"` |
| `itemSpacing` | number | `0` | Space between items |
| `separatorStyle` | string | `"none"` | `"none"`, `"full"`, `"inset"` |
| `estimatedItemHeight` | number | | Hint for self-sizing items; improves layout performance |
| `itemHeight` | number / `"fill"` | | Fixed item height (items self-size without it). `"fill"`: each item is as tall as the collection's frame minus vertical insets (a full-screen feed) |
| `pagingStyle` | string | `"continuous"` | `"continuous"` (free scroll) or `"paging"` (page by item height plus `itemSpacing`; by the frame for self-sizing items) |
| `currentPageVariable` | string | | With `pagingStyle: "paging"`: the current page index, two-way, exactly as for [horizontal collections](#horizontal-carousel) |
| `contentInsets` | object | | Padding around content: `top`, `left`, `bottom`, `right`, each a number or an expression (`"{{wide ? 24 : 16}}"`, worked out again when it changes; since 0.7.27 on iOS) |
| `showsScrollIndicator` | boolean | `true` | Show or hide the vertical scroll indicator |

#### The top inset

A vertical list's `contentInsets.top` is scroll room above the first row, not
padding inside the content: on iOS it is the collection view's own
`contentInset.top`, added to the safe area. Left, right and bottom are section
padding (the bottom one also scroll room, below). At rest the list is scrolled
to the top of that room, so the first row starts `top` points below the safe
area.

The [refresh control](#pull-to-refresh) stands directly above the content,
below the top inset: under a floating bar of the same height, the spinner shows
between the bar and the first row, not behind the bar. While it refreshes the
rows move down 60 pt and the spinner (30 pt across on iOS 26) is centred in that
gap. Both renderers do this (0.7.27).

#### The bottom inset

A vertical list's `contentInsets.bottom` lies below its last row **twice**:
once as the section's bottom padding and once as the collection's own scroll
room after it. `"contentInsets": { "bottom": 20 }` leaves 40 pt under the last
row. For a gap of 20 pt, give 10. Both renderers do this.

| Layout | Bottom inset under the last item |
|--------|----------------------------------|
| `vertical` (estimated or numeric `itemHeight`, also with `swipeActions`), `grid`, `flow`, `masonry` | twice: once per non-empty section, plus once at the end |
| `vertical` with `itemHeight: "fill"` or `pagingStyle: "paging"` | once |
| `sectionLayouts` / `defaultSectionLayout` (mixed sections) | the outer `contentInsets.bottom` once at the end; each section's own `contentInsets.bottom` once per section |
| `horizontal` | once, below the items in the collection's frame (it does not scroll vertically) |

With several sections, every non-empty section adds its bottom padding, so
the space between sections is the bottom inset too. A sheet sized to its
content (`detents: ["content"]`) measures the list as drawn, with both.

#### Vertical paging (a full-screen feed)

One item per screen, swipe up for the next:

```json
{
  "type": "collection",
  "id": "feed",
  "content": {
    "properties": {
      "data": "{{posts}}",
      "layout": {
        "type": "vertical",
        "pagingStyle": "paging",
        "itemHeight": "fill",
        "currentPageVariable": "feedPage",
        "showsScrollIndicator": false
      }
    },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

- Items come from `data` (or `sectionDefinitions` / `groupBy`) like any collection;
  templates and item variables are unchanged. Pages run through all items in order.
- A swipe turns one page; a fast flick also turns exactly one page, never several
  (feed behaviour). A slow drag past half a page turns it; less springs back. On the
  web renderer a mouse-wheel notch turns one page, and a trackpad swipe turns at most one.
- A vertical collection with `pagingStyle: "paging"` or `itemHeight: "fill"` adds **no
  automatic safe-area insets**: the page is the collection's own frame. Run the
  collection edge to edge (pin it to `superview`, under translucent bars) and keep text
  and buttons inside the template clear of the bars with `safeArea` anchors.
  With `itemHeight: "fill"` a page's safe area is the part of the screen's that the page
  reaches under at rest: status bar, navigation bar, tab bar, bottom bar, home indicator.
  `{ "type": "bottom", "target": "safeArea", "constant": -20 }` in the template ends 20 pt
  above the tab bar on every phone. It is the same for every page and does not change while
  a page scrolls in or out. (After 0.7.28; Android up to 0.7.28 gives a page no safe area,
  and on iOS up to 0.7.28 the pinned content slides as its page scrolls away.)
- `currentPageVariable` updates when a swipe settles on another page, and writing the
  variable scrolls to that page (animated while on screen).
- Applies to a plain vertical list. With `sectionLayouts`, `defaultSectionLayout`,
  `sectionHeaders` or `swipeActions`, `pagingStyle` is ignored and the list scrolls freely.
- An engine older than this feature ignores `pagingStyle` and `itemHeight` on a vertical
  list: the feed scrolls freely with self-sizing items.

### Horizontal Carousel

Horizontally scrolling list.

```json
{
  "layout": {
    "type": "horizontal",
    "itemSpacing": 16,
    "itemWidth": 280,
    "itemHeight": 200,
    "pagingStyle": "paging"
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | string | | `"horizontal"` |
| `itemSpacing` | number | `0` | Space between items |
| `itemWidth` | number / `"fill"` / `"auto"` | | Fixed item width. `"fill"`: the collection's width minus horizontal insets. `"auto"`: each item is as wide as its content (see [Items sized to content](#items-sized-to-content)) |
| `itemHeight` | number / `"fill"` / `"tallest"` | | Fixed item height. `"fill"`: each item is as tall as the collection's frame minus vertical insets (a full-screen pager). `"tallest"`: the list is as tall as its tallest item (see [Tallest item](#tallest-item)) |
| `itemAlignment` | string | `"top"` | With `itemHeight: "tallest"`: where a shorter item sits: `"top"`, `"center"`, `"bottom"` or `"stretch"` |
| `estimatedItemWidth` | number | | First guess for `itemWidth: "auto"` items before they are measured. Without `itemWidth` it also turns on sizing to content (the form engines before 0.7.9 understand) |
| `rows` | number | `1` | Number of rows in a multi-row horizontal carousel |
| `pagingStyle` | string | `"continuous"` | `"continuous"` (free scroll), `"paging"` (page by item width), `"pagingCentered"` (page with centered item) |
| `currentPageVariable` | string | | Plain variable name for the current page index. Two-way: paging writes it, and a write from elsewhere (another screen, an action) scrolls the collection to that page without animation while it is off screen, animated while visible. Can be an app variable, so a full-screen gallery and the product carousel stay on the same page |
| `estimatedItemHeight` | number | | Hint for self-sizing items |
| `contentInsets` | object | | Padding around content: `top`, `left`, `bottom`, `right` |
| `showsScrollIndicator` | boolean | `false` | Show the horizontal scroll indicator. Off by default for every horizontal collection (carousels, chip rows, tab-like rows) and for horizontal sections in `sectionLayouts` / `defaultSectionLayout`; set `true` to show it. Android draws no scroll indicators ([platforms](platforms.md)) |

> **Legacy**: `snapToItem: true` and `pagingEnabled: true` are accepted but `pagingStyle` is preferred.

#### Items sized to content

> Since 0.7.9 on iOS, Android and the web renderer. Engines up to 0.7.8 do not
> know `"auto"` and fail to lay out the collection (on Android the whole screen).
> For them, leave `itemWidth` out and set `estimatedItemWidth`: iOS and Android
> already size such items to their content; the web renderer does since 0.7.9.

`itemWidth: "auto"` sizes each item to its content, for chip rows, filter pills
and tag strips: a chip hugs its label plus its insets, on one line, and the row
scrolls when the chips are wider than the screen.

- The width comes from the item's constraints, like a self-sizing list row on its
  side: pin the label to the cell's leading and trailing edges with the insets as
  constants. Labels in an auto-width item do not wrap (`numberOfLines` is treated
  as 1 for the width).
- The height is `itemHeight` (or `"fill"`), as for any horizontal collection (100 without it).
- `itemSpacing`, `contentInsets`, `pagingStyle: "continuous"` and
  `currentPageVariable` work as usual.
- It works for a collection whose own `layout` is horizontal and, since 0.7.26,
  for horizontal sections in `defaultSectionLayout` and `sectionLayouts`. Up to
  0.7.25 `"auto"` in a section is the default width, 120.

```json
{
  "layout": {
    "type": "horizontal",
    "itemWidth": "auto",
    "itemHeight": 36,
    "itemSpacing": 8,
    "contentInsets": { "left": 16, "right": 16 }
  }
}
```

A chip template for it: a label pinned 14 pt from the cell's leading and
trailing edges and centred vertically; the cell's corner radius 18.

#### Tallest item

> Since 0.7.27 on iOS and the web renderer; Android is planned. Older engines
> do not know `"tallest"` and use the default height (100 for a horizontal
> collection, 160 for a horizontal section).

`itemHeight: "tallest"` makes a horizontal list as tall as its tallest item, for
rails of cards whose titles wrap to different numbers of lines. Each item keeps
its own height; `itemAlignment` places the shorter ones.

- All loaded items are measured at the item width, not only the visible ones, so
  the list does not change height while it scrolls. It grows when a new page
  brings a taller item, and never shrinks.
- `itemAlignment`: `"top"` (default), `"center"`, `"bottom"`, or `"stretch"`: every
  item takes the list's height (an item with a fixed height keeps it).
- Works for a collection whose own `layout` is horizontal (the collection is as
  tall as the item plus the top and bottom `contentInsets` when its own layout
  leaves the height open) and for horizontal sections in `sectionLayouts` and
  `defaultSectionLayout`.
- A template with a fixed height in its own `layout` wins over `"tallest"`.

<!-- @dsl-type: Component -->
```json
{
  "type": "collection",
  "id": "taskRail",
  "content": {
    "properties": {
      "data": "{{tasks}}",
      "layout": { "type": "horizontal", "itemWidth": 160, "itemHeight": "tallest", "itemAlignment": "top", "itemSpacing": 12, "contentInsets": { "left": 16, "right": 16 } }
    },
    "layout": { "top": 0, "leading": 0, "trailing": 0 },
    "template": {
      "type": "label",
      "content": { "properties": { "text": "{{item.title}}", "numberOfLines": 0 } }
    }
  }
}
```

### Grid

```json
{
  "layout": {
    "type": "grid",
    "columns": 3,
    "itemSpacing": 8,
    "lineSpacing": 8,
    "aspectRatio": 1.0
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | string | | `"grid"` |
| `columns` | number | | Number of columns |
| `itemSpacing` | number | `0` | Horizontal space between items |
| `lineSpacing` | number | `0` | Vertical space between rows |
| `aspectRatio` | number | | Item aspect ratio (width ÷ height) |
| `itemHeight` | number | | Fixed item height (alternative to `aspectRatio`) |
| `estimatedItemHeight` | number | | Hint for self-sizing items |
| `contentInsets` | object | | Padding around content: `top`, `left`, `bottom`, `right` |
| `showsScrollIndicator` | boolean | `true` | Show or hide the scroll indicator |

#### Self-sizing grid rows

Without `itemHeight` or `aspectRatio`, grid items size to their content (`estimatedItemHeight` is the first guess). Each row is as tall as its tallest item, and every item in the row stretches to that height, so neighbours line up. To keep a footer (a button, a price) on the bottom edge, pin it to the bottom and give the content above it a `>=` gap:

<!-- @dsl-skip: constraint fragment -->
```json
{ "type": "top", "target": "sibling(cardInfo)", "attribute": "bottom", "constant": 14, "op": ">=" }
```

An item's natural height is the smallest one its constraints allow: a `>=` gap is measured at its minimum, never stretched to `estimatedItemHeight` or to a height the item had before. There is no fixed card height to keep in sync with the content.

Renderers lay out items near the viewport first and the rest as they come into view, as `UICollectionView` does with estimated sizes.

Scrolling a self-sizing grid tracks the finger 1:1:

- A row's height is final on its first layout: its other items are measured right then, not in a later pass.
- An item's natural height is remembered by item identity (template and item data, at the column width), not by position, so a reused cell or a row scrolled back into view takes the height measured the first time. Rows above the viewport never change height while the user scrolls back up, so the offset never shifts under the finger and nothing jumps after deceleration.
- Only an item whose content changed is measured again, and only its row relays out. Scrolling over measured items, and the overscroll past either end, relay out nothing.
- A cell shown for another item (native cell reuse) is measured with that item's values: bound text, `isHidden`, dimensions and the template's computed variables all follow the new item before the cell is measured or drawn.

| Platform | Row height |
|----------|------------|
| iOS | Horizontal group with `.estimated` item and group heights; each cell is measured from a compressed height (`UIView.layoutFittingCompressedSize`) and reports its row's tallest natural height (the group alone leaves shorter items short) |
| Android | Row measured at the tallest item, then every item measured again at that height |
| Web | Same as Android |

### Flow

> Since 0.7.25 on iOS and Android. Engines up to 0.7.24 do not know `"flow"`:
> they drop the value with a `value.ignored` warning and lay the collection out
> as a vertical list, one item per line.

Items as wide as their content, placed left to right (in the layout direction)
and wrapped onto the next line when the next item does not fit. For option chips
built from data: sizes, colours, tags, filters. The collection does not scroll
sideways.

```json
{
  "layout": {
    "type": "flow",
    "itemSpacing": 8,
    "lineSpacing": 8,
    "lineAlignment": "leading",
    "contentInsets": { "left": 16, "right": 16 }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | string | | `"flow"` |
| `itemSpacing` | number | `0` | Space between items on the same line |
| `lineSpacing` | number | `itemSpacing` | Space between lines |
| `lineAlignment` | string | `"leading"` | Where each line sits across the collection: `"leading"`, `"center"` or `"trailing"` |
| `itemHeight` | number | | Fixed item height (items self-size their height without it) |
| `estimatedItemWidth` | number | | First guess for an item's width before it is measured |
| `estimatedItemHeight` | number | | First guess for an item's height before it is measured |
| `contentInsets` | object | | Padding around each section's items: `top`, `left`, `bottom`, `right` |
| `showsScrollIndicator` | boolean | `true` | Show or hide the vertical scroll indicator |

- **Item width** comes from the item's constraints, as for
  [items sized to content](#items-sized-to-content): pin the label to the cell's
  leading and trailing edges with the insets as constants. An item wider than
  the line (the collection's width minus `left` and `right` insets) is capped
  at the line's width; a label in it then wraps or truncates by its
  `numberOfLines`.
- **Item height** is `itemHeight`, or the item's own height from its
  constraints. A line is as tall as its tallest item; items sit at the top of
  their line. Give chips one height (the same template, or `itemHeight`) for even
  lines.
- **Lines.** Items are placed in data order; one that does not fit after the last
  item on the line starts the next line. `lineAlignment` puts the spare room of
  each line after (`"leading"`), on both sides of (`"center"`) or before
  (`"trailing"`) its items.
- **Sections** (`groupBy`, `sectionDefinitions`) each start on a new line, below
  their header; `contentInsets` apply to every section.
- **Height.** Inside a vertical `scrollView` without a height of its own, or with
  `scrollEnabled: false`, the collection is as tall as its lines and the views
  around it move when the items change (see [Sizing to Content](#sizing-to-content)).
  With a height of its own it scrolls vertically inside it.
- **Right-to-left.** Lines start at the leading edge in the layout direction:
  the right edge in right-to-left languages. `left` / `right` insets are the
  leading / trailing insets, as for the other layouts.
- Selection, item taps, `isHidden` and reuse work as in the other layouts. The
  flow applies to the collection's own `layout`; `sectionLayouts` and
  `defaultSectionLayout` do not take `"flow"`.

A chip template for it: a `view` with corner radius 18 and `height` 36, a label
pinned 14 pt from its leading and trailing edges, centred vertically,
`numberOfLines: 1`.

<!-- @dsl-type: Component -->
```json
{
  "type": "collection",
  "id": "sizeOptions",
  "content": {
    "properties": { "data": "{{sizes}}" },
    "layout": { "type": "flow", "itemSpacing": 8, "lineSpacing": 8, "estimatedItemWidth": 56, "itemHeight": 36 },
    "template": {
      "type": "view",
      "content": {
        "style": { "material": [{ "fill": { "solid": "#F2F2F7" } }, { "corner": { "radius": 18 } }] },
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{item.title}}", "numberOfLines": 1 },
              "layout": { "constraints": [
                { "type": "leading", "target": "superview", "constant": 14 },
                { "type": "trailing", "target": "superview", "constant": -14 },
                { "type": "centerY", "target": "superview" }
              ] }
            }
          }
        ]
      }
    }
  }
}
```

### Masonry

> Since 0.7.27 on iOS and the web renderer; Android is planned. Older engines
> do not know `"masonry"` and lay the collection out as a vertical list.

Columns of items at their own heights, for boards of cards or photos of
different shapes. Each item, in data order, goes to the column that is
shortest so far (the left one on a tie) and keeps its natural height at the
column width.

<!-- @dsl-type: Component -->
```json
{
  "type": "collection",
  "id": "board",
  "content": {
    "properties": {
      "data": "{{notes}}",
      "layout": { "type": "masonry", "columns": "{{screen.width > 600 ? 3 : 2}}", "itemSpacing": 10, "lineSpacing": 10, "contentInsets": { "left": 16, "right": 16 } }
    },
    "layout": { "top": 0, "leading": 0, "trailing": 0, "bottom": 0 },
    "template": {
      "type": "label",
      "content": { "properties": { "text": "{{item.text}}", "numberOfLines": 0 } }
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `type` | string | | `"masonry"` |
| `columns` | number / expression | `2` | Number of columns |
| `itemSpacing` | number | `0` | Space between columns |
| `lineSpacing` | number | `0` | Space between the items of a column |
| `balance` | string | `"height"` | What "shortest" counts: `"height"` (item heights and the gaps between them) or `"items"` (item heights only; with it, items can land in other columns than with `"height"`) |
| `singleItem` | string | `"column"` | A section with one item: `"column"` (one column wide) or `"fill"` (as wide as the list) |
| `estimatedItemHeight` | number | `100` | Height of an item not measured yet |
| `contentInsets` | object | | Padding around content: `top`, `left`, `bottom`, `right` |

- The column width is the line (the width inside the left and right insets)
  minus the spacing, split evenly and rounded down to the device pixel.
- Natural heights are measured as for [self-sizing grid rows](#self-sizing-grid-rows)
  and remembered by item identity. Items load near the viewport first.
- An appended page never moves items that are already placed: placement only
  depends on the items before.
- Section headers, pagination, pull to refresh, animated changes, `scrollToItem`
  and `defer` work as for the grid. `masonry` also works in `sectionLayouts` and
  `defaultSectionLayout`.

---

## Sizing to Content

A vertical, grid or flow collection that does **not scroll itself** is as tall as its
content. Its items self-size from their constraints (no `itemHeight` needed), and
the collection's height is the sum of its rows, spacing, section headers and
footers, and vertical `contentInsets`. This is how a short list or grid sits inside
a scrolling page with other content above and below it.

A collection does not scroll itself when either holds:

- `layout.scrollEnabled` is `false`, or
- it is inside a vertical [`scrollView`](components/scroll-view.md) (directly or
  through stacks and views) and has no height of its own (no `layout.height`, no
  `top` + `bottom` pair, no height constraint). The outer scroll view scrolls
  instead.

<!-- @dsl-type: Component -->
```json
{
  "type": "scrollView",
  "content": {
    "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 },
    "children": [
      {
        "type": "stackView",
        "content": {
          "properties": { "axis": "vertical", "spacing": 24 },
          "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 },
          "children": [
            { "type": "label", "content": { "properties": { "text": "Recently viewed" } } },
            {
              "type": "collection",
              "content": {
                "properties": { "data": "{{recentlyViewed}}" },
                "layout": { "type": "grid", "columns": 2, "itemSpacing": 12, "lineSpacing": 12, "scrollEnabled": false },
                "template": {
                  "type": "label",
                  "content": {
                    "properties": { "text": "{{item.title}}", "numberOfLines": 0 },
                    "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 }
                  }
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

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `layout.scrollEnabled` | boolean | `true` | `false`: the collection never scrolls and sizes its height to its content |

Rules:

- The height follows the data: adding, removing or resizing items changes the
  collection's height, and the views around it move.
- Every item is laid out (no lazy loading by viewport), so keep these collections
  short: tens of items, not hundreds. A long list should be the scrolling container
  itself.
- An explicit height (`layout.height` or `top` + `bottom`) wins: the collection keeps
  that height, and scrolls inside it unless `scrollEnabled` is `false`.
- `itemHeight`, `aspectRatio` and self-sizing items all work; `estimatedItemHeight`
  is only a first guess.
- Horizontal collections keep scrolling sideways and are sized by `itemHeight` or
  their layout as before.

---

## Mixed Layouts

Use `defaultSectionLayout` or `sectionLayouts` inside `properties` to give each section its own layout (orthogonal scrolling). This enables, for example, a vertical list where each section scrolls horizontally.

`defaultSectionLayout` sets the fallback layout applied to all sections. `sectionLayouts` overrides per section, keyed by the `groupBy` value or `SectionDefinition.key`.

```json
{
  "properties": {
    "data": "{{feed}}",
    "groupBy": "item.category",
    "defaultSectionLayout": {
      "type": "horizontal",
      "itemWidth": 160,
      "itemHeight": 200,
      "itemSpacing": 12,
      "contentInsets": { "left": 16, "right": 16 }
    },
    "sectionLayouts": {
      "featured": {
        "type": "horizontal",
        "itemWidth": 320,
        "itemHeight": 240,
        "pagingStyle": "paging"
      }
    }
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `defaultSectionLayout` | Layout | Fallback layout applied to all sections (overridden per-section by `sectionLayouts`) |
| `sectionLayouts` | object | Per-section layout overrides keyed by `groupBy` value or `SectionDefinition.key` |

### Section Backgrounds

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> draw the items without the card.

A section layout with `background` draws one card behind all items of the
section, as in a grouped settings list. The card scrolls with the items and
grows and shrinks with them. The section header stays above the card.

```json
{
  "properties": {
    "data": "{{events}}",
    "groupBy": "item.month",
    "defaultSectionLayout": {
      "type": "vertical",
      "contentInsets": { "left": 36, "right": 36, "top": 16, "bottom": 16 },
      "background": {
        "style": {
          "material": [
            { "fill": { "solid": "#F2F2F7" } },
            { "corner": { "radius": 20, "curve": "continuous" } }
          ]
        },
        "padding": { "top": 16, "left": 16, "bottom": 16, "right": 16 }
      }
    }
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `background.style` | ViewStyle | Look of the card: `material` and `alpha`, as on a `view` |
| `background.padding` | EdgeInsets | How far the card reaches beyond the items on each side. Leave room for it in the section's `contentInsets` |

A section with no items draws no card.

---

## Style

The `style` key controls the visual appearance of the collection container.

```json
{
  "style": {
    "backgroundColor": "#F2F2F7",
    "separatorColor": "#E5E5EA",
    "separatorInset": 16
  }
}
```

| Property | Type | Description |
|----------|------|-------------|
| `material` | array | Material/fill layers (same format as view `material`) |
| `alpha` | number | Opacity of the collection view |
| `backgroundColor` | string | Hex background color |
| `separatorColor` | string | Hex color for separators (used with `separatorStyle`) |
| `separatorInset` | number | Leading inset for `"inset"` separators |

---

## Templates

### Single Template

All items use the same inline template:

```json
{
  "template": {
    "type": "view",
    "content": {
      "style": {
        "material": [
          { "fill": { "solid": "#FFFFFF" } },
          { "corner": { "radius": 8 } }
        ]
      },
      "layout": { "height": 60 },
      "children": [
        {
          "type": "label",
          "content": {
            "properties": { "text": "{{item.name}}" },
            "layout": { "leading": 16, "centerY": 0 }
          }
        }
      ]
    }
  }
}
```

### Template Reference

Reference an app-level template by name via `properties.templateName`:

```json
{
  "properties": {
    "templateName": "UserCard"
  }
}
```

### Heterogeneous Templates

Use `templateKey` and `templates` to render different templates per item type. `templateKey` is an item property path; `templates` maps each value to an inline component or a named template string.

```json
{
  "properties": {
    "templateKey": "item.type"
  },
  "templates": {
    "post": {
      "type": "view",
      "content": { }
    },
    "ad": "AdBanner",
    "product": "ProductTile"
  }
}
```

> **Boolean keys**: When `templateKey` points to a boolean property, the value is coerced to the string `"true"` or `"false"`. Use those as your template keys:
> ```json
> { "templateKey": "item.isFeatured", "templates": { "true": { ... }, "false": { ... } } }
> ```

---

## Item Variables

Inside templates, these variables are automatically available:

| Variable | Description |
|----------|-------------|
| `{{item}}` | Current item data |
| `{{item.$index}}` | 0-based index of the item |
| `{{item.property}}` | Any property on the item |
| `{{$parent}}` | Parent scope (screen-level variables) |
| `{{$parent.$parent}}` | Grandparent scope |

### Accessing Screen Variables

```json
"text": "{{$parent.currency}}{{item.price}}"
"hidden": "{{!$parent.showPrices}}"
```

---

## Sections

Group items by a property and render section headers.

```json
{
  "properties": {
    "groupBy": "item.category",
    "stickyHeaders": true
  },
  "defaultSectionHeader": {
    "type": "label",
    "content": {
      "properties": { "text": "{{section.key}}" },
      "style": {
        "text": { "fontSize": 14, "fontWeight": "semibold", "color": "#666666" }
      },
      "layout": { "leading": 16, "height": 32 }
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `groupBy` | string | | Item property path to group by (e.g., `"item.category"`) |
| `stickyHeaders` | boolean | `false` | Pin section headers while scrolling |

**Header templates** (defined at the `content` level, not inside `properties`):

| Key | Description |
|-----|-------------|
| `defaultSectionHeader` | Single template applied as the default header for **all** sections |
| `sectionHeaders` | Map of templates keyed by section key — overrides `defaultSectionHeader` for specific sections |

If both are defined, `sectionHeaders[key]` takes precedence over `defaultSectionHeader` for any section whose key has a match.

Headers work with `groupBy` and with `sectionDefinitions`, in `vertical` and `grid` layouts:
each header spans the section's width (inside the left/right `contentInsets`) above its
items, and a grid starts a new row for each section. A sectioned product grid needs no
scroll view, stack or non-scrolling grids around it. Top-level `horizontal` collections do
not draw section headers.

### Section Variables

Inside `defaultSectionHeader` (or `sectionHeaders`) templates:

| Variable | Description |
|----------|-------------|
| `{{section.key}}` | The grouping value for this section |
| `{{section.items}}` | Items in this section |
| `{{section.$index}}` | 0-based section index |

---

## Multiple Independent Sections

Use `sectionDefinitions` when each section has its own completely independent data source (e.g., a profile header, a settings list, and a support list all from different variables).

**When to use `sectionDefinitions` vs `groupBy`:**
- `sectionDefinitions` — each section binds to a **different variable** (independent data sources)
- `groupBy` — all items come from a **single variable**, dynamically split into sections by a property value

```json
{
  "properties": {
    "sectionDefinitions": [
      { "key": "header",   "data": "{{profileData}}",   "templateName": "profileHeader" },
      { "key": "settings", "data": "{{settingsItems}}", "templateName": "settingsRow" },
      { "key": "support",  "data": "{{supportItems}}",  "templateName": "settingsRow" }
    ]
  }
}
```

Each entry in `sectionDefinitions`:

| Property | Type | Description |
|----------|------|-------------|
| `key` | string | Unique section key (used to match `sectionLayouts` and `sectionHeaders`). Since 0.7.26 it may be an expression, such as `"items-{{tab}}"` |
| `data` | expression | Variable expression for this section's data. The section rebuilds when any variable the expression reads changes, e.g. both `allProducts` and `wishlist` in `{{filter(allProducts, wishlist.includes(item.handle))}}`, and items leave the list when the array shrinks |
| `templateName` | string | Name of the registered template to use for items in this section |
| `templateKey` | string | Item property path for heterogeneous templates within this section |
| `groupBy` | string | Since 0.7.26. Splits this definition into one section for each value, e.g. `"item.month"`. See below |
| `accepts` | [boolean](variables.md#boolean-coercion)/expression | Since 0.7.27. Whether this section takes an item dragged from another section (`item` in scope); see [Across sections](#across-sections) |

### Groups inside a Definition

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> keep the definition as one section.

A definition with `groupBy` becomes several sections, one for each value, in
the order in which the values first appear. Use it for a list with fixed parts
above grouped rows:

```json
{
  "properties": {
    "sectionDefinitions": [
      { "key": "summary", "data": "{{[totals]}}", "templateName": "summaryRow" },
      { "key": "months", "data": "{{events}}", "templateName": "eventRow", "groupBy": "item.month" }
    ]
  }
}
```

- In a header, `section.key` is the group's value.
- `sectionHeaders` and `sectionLayouts` are looked up by the group's value first,
  then by the definition's `key`. Then the default header or layout applies. So
  `"sectionLayouts": { "months": … }` sets the layout of every month.

### Empty Sections

A section with no items and no header takes no space: its `contentInsets` do not
count either.

---

## Animated Changes

> Since 0.7.26 on iOS and the web renderer. Android: planned. Older engines show the new
> state without animation.

With `changes`, a change of the data animates: each item keeps its cell, so rows enter,
leave and move to their new place.

```json
{ "properties": { "data": "{{tasks}}", "changes": { "itemId": "id" } } }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `itemId` | string | `"id"` | Item key that identifies an item. Items without it are identified by their position |
| `position` | expression | | A number: where the shown content sits among its siblings, usually the index of the selected tab |
| `duration` | number | `0.3` | Seconds |
| `curve` | string | `"easeInOut"` | `linear`, `easeIn`, `easeOut` or `easeInOut` |
| `cubicBezier` | array | | Four control points instead of `curve`, as in [animations.md](animations.md#anatomy) |
| `spring` | object | | `{ "damping" }`: a spring over `duration` instead of a curve, as in [animations.md](animations.md#anatomy) |
| `animation` | object | | An animation descriptor, inline or `{ "id" }` from the [registry](animations.md#reusable-registry); used when none of `duration`, `curve`, `cubicBezier` and `spring` is given here |

Rows entering, leaving and moving, a section sliding and the content brought back to a new
end all run on one curve: the system's ease in and out by default, or the one given.

```json
{ "properties": { "data": "{{tasks}}", "changes": { "itemId": "id", "duration": 0.35, "curve": "easeOut" } } }
```

> The curve: since 0.7.27 on the web renderer; iOS planned (`UIView.animate` with the curve
> or spring around the batch update). Older engines use ease in and out.

A list with tabs in its scrolling content gives the tab's section a key that depends on the
tab. Selecting another tab then replaces that section, and the sections around it stay.
With `position`, the old section leaves and the new one enters sideways: from the trailing
edge when `position` grew, from the leading edge when it became smaller. Only a section
replaced by one with another key slides; rows that change inside a section with the same key
enter and leave in place.

```json
{
  "properties": {
    "changes": { "itemId": "id", "position": "{{tab == 'open' ? 0 : 1}}" },
    "sectionDefinitions": [
      { "key": "tabs", "data": "{{tabs}}", "templateName": "tab" },
      { "key": "tasks-{{tab}}", "data": "{{tab == 'open' ? open.data : done.data}}", "templateName": "task" }
    ],
    "sectionLayouts": {
      "tabs": { "type": "horizontal", "itemHeight": 35 },
      "tasks-open": { "type": "vertical" },
      "tasks-done": { "type": "vertical" }
    }
  }
}
```

The first items appear without animation, as does every change when the user has asked the
system for less motion, and a change that puts the kept sections in another order.

A change that leaves the list scrolled past its new end (rows removed at the end) brings the
content back to the end within the same animation, with the rows, not at once (web since 0.7.27,
as UICollectionView's batch updates).

---

## Empty / Loading / Error States

Provide component trees to display when the collection is empty, loading, or in an error state.
The state view replaces the list and is laid out in the collection's frame.

`emptyState` shows when `data` is an empty array. `loadingState` and `errorState` need to
know how the call went, so they show for a collection of a
[query](operations.md#queries-in-collections).

```json
{
  "emptyState": {
    "type": "view",
    "content": {
      "children": [
        {
          "type": "icon",
          "content": {
            "properties": { "type": "symbol", "name": "tray" },
            "style": { "tintColor": "#999999" }
          }
        },
        {
          "type": "label",
          "content": {
            "properties": { "text": "No items yet" }
          }
        }
      ]
    }
  },
  "loadingState": {
    "type": "view",
    "content": {
      "children": [
        {
          "type": "label",
          "content": { "properties": { "text": "Loading..." } }
        }
      ]
    }
  },
  "errorState": {
    "type": "view",
    "content": {
      "children": [
        {
          "type": "label",
          "content": { "properties": { "text": "Failed to load" } }
        },
        {
          "type": "button",
          "content": {
            "properties": { "text": "Retry" },
            "actions": {
              "tap": { "type": "executeFunction", "function": "retry" }
            }
          }
        }
      ]
    }
  }
}
```

---

## Selection

Enable item selection with single or multiple modes. The selected value (or array of values) is written back to a variable via `binding`.

### Single Selection

```json
{
  "properties": {
    "selection": {
      "mode": "single",
      "binding": "{{selectedId}}"
    }
  }
}
```

### Multiple Selection

```json
{
  "properties": {
    "selection": {
      "mode": "multiple",
      "binding": "{{selectedIds}}"
    }
  },
  "actions": {
    "onSelectionChange": {
      "type": "executeFunction",
      "function": "handleSelectionChange"
    }
  }
}
```

| Mode | Description |
|------|-------------|
| `none` | No selection (default) |
| `single` | One item selected at a time |
| `multiple` | Toggle items in/out of a set |

---

## Scroll Behavior

### Inverted

Flip the scroll direction so the latest content appears at the bottom. Useful for chat-style lists.

```json
{
  "properties": {
    "inverted": true
  }
}
```

### Scroll Offset Output

Write the current scroll offset to a variable. The value updates as the user scrolls.

```json
{
  "properties": {
    "scrollOffsetVariable": "scrollY"
  }
}
```

The value written is the vertical (or horizontal) content offset in points, adjusted for content insets: 0 at rest, also under a status bar or navigation bar. (iOS up to 0.7.26 read minus the top safe area at rest.)
It is written on every frame the content moves: under a finger, gliding after it, and while the
list scrolls by itself (a `currentPageVariable` written elsewhere, `scrollTo`, `scrollToItem`), so
looks computed from it (a wheel's rows dimmed by their distance from the middle) follow the motion.

### Touches and the keyboard

> Since 0.7.27 on iOS and the web renderer. Android: planned. Older engines keep the defaults.

```json
{
  "type": "collection",
  "id": "results",
  "content": {
    "properties": { "data": "{{results}}", "keyboardDismissMode": "onDrag", "touchDelay": false },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `keyboardDismissMode` | string | `"none"` | As on a [scroll view](components/scroll-view.md#keyboarddismissmode-values): `"onDrag"` closes the keyboard when a drag begins, `"interactive"` lets the drag pull it down |
| `touchDelay` | boolean | `true` | `false`: a touch reaches the items at once (a button highlights without the short wait a scrolling list keeps to tell a tap from a drag), and a drag that starts on a button still scrolls |

- iOS: `UIScrollView.keyboardDismissMode`; `touchDelay: false` turns off
  `delaysContentTouches` and lets the list cancel a control's touch when a drag begins.
  The scroll views of horizontal sections take the same delay.
- Web renderer: presses show at once already, so `touchDelay` changes nothing there;
  `interactive` closes the keyboard when a vertical drag moves down.

### Stretchy top

> Since 0.7.27 on the web renderer. iOS and Android: planned. Older engines ignore it (the list rubber-bands as before).

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{posts}}", "stretchesTopChild": true },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stretchesTopChild` | boolean | `false` | Vertical lists only (not `inverted`). Pull-down at the top grows the first item or header by the pull; its top stays where it rests (below the list's top inset), only its background scales |

It works as on a scroll view ([Stretchy top](components/scroll-view.md#stretchy-top)), with the topmost cell in place of the
scroll view's first child: the first section header (`defaultSectionHeader`, `sectionHeaders`) when there is one, else
the first item, such as a cover section first in `sectionDefinitions`. Inside that cell the engine
finds the hero the same way (descending through containers pinned to the top), its background scales by `(h + d) / h`
about its bottom centre and its other children keep their anchors. The items below move down with the pull. A pull to
refresh still works; the spinner shows over the stretched hero.

### Scroll to an Item

> Since 0.7.27 on iOS and the web renderer. Android: planned. Older engines ignore it and
> leave the list where it is.

`scrollToItem` keeps an item in view: a rail of tabs scrolls its selected pill to the
middle, a list opens on the row it was given.

```json
{
  "type": "collection",
  "id": "dayRail",
  "content": {
    "properties": {
      "data": "{{days}}",
      "layout": { "type": "horizontal", "itemWidth": "auto", "itemHeight": 36, "itemSpacing": 8, "contentInsets": { "left": 16, "right": 16 } },
      "scrollToItem": { "id": "{{selectedDay}}", "position": "center", "animated": true }
    },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `id` | expression | | The item to show. Compared, as text, with each item's identity: the value at `changes.itemId`, else at `id` |
| `section` | string / expression | | Instead of `id`: a section's key (as in `sectionDefinitions`, or a `groupBy` group). The section's header, or its first item when it has none, is placed. A list opens at a section this way |
| `position` | string | `"center"` | Where the item rests: `"center"`, `"start"`, `"end"`, or `"visible"` (the least scroll that shows it whole; none when it already shows) |
| `animated` | boolean | `true` | Animate changes of `id`. The first placement is never animated |
| `offset` | number / expression | `0` | Points added to the resting place that `position` gives, before it is held within the list's range. Positive scrolls further: `"position": "start", "offset": "{{screen.safeArea.top}}"` moves the item up under the status bar by its height. With `"visible"` it counts only when the list moves. Since 0.7.27 |
| `clamp` | boolean | `true` | `false`: the resting place is not held within the list's range, so the first and last items can be centred or put at the start, past the content's end, as `setContentOffset` allows. The list stays there until it is dragged (it then bounces back) or its content size changes. No effect on a horizontal list other than a full-width pager (`pagingStyle: "paging"` without `itemWidth`): iOS keeps that list within its range. Since 0.7.27 |

- The list scrolls along its own axis: a horizontal collection sideways, a vertical one up and
  down. The content insets count as part of the content, so `"start"` puts the item at the
  inset.
- It applies when the list first lays out, without animation (the screen opens with the item
  in place), and again whenever `id` gives another value. Data that arrives later places it
  the first time it holds the item.
- The offset is clamped to the content: the first and last items cannot be centred and rest
  at the ends instead. With `"clamp": false` they can:

```json
{
  "type": "collection",
  "id": "thread",
  "content": {
    "properties": {
      "data": "{{messages}}",
      "scrollToItem": { "id": "{{lastMessage}}", "position": "start", "clamp": false }
    },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```
- A finger on the list wins: while the user drags or the list still glides from a drag, a
  change of `id` does not move it.
- An `id` that is empty or matches no item does nothing. Two items with the same identity:
  the first one counts. With both `section` and `id`, `section` counts.
A list that opens at the section of today:

```json
{
  "type": "collection",
  "id": "agenda",
  "content": {
    "properties": {
      "data": "{{events}}",
      "groupBy": "{{item.day}}",
      "scrollToItem": { "section": "{{today}}", "position": "start" }
    },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

A list that opens on a post, moved up by the status bar's height:

```json
{
  "type": "collection",
  "id": "feed",
  "content": {
    "properties": {
      "data": "{{posts}}",
      "scrollToItem": { "id": "{{openPost}}", "position": "start", "offset": "{{screen.safeArea.top}}" }
    },
    "template": { "type": "view", "content": { "children": [] } }
  }
}
```

- Not with `currentPageVariable` on the same collection: the page variable decides the
  offset there.

---

## Actions

> Each trigger below also accepts an `analytics` binding alongside `actions:` for tracking — see [`analytics.md`](analytics.md) (Collection `onItemTap` example).

### Item Tap

```json
{
  "actions": {
    "onItemTap": {
      "type": "navigation",
      "nextScreen": "details",
      "params": { "itemId": "{{item.id}}" }
    }
  }
}
```

### Pull to Refresh

A list of a [query](operations.md#queries-in-collections) reloads it and needs no action.

```json
{
  "properties": {
    "pullToRefresh": true
  },
  "actions": {
    "onRefresh": { "type": "executeFunction", "function": "refresh" }
  }
}
```

### Pagination

Load more when the user scrolls near the end. A list of a
[query](operations.md#queries-in-collections) loads its next page; `onLoadMore` runs as
well, or alone for a list of `data`.

```json
{
  "properties": {
    "pagination": {
      "screens": 1
    }
  },
  "actions": {
    "onLoadMore": { "type": "executeFunction", "function": "loadMore" }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `screens` | number | | How near the end loading starts, in heights of the collection: `1` is one screen before the end. Since 0.7.26 |
| `threshold` | number | `5` | The older measure, used without `screens`: items from the end, counted as 44 pt each |
| `enabled` | boolean | `true` | `false` turns loading more off. Up to 0.7.25 the iOS engine loaded more only with an explicit `true` |

---

## Reorder

`reorder` lets the user drag items into a new order (since 0.7.27): a long press on an item lifts it, or a press on its
`handle` lifts it at once (only the handle with `longPress: false`). The lifted item grows to 1.03 times its size with
a shadow (none with `lift: false`) and follows the finger, the others make room (0.25 s), the list scrolls when the
finger nears its edge, and a light haptic marks the pick-up and each new place. It works in vertical and horizontal lists, grids and masonry, inside one section.

An app draws its own lifted look with the item template's `triggers.lift` and `triggers.drop` ([states.md](states.md#trigger-types),
since 0.7.27; web, iOS planned): the template's root enters the `lift` state as the item is picked up and the `drop`
state (else its default) as it is let go. With `lift: false`, a lifted state that shows a white card behind the row
(a child laid a few points outside it) gives the look of a table row raised onto a card, the content at its own size:

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{
  "type": "view",
  "id": "row",
  "content": {
    "defaultStateName": "rest",
    "triggers": { "lift": "lifted", "drop": "rest" },
    "states": {
      "lifted": { "childStates": { "liftCard": "on" } },
      "rest": { "childStates": { "liftCard": "off" } }
    },
    "children": [
      {
        "type": "view",
        "id": "liftCard",
        "content": {
          "defaultStateName": "off",
          "states": { "on": { "style": { "alpha": 1 } }, "off": { "style": { "alpha": 0 } } },
          "style": { "material": [{ "type": "fill", "content": { "solid": "#FFFFFF" } }, { "type": "corner", "content": { "radius": 14 } }] },
          "layout": { "constraints": [
            { "type": "leading", "target": "superview", "constant": -12 },
            { "type": "trailing", "target": "superview", "constant": 12 },
            { "type": "top", "target": "superview", "constant": -4 },
            { "type": "bottom", "target": "superview", "constant": 4 }
          ] }
        }
      }
    ]
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `reorder.enabled` | [boolean](variables.md#boolean-coercion)/expression | `true` | Whether items can be dragged now, e.g. `"{{editing}}"` |
| `reorder.handle` | string | | The id of a component in the item template that starts a drag at once (a grip). A long press anywhere on the item works with or without it |
| `reorder.longPress` | boolean | `true` | `false`: only the `handle` starts a drag; a press elsewhere on the item is an ordinary press (its pressed look, its `tap`), as a list whose rows move only by their grip (since 0.7.27). Ignored without a `handle` |
| `reorder.lift` | boolean | `true` | `false`: the dragged item follows the finger at its own size with no shadow, as a UICollectionView interactive movement driven by the app's own gesture draws it (since 0.7.27) |
| `reorder.onReorder` | action or [action] | | Runs when an item is dropped at a new place |
| `reorder.acrossSections` | boolean | `false` | Items move between sections too (since 0.7.27); see [Across sections](#across-sections) |
| `reorder.accepts` | [boolean](variables.md#boolean-coercion)/expression | | Whether a section takes the dragged `item`, for every section; a section definition's own `accepts` comes first |

In scope of `onReorder`:

| Name | Value |
|------|-------|
| `reorder.items` | The items in their new order |
| `reorder.from` | The item's old index (from 0) |
| `reorder.to` | Its new index |
| `reorder.id` | The item's `id` (or the key `changes.itemId` names) |
| `reorder.item` | The dragged item (since 0.7.27) |
| `reorder.fromSection` | The key of the section it came from (since 0.7.27) |
| `reorder.toSection` | The key of the section it was dropped in (since 0.7.27) |
| `reorder.fromItems` | The items left in the section it came from (since 0.7.27; the same as `reorder.items` within one section) |

`from` and `to` count within their sections, and `items` is the section it was dropped in.

When `data` reads one variable (`"{{tasks}}"`), that variable is written in the new order the moment the item is
dropped; `onReorder` only saves it (a request, a persisted variable). With any other `data` (a computed list), the
list shows the new order until its data changes, and `onReorder` decides what happens to `reorder.items`.

```json
{
  "type": "collection",
  "id": "taskList",
  "content": {
    "properties": {
      "data": "{{tasks}}",
      "layout": { "type": "vertical", "itemHeight": 52 },
      "reorder": {
        "enabled": "{{editing}}",
        "handle": "taskGrip",
        "onReorder": [
          { "type": "updateVariable", "variableName": "orderChanged", "value": true }
        ]
      }
    },
    "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 },
    "template": {
      "type": "view",
      "id": "taskRow",
      "content": {
        "children": [
          { "type": "label", "id": "taskName", "content": { "properties": { "text": "{{item.title}}" },
            "layout": { "leading": 16, "trailing": -56, "centerY": 0 } } },
          { "type": "icon", "id": "taskGrip", "content": { "properties": { "type": "symbol", "name": "line.3.horizontal" },
            "layout": { "width": 24, "height": 24, "trailing": -16, "centerY": 0 } } }
        ]
      }
    }
  }
}
```

A collection with several sections (`sectionDefinitions`, `groupBy`) reorders only with `acrossSections`; one
with sections side by side in rows does not reorder. The web renderer has no haptics.

### Across sections

With `reorder.acrossSections: true` an item can be dropped in another section (a board of columns as a list, tasks
moved from "To do" to "Done"). A section refuses the item with `accepts`, an expression over the dragged `item`
(and `section`: `key`, `$index`, `items`): on a section definition, or `reorder.accepts` for all sections. A refused
section does not open a place for the item, and a drop there puts it back.

- A section definition whose `data` reads one variable (`"{{todo}}"`) has that variable written the moment the item
  is dropped, both the one it left and the one it joined. `onReorder` only saves them.
- With `groupBy` (one variable, split by a property) the list shows the new place until its data changes;
  `onReorder` sets the property that puts the item in its new group (`reorder.toSection` is the group's value).
- An empty section has no place to drop on; give it a placeholder item or a header.

```json
"properties": {
  "sectionDefinitions": [
    { "key": "todo", "data": "{{todo}}", "templateName": "task" },
    { "key": "done", "data": "{{done}}", "templateName": "task", "accepts": "{{item.locked != true}}" }
  ],
  "reorder": {
    "acrossSections": true,
    "onReorder": [
      { "type": "runOperation", "operation": "moveTask",
        "params": { "id": "{{reorder.id}}", "list": "{{reorder.toSection}}", "position": "{{reorder.to}}" } }
    ]
  }
}
```

Engines up to 0.7.26 do not reorder a collection with several sections.

## The keyboard

A vertical collection that scrolls itself keeps the focused field above the keyboard, as a scroll view
does ([scroll-view.md, "The keyboard"](components/scroll-view.md#the-keyboard)): a field in a cell or a
section header comes into view with the gap to the next field, and the covered part is added to the
bottom inset while the field has the focus. The collection's own `contentInsets` are padding around the
content, not covered: the field may stand in front of them, right above the keyboard. A collection the
app's layout lifts above the keyboard (`system.keyboard.height`) is not covered and is not moved again.
A horizontal collection, or one that sizes to its content inside a scroll view, leaves it to the scroll
view around it. `keyboardScroll` in the collection's `properties` chooses where the field comes to rest,
as on a scroll view ([Where the field comes to rest](components/scroll-view.md#where-the-field-comes-to-rest)).
Since 0.7.27; before, iOS did nothing for collections.

## Nested Collections

A collection inside a collection template. The inner collection's `data` binds to a property on the outer `{{item}}`.

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{sections}}" },
    "layout": { "type": "vertical", "itemSpacing": 24 },
    "template": {
      "type": "view",
      "content": {
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{item.title}}" },
              "style": { "text": { "fontSize": 20, "fontWeight": "bold" } },
              "layout": { "leading": 16, "top": 0 }
            }
          },
          {
            "type": "collection",
            "content": {
              "properties": { "data": "{{item.items}}" },
              "layout": {
                "type": "horizontal",
                "itemSpacing": 12,
                "itemWidth": 150,
                "itemHeight": 200
              },
              "template": {
                "type": "view",
                "content": {
                  "children": [
                    {
                      "type": "image",
                      "content": {
                        "properties": { "url": "{{item.imageUrl}}" },
                        "style": { "contentMode": "scaleAspectFill" },
                        "layout": { "leading": 0, "trailing": 0, "top": 0, "height": 150 }
                      }
                    },
                    {
                      "type": "label",
                      "content": {
                        "properties": { "text": "{{item.name}}" },
                        "layout": { "leading": 8, "trailing": 8, "top": 158 }
                      }
                    }
                  ]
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

An inner collection with no height of its own (no `height`, no `height` constraint) sizes to
its content when its row takes its height from its content: in a vertical, grid, flow or masonry
collection without a fixed `itemHeight` (not a page, not `itemHeight: "fill"`). It lays out all its
items and does not scroll itself; the outer collection scrolls. In such a row, pins to the row's top and
bottom give it no height. This is the rule of a collection in a vertical
[scroll view](components/scroll-view.md#content-size). A horizontal inner collection keeps its
`itemHeight`. `layout.scrollEnabled` set on the inner collection wins. Before 0.7.27 such a collection
had no height and drew nothing (iOS and web); write `"scrollEnabled": false` on it for older engines.

---

## Complete Examples

### Simple List

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{users}}" },
    "layout": {
      "type": "vertical",
      "itemSpacing": 1,
      "separatorStyle": "full"
    },
    "style": {
      "separatorColor": "#E5E5EA"
    },
    "template": {
      "type": "view",
      "content": {
        "style": {
          "material": [{ "fill": { "solid": "#FFFFFF" } }]
        },
        "layout": { "height": 60 },
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{item.name}}" },
              "style": { "text": { "fontSize": 17 } },
              "layout": { "leading": 16, "centerY": 0 }
            }
          },
          {
            "type": "icon",
            "content": {
              "properties": { "type": "symbol", "name": "chevron.right" },
              "style": { "tintColor": "#C7C7CC" },
              "layout": { "trailing": 16, "centerY": 0 }
            }
          }
        ]
      }
    },
    "actions": {
      "onItemTap": {
        "type": "navigation",
        "nextScreen": "userDetail",
        "params": { "userId": "{{item.id}}" }
      }
    }
  }
}
```

### Photo Grid

```json
{
  "type": "collection",
  "content": {
    "properties": { "data": "{{photos}}" },
    "layout": {
      "type": "grid",
      "columns": 3,
      "itemSpacing": 2,
      "lineSpacing": 2,
      "aspectRatio": 1.0
    },
    "template": {
      "type": "image",
      "content": {
        "properties": { "url": "{{item.thumbnailUrl}}" },
        "style": { "contentMode": "scaleAspectFill" }
      }
    },
    "actions": {
      "onItemTap": {
        "type": "navigation",
        "nextScreen": "photoViewer",
        "params": { "photoId": "{{item.id}}" },
        "presentation": "fullScreen"
      }
    }
  }
}
```

### Paged Horizontal Carousel

```json
{
  "type": "collection",
  "content": {
    "properties": {
      "data": "{{slides}}",
      "scrollOffsetVariable": "carouselOffset"
    },
    "layout": {
      "type": "horizontal",
      "itemWidth": 320,
      "itemHeight": 200,
      "itemSpacing": 16,
      "pagingStyle": "pagingCentered",
      "currentPageVariable": "currentSlide",
      "contentInsets": { "left": 24, "right": 24 }
    },
    "template": {
      "type": "view",
      "content": {
        "style": {
          "material": [
            { "fill": { "solid": "#FFFFFF" } },
            { "corner": { "radius": 16 } }
          ]
        },
        "children": [
          {
            "type": "image",
            "content": {
              "properties": { "url": "{{item.imageUrl}}" },
              "style": { "contentMode": "scaleAspectFill" },
              "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 }
            }
          }
        ]
      }
    }
  }
}
```

### Chat List (Inverted)

```json
{
  "type": "collection",
  "content": {
    "properties": {
      "data": "{{messages}}",
      "inverted": true
    },
    "layout": {
      "type": "vertical",
      "itemSpacing": 8,
      "contentInsets": { "top": 16, "bottom": 16, "left": 12, "right": 12 }
    },
    "template": {
      "type": "view",
      "content": {
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{item.text}}" },
              "style": { "text": { "fontSize": 15 } },
              "layout": { "leading": 12, "trailing": 12, "top": 8, "bottom": 8 }
            }
          }
        ]
      }
    }
  }
}
```

### Grouped List with Section Headers

```json
{
  "type": "collection",
  "content": {
    "properties": {
      "data": "{{contacts}}",
      "groupBy": "item.section",
      "stickyHeaders": true
    },
    "layout": {
      "type": "vertical",
      "itemSpacing": 0,
      "separatorStyle": "inset"
    },
    "defaultSectionHeader": {
      "type": "view",
      "content": {
        "style": {
          "backgroundColor": "#F2F2F7"
        },
        "layout": { "height": 28 },
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{section.key}}" },
              "style": { "text": { "fontSize": 13, "fontWeight": "semibold", "color": "#6D6D72" } },
              "layout": { "leading": 16, "centerY": 0 }
            }
          }
        ]
      }
    },
    "template": {
      "type": "view",
      "content": {
        "style": { "material": [{ "fill": { "solid": "#FFFFFF" } }] },
        "layout": { "height": 56 },
        "children": [
          {
            "type": "label",
            "content": {
              "properties": { "text": "{{item.name}}" },
              "layout": { "leading": 16, "centerY": 0 }
            }
          }
        ]
      }
    },
    "actions": {
      "onItemTap": {
        "type": "navigation",
        "nextScreen": "contactDetail",
        "params": { "contactId": "{{item.id}}" }
      }
    }
  }
}
```
