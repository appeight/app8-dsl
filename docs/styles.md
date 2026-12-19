# Styles

Styles define visual appearance for components. They can be inline, referenced via pointers, or inherited from templates.

## Using Styles in Components

Every style property inside a component's `style` block must be a **Style Entity** — an object with `id` and `type` fields. The engine uses these fields to decode the correct style type. Without them, the style silently fails to decode (SCR005 warnings).

### Style Entity Formats

**Inline Style Entity** — full definition in-place:

<!-- @dsl-skip: style entity fragment -->
```json
{
  "id": "headingText",
  "type": "text",
  "content": {
    "fontSize": 24,
    "fontWeight": "bold",
    "alignment": "center"
  }
}
```

**Style Pointer** — reference to a style defined in the app-level `styles` array:

<!-- @dsl-skip: style pointer fragment -->
```json
{
  "id": "headingText"
}
```

The short form (no `"type"`) is preferred for pointers. `"type"` may still be included for clarity and continues to work:

<!-- @dsl-skip: style pointer fragment -->
```json
{
  "id": "headingText",
  "type": "text"
}
```

When `content` is absent, the engine treats the entity as a pointer and resolves it by `id` from the shared styles.
The `id` is a name, not an expression: `{ "id": "{{item.big ? 'h1' : 'body'}}" }` names no style, and the
component keeps its default look (the default font for a label), in a list cell as anywhere else. To switch
between looks, use [states](states.md) with a [dynamic default](states.md#dynamic-default-expression) or [triggers](states.md#triggers), or an expression in a field that takes one
(colours, see [Color Expressions](#color-expressions)). The linter reports an expression id
(`style.expressionId`).

### Short material layers

In a `material` list, a layer may also be written with its type as its only key, without
`id`, `type` or `content`: `{ "fill": { "solid": "#F5F5F5" } }` is the same layer as
`{ "id": "…", "type": "fill", "content": { "solid": "#F5F5F5" } }`. This works for `fill`,
`outline`, `shadow`, `corner` and `visualEffect`, in base styles and states. Engines before
0.7.27 drew nothing for such a layer.

```json
{
  "type": "view",
  "id": "noteCard",
  "content": {
    "style": {
      "material": [
        { "fill": { "solid": "#F5F5F5" } },
        { "corner": { "radius": 12 } },
        { "outline": { "lineWidth": 1, "fill": { "solid": "#D1D1D6" } } }
      ]
    },
    "layout": { "leading": 16, "trailing": -16, "height": 80 }
  }
}
```

### Required Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique identifier for the style |
| `type` | No (pointer) / Yes (inline) | Required when `content` is present (discriminator for decoding). Optional for pointer-only references — the parent key already encodes the expected type. |
| `content` | No | Style data. Omit to create a pointer reference |

### Valid `type` Values

| Type | Content | Description |
|------|---------|-------------|
| `material` | Material layers array | Background, corner, outline, shadow, effects |
| `text` | TextModel | Typography styling |
| `icon` | Icon style | SF Symbol styling |
| `fill` | Fill | Solid or gradient fill |
| `color` | Themed color | Hex color with theme support |
| `gradient` | Gradient | Gradient definition |
| `outline` | Outline | Border/stroke |
| `shadow` | Shadow | Drop shadow |
| `corner` | Corner | Corner radius |
| `visualEffect` | VisualEffect | Blur/glass effects |
| `view` | ViewStyle | General view appearance |
| `image` | ImageStyle | Image rendering options |
| `font` | Font | Font definition |
| `systemButton` | SystemButton | Native `UIButton.Configuration` styling (filled/tinted/bordered/glass, capsule corners, tint, role, SF-Symbol image). Reference it from a button via `style.system`. See [components/button.md](components/button.md#style-systembutton-native). |

### Component Examples

Label with inline text style:

```json
{
  "type": "label",
  "content": {
    "properties": { "text": "Hello" },
    "style": {
      "text": {
        "id": "helloText",
        "type": "text",
        "content": { "fontSize": 24, "alignment": "center" }
      }
    }
  }
}
```

View with inline material style:

```json
{
  "type": "view",
  "content": {
    "style": {
      "material": {
        "id": "cardMaterial",
        "type": "material",
        "content": [
          { "id": "cardFill", "type": "fill", "content": { "solid": "#FFFFFF" } },
          { "id": "cardCorner", "type": "corner", "content": { "radius": 12, "curve": "continuous" } }
        ]
      }
    }
  }
}
```

Icon with inline style:

```json
{
  "type": "icon",
  "content": {
    "properties": { "type": "symbol", "name": "star.fill" },
    "style": {
      "icon": {
        "id": "starIcon",
        "type": "icon",
        "content": { "tint": "#FF9500", "symbolFontSize": 20 }
      }
    }
  }
}
```

### Common Mistakes

**Missing `id` and `type`** — style content without the entity wrapper:

```json
// WRONG — will fail to decode (SCR005)
"style": {
  "text": { "fontSize": 24, "alignment": "center" }
}

// CORRECT — wrapped as a Style Entity
"style": {
  "text": {
    "id": "myText",
    "type": "text",
    "content": { "fontSize": 24, "alignment": "center" }
  }
}
```

**Missing `id`/`type` on material layers** — each layer in a material array is also a Style Entity:

```json
// WRONG — material layers lack entity fields
"material": {
  "id": "card",
  "type": "material",
  "content": [
    { "solid": "#FFFFFF" },
    { "radius": 12 }
  ]
}

// CORRECT — each layer has id and type
"material": {
  "id": "card",
  "type": "material",
  "content": [
    { "id": "cardFill", "type": "fill", "content": { "solid": "#FFFFFF" } },
    { "id": "cardCorner", "type": "corner", "content": { "radius": 12 } }
  ]
}
```

---

## Color

Hex color values with optional theme support.

### Formats

| Format | Example | Description |
|--------|---------|-------------|
| `#RGB` | `#F00` | Short hex (red) |
| `#RRGGBB` | `#FF5500` | Standard hex |
| `#RRGGBBAA` | `#FF550080` | With alpha |
| Themed | `{ "light": "#000", "dark": "#FFF" }` | Light/dark theme |
| Token ref | `{ "light": { "id": "brand" }, "dark": { "id": "brand" } }` | A side taken from a `color` style |

### Examples

```json
"color": "#FF5500"
```

```json
"color": "#FF550080"
```

```json
"color": {
  "light": "#000000",
  "dark": "#FFFFFF"
}
```

### Themed Colors and Color Tokens

- Either side of a themed color may be absent (since 0.7.13; up to 0.7.12 the engines
  needed both). The side that is present serves both appearances:
  `{ "light": "#F5F5F0" }` is `#F5F5F0` in light and in dark. An empty object is
  invalid.
- Each side is a hex or `{ "id": "<style id>" }`, a reference to a shared style of type
  `color` (a color token in `styles.json`). The light side takes the token's light
  side, the dark side its dark side; a one-sided token serves both, as above. A token
  may itself be a plain hex.
- References work wherever a Color is accepted: fill `solid`, gradient stop colors,
  an outline's fill, shadow `color`, text `color`, `tint` / `tintColor` and the rest.
- A reference whose id names no `color` style counts as absent: the other side is
  used. When neither side resolves, the color is clear (fully transparent). Engines
  may log the unresolved id.

<!-- @dsl-type: Fill -->
```json
{
  "solid": { "light": { "id": "surface" }, "dark": { "id": "surface" } }
}
```

with, in `styles.json`:

<!-- @dsl-skip: styles.json fragment -->
```json
[
  { "id": "surface", "type": "color", "content": { "light": "#F5F5F0", "dark": "#1C1C1E" } },
  { "id": "accent", "type": "color", "content": { "light": "#1E6FD9" } }
]
```

### Color Expressions

Every color-valued style field also accepts an expression string that evaluates to a
hex color. This covers text `color`, fill `solid`, gradient stop colors, an outline's
fill, shadow `color`, `tintColor` / `tint`, icon `color` and every other field typed
Color on this page:

```json
"color": "{{isSelected ? '#FFFFFF' : '#0D1311'}}"
```

<!-- @dsl-type: Fill -->
```json
{
  "solid": "{{isSelected ? '#0D1311' : '#F2F2F2'}}"
}
```

- The expression resolves in the scope of the component that uses the style (its
  item, screen and app variables), also when the style comes from a shared style
  entity or a template.
- It re-evaluates when a variable it reads changes, and the new color applies
  without rebuilding the component.
- The result must be a hex string in one of the formats above. `null`, an empty
  string or text that is not a color leaves the field unset (as if it were absent)
  and logs a `style.color.invalid` warning.
- A themed color (`{ "light": …, "dark": … }`) takes hex values or `{ "id" }` token
  references, not expressions; an expression cannot return a themed pair. When both the state and the appearance
  matter, put a themed color in each of two [states](states.md) and pick the state
  with a `defaultStateName` expression.

### Alpha Expressions

`alpha` (every component style) is a number from 0 to 1 or an expression that
evaluates to one, like the color fields above:

```json
"style": { "alpha": "{{length(answer) > 0 ? 1 : 0.35}}" }
```

- It resolves in the scope of the component that uses the style and re-evaluates
  when a variable it reads changes; the view fades to the new value.
- A number in a string (`"0.5"`) is read as the number. A result outside 0…1 is
  clamped; a result that is not a number, and any other value (an object, an
  array), leaves `alpha` unset (1) with a `value.ignored` warning.
- `properties.alpha` (an expression with its own `animation`) stays the way to
  animate opacity with a custom timing. Since 0.7.27 on the web renderer every
  component takes it (a label, an icon, a stack…), see
  [Per-property animations](animations.md#where-it-works-today); iOS and Android
  read it on a `view` only for now, so on other components write `style.alpha`
  when the change need not animate, or set `minEngineVersion` 0.7.27.

> Since 0.7.17 on iOS and Android; the web renderer always resolved it. Older iOS
> engines failed the style on an expression: the component lost its style, and a
> bottom bar's component failed the whole screen, which then never opened. Older
> Android engines drew it opaque. Set `minEngineVersion` 0.7.17 when a bundle relies
> on it.

---

## Fill

Background fill - solid color, gradient or image.

### Solid Fill

<!-- @dsl-skip: fill fragment -->
```json
{
  "solid": "#FF5500"
}
```

### Gradient Fill

<!-- @dsl-skip: gradient fragment -->
```json
{
  "gradient": {
    "start": { "x": 0, "y": 0, "color": "#FF0000" },
    "end": { "x": 1, "y": 1, "color": "#0000FF" },
    "middlePoints": [
      { "position": 0.5, "color": "#00FF00" }
    ]
  }
}
```

### Gradient Properties

| Property | Type | Description |
|----------|------|-------------|
| `start` | Vertex | Start point (x: 0-1, y: 0-1) and color |
| `end` | Vertex | End point and color |
| `middlePoints` | MiddlePoint[] | Optional intermediate colors |

### Image Fill

A picture as a fill layer: a paper texture behind a screen, a photo behind a
section card. It works wherever a material does: on views, in section cards,
in the [app background](navigation.md#app-background) and in bars with a
custom background.

<!-- @dsl-skip: fill fragment -->
```json
{
  "image": { "asset": "paper", "contentMode": "scaleAspectFill" }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `url` | string | | Remote image URL, as an `image` component's `url` |
| `asset` | string | | Local asset name, as an `image` component's `asset` |
| `name` | string | | Asset name or URL for an explicit `type`, as an `image` component's `name` |
| `type` | string | | `remoteAsset` or `localAsset`, inferred when absent ([image source](components/image.md#image-source)) |
| `contentMode` | ContentMode | `scaleAspectFill` | How the picture fills the layer: `scaleAspectFill`, `scaleAspectFit`, `scaleToFill`, `center` and the pinned values `top`, `bottom`, `left`, `right`, `topLeft`, `topRight`, `bottomLeft`, `bottomRight` ([values](#contentmode-values)) |

- The picture is clipped to the layer's shape: the material's `corner` rounds
  it like a solid fill.
- Layers stack as usual: a solid or gradient fill listed after the image tints
  it, one listed before shows through where the picture is transparent or
  does not reach (`scaleAspectFit`).
- While the picture loads, and when it cannot load, the layer draws nothing.
- Sources are plain values, not expressions.
- A fill has one of `solid`, `gradient` and `image`; with several, `solid`
  wins, then `gradient`.
- Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier
  engines draw nothing for the layer.

---

## Material

Composition of visual layers applied in order.

### Structure

A `material` entity's `content` is an array of layers, and **each layer is itself a Style Entity** (`id` + `type` + `content`):

```json
{
  "material": {
    "id": "cardMaterial",
    "type": "material",
    "content": [
      { "id": "cardFill", "type": "fill", "content": { "solid": "#FFFFFF" } },
      { "id": "cardCorner", "type": "corner", "content": { "radius": 12, "curve": "continuous" } },
      { "id": "cardOutline", "type": "outline", "content": { "lineWidth": 1, "fill": { "solid": "#E5E5E5" } } },
      { "id": "cardShadow", "type": "shadow", "content": [{ "color": "#00000020", "radius": 8, "offset": { "y": 4 } }] }
    ]
  }
}
```

The per-style sections below show only the layer `content` shape — wrap each as a Style Entity when used.

Layers are drawn in array order, later ones above earlier ones, whatever their
type: a `fill` listed after a glass `visualEffect` lies over the glass. A
`shadow` is cast behind the shape, so shadows are drawn under every other layer
wherever they are listed. The first `corner` applies to every layer. Children
are drawn above the whole material and are clipped to its corner, as a view whose
layer has a corner radius and `masksToBounds`. `interaction.clipsToBounds: false` on
the view lets them draw past the corner: a child capsule that fills a rounded
parent keeps its own shadow and outside outline (since 0.7.27 on the web renderer;
iOS planned, until then the corner clips the children whatever the flag). (Up to 0.7.26 the web renderer drew effects
above every fill and outline.)

### Layer Types

- `fill` - Background fill: solid, gradient or [image](#image-fill)
- `corner` - Corner radius
- `outline` - Border/stroke
- `shadow` - Drop shadow
- `visualEffect` - Blur effect

---

## Outline

Border/stroke styling.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `lineWidth` | number | | Stroke width in points |
| `position` | Position | `inside` | Stroke position |
| `fill` | Fill | | Stroke color/fill |

### Position Values

| Value | Description |
|-------|-------------|
| `inside` | Stroke inside bounds |
| `outside` | Stroke outside bounds |
| `center` | Stroke centered on bounds |

### Example

<!-- @dsl-skip: outline fragment -->
```json
{
  "outline": {
    "lineWidth": 2,
    "position": "inside",
    "fill": { "solid": "#007AFF" }
  }
}
```

---

## Shadow

Drop shadow as an array of layers.

### Layer Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `color` | Color | | Shadow color |
| `radius` | number | | Blur radius |
| `offset` | Offset | | Shadow offset |
| `opacity` | number | 1.0 | Shadow opacity |
| `isHollow` | boolean | false | Hollow shadow (cutout) |

`shadow` in a material layer is the list itself, as in the examples below. Up to
0.7.25 iOS dropped this form without a message and drew no shadow.

### Offset Structure

```json
{ "x": 0, "y": 4 }
```

### Example

<!-- @dsl-skip: shadow fragment -->
```json
{
  "shadow": [
    {
      "color": "#00000040",
      "radius": 8,
      "offset": { "x": 0, "y": 4 },
      "opacity": 1.0
    }
  ]
}
```

### Multiple Shadows

<!-- @dsl-skip: shadow fragment -->
```json
{
  "shadow": [
    { "color": "#00000010", "radius": 2, "offset": { "y": 1 } },
    { "color": "#00000020", "radius": 8, "offset": { "y": 4 } },
    { "color": "#00000010", "radius": 16, "offset": { "y": 8 } }
  ]
}
```

---

## Corner

Corner radius configuration.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `radius` | number \| string \| object | | Corner radius — see [Radius](#radius) |
| `curve` | Curve | `circular` | Corner curve type |
| `corners` | string[] | all four | Corners to round: `topLeft`, `topRight`, `bottomLeft`, `bottomRight`. The others stay square. The corners are physical: left stays left in right-to-left layouts. Since 0.7.26 |

A material may hold several corner layers, each naming its own `corners` with
its own `radius`: a card with top corners of 30 and bottom corners that follow
the display ([display corners](variables.md#display-corners)). Each corner takes
the radius of the first corner layer that names it (a layer without `corners`
names all four); a corner no layer names stays square. Such a shape is drawn
with circular corners. Since 0.7.27 on the web renderer; iOS and Android are
planned, and until then only the first corner layer counts.

```json
"material": [
  { "corner": { "radius": 30, "corners": ["topLeft", "topRight"] } },
  { "corner": { "radius": 20, "corners": ["bottomLeft", "bottomRight"] } }
]
```

### Radius

`radius` accepts an absolute or a relative value. A relative radius is a
fraction of the view's **smaller** dimension and is re-resolved whenever the
view is resized, so it stays correct when a layout compresses. `"50%"` always
yields a perfect circle/capsule.

| Form | Example | Meaning |
|------|---------|---------|
| Fixed | `16` | Absolute radius in points |
| Percent string | `"50%"` | Fraction of `min(width, height)` |
| Capsule | `"capsule"` | Pill shape — `min(width, height) / 2`, scales with the view |
| Keyed object | `{ "type": "fraction", "value": 0.5 }` | Fraction of `min(width, height)` |
| Keyed object | `{ "type": "fixed", "value": 16 }` | Absolute radius in points |
| Keyed object | `{ "type": "capsule" }` | Pill shape |

`curve` is optional and defaults to `circular`. On an iOS 26 **glass** effect the
corner is applied via the system glass corner configuration (`"capsule"` → a true
glass capsule), so the glass keeps its own contoured edge instead of being
hard-clipped by a layer mask.

### Curve Values

| Value | Description |
|-------|-------------|
| `circular` | Standard circular corners |
| `continuous` | iOS-style smooth corners |

### Example

```json
{
  "corner": {
    "radius": 16,
    "curve": "continuous"
  }
}
```

Circular avatar that stays round at any size:

```json
{
  "corner": {
    "radius": "50%",
    "curve": "circular"
  }
}
```

---

## VisualEffect

Blur and glass effects.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `blur` | BlurStyle | Background blur style |
| `glass` | string | Glass effect: `"normal"` (regular glass) or `"clear"`. `"regular"` is read as `"normal"` since 0.7.27 (iOS drew a plain blur for it before); lint flags it |
| `container` | boolean | iOS 26 glass only. When `true`, the owning view's content renders *inside* the glass (`UIVisualEffectView.contentView`) so it refracts/morphs with the glass, and the glass is made interactive. Default `false` — glass is a background layer with content layered above it. No effect on blur or below iOS 26. |
| `blurRadius` | number | Blur of exactly this radius in points (0 to 30), without a tint, instead of a system style. See [Blur Radius](#blur-radius). Since 0.7.26 |
| `taper` | string | With `blurRadius`: the edge where the blur has gone to nothing: `top`, `bottom`, `leading` or `trailing`. Since 0.7.26 |
| `tint` | Color | With `glass`: a colour laid over the glass. See [Glass tint](#glass-tint). Since 0.7.27 |

### Blur Radius

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> draw no blur.

`blur` styles are the system's materials: they blur strongly and add a tint.
`blurRadius` blurs what is behind the view by a chosen amount and adds nothing
else. Put a `fill` over it for a tint. With `taper`, the blur is full at the
opposite edge and fades out towards the named one, so a bar has no visible
border:

```json
{
  "style": {
    "material": [
      { "visualEffect": { "blurRadius": 6, "taper": "bottom" } },
      {
        "fill": {
          "gradient": {
            "start": { "x": 0.5, "y": 0, "color": "#FFFFFF" },
            "end": { "x": 0.5, "y": 1, "color": "#FFFFFF00" }
          }
        }
      }
    ]
  }
}
```

The radius is the standard deviation of the blur, as in CSS `blur()`. Values
above 30 count as 30. iOS approximates the radius with the system blur, and every
renderer adds the system blur's slight saturation boost, so a strong blur deepens the
colors behind it a little.

### Glass as a content container

By default a glass `visualEffect` is a **background** layer: the view's children
are drawn on top of it. Set `container: true` to host the view's content *inside*
the glass instead — children then refract and morph with the iOS 26 liquid glass,
and the glass becomes touch-interactive. All of the view's children move together
(their mutual constraints are preserved); this is a view-level switch, not per child.

Interactive glass grows while a finger is down on it, from its centre, and springs back when the
finger lifts (`UIGlassEffect.isInteractive` on iOS 26). The growth is uniform and makes the longer
side 16 pt longer on glass up to 44 pt high: a top-bar glass pill of 81 x 44 pt is about 97 x 52
while held, a 48 pt circle 64. Taller glass grows less, after its shorter side: 12 pt at 80 pt high
and 8 pt at 120, in straight lines between (iOS 26.5: a 350 x 80 card is 362 x 82.7 while held, 350
x 120 is 358 x 122.7, 200 x 100 is 210 x 105.3, 232 x 55 is 246.7 x 58.3). Taller glass was not
measured and grows 8 pt. The content inside the glass (the view's children) keeps its size: a pressed pill's words and a
circle's symbol are as large as at rest. A button with the system `glass` or `prominentGlass` style
(UIButton.Configuration.glass()) grows the same way, and there its title and image grow with it
(a 48 pt glass button's chevron of 11.7 x 20 pt is about 15 x 26.7 held). While held the glass also
lights up, dark glass more than light: about 18 colour levels on a dark body (149 -> 167), 13 on a
light pill (222 -> 235), up to white on a near-white one, with a bright rim along its edge, fading
back on the lift (web since 0.7.27).

The press look is the system's, and a view's own pressed state applies on top of it. A view
whose `triggers.touchDown` names a state still grows and lights up while held; the state adds
whatever it changes (an `alpha` of 0.6 on a chevron, a tint). So a `touchDown` state of
interactive glass must not imitate the system press: no `transform` scale to grow the glass,
no brighter material to light it, or the two add up. Use the state only for what the system does not draw. The view's
own `transform` and pressed state still apply. Glass with `container` false or absent
does not react to touches (web since 0.7.27, as iOS 26). A disabled view
(`properties.isEnabled` false, [view.md](components/view.md)) does not grow, as a disabled
glass button. When the finger's touch becomes a drag of what holds the view (a scroll view,
a sheet, a pan), the press ends: the glass springs back while the finger keeps moving, as
UIKit cancels a control's touch when a scroll view or the sheet's pan begins. Any pressed look
(a button's, a `touchDown` state) ends the same way. A pan on the glass view itself or on its
content (inside the glass) does not end its growth: the glass stays grown while that pan runs and
springs back on the lift (iOS 26.5: a 346 x 60 glass bar whose content pans a selection marker is
about 361 x 62 while dragged; web since 0.7.27).

```json
{
  "type": "view",
  "content": {
    "style": { "material": [
      { "id": "g", "type": "visualEffect", "content": { "glass": "normal", "container": true } },
      { "id": "c", "type": "corner", "content": { "radius": "capsule" } }
    ] },
    "children": [ /* rendered inside the glass */ ]
  }
}
```

### Glass that merges

> Since 0.7.27 on iOS 26; the web renderer and iOS before 26 draw each glass
> alone. Android is planned. Earlier engines ignore `glassGroup`.

A view whose `visualEffect` has `glassGroup: true` draws no glass of its own:
the glass of its descendants belongs together. On iOS 26 the system draws it in
one pass, so glass shapes nearer than `spacing` points flow into one shape and
part again as they move apart (`UIGlassContainerEffect`). Use it for a row of
round glass buttons, or a glass bubble that grows out of a button.

```json
{
  "type": "view",
  "content": {
    "style": { "material": [
      { "id": "group", "type": "visualEffect", "content": { "glassGroup": true, "spacing": 12 } }
    ] },
    "children": [
      { "type": "view", "id": "a", "content": {
        "layout": { "leading": 0, "top": 0, "width": 44, "height": 44 },
        "style": { "material": [
          { "id": "g", "type": "visualEffect", "content": { "glass": "normal" } },
          { "id": "c", "type": "corner", "content": { "radius": "capsule" } }
        ] } } },
      { "type": "view", "id": "b", "content": {
        "layout": { "leading": 50, "top": 0, "width": 44, "height": 44 },
        "style": { "material": [
          { "id": "g", "type": "visualEffect", "content": { "glass": "normal" } },
          { "id": "c", "type": "corner", "content": { "radius": "capsule" } }
        ] } } }
    ]
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `glassGroup` | boolean | `false` | The view's descendants' glass is drawn together; the view draws no glass |
| `spacing` | number | `0` | How near, in points, two glass shapes start to merge |

The glass is drawn under the group's content, where each descendant is,
following its moves, fades and animations; the descendants' content stays on
top. Each glass keeps its own [tint](#glass-tint) in the group (engines before
0.7.27 drew grouped glass untinted). Glass with `container: true` is not merged: it hosts its own content. A
group inside a group: the glass belongs to the nearest one.

### Glass tint

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> draw the glass without the tint.

`tint` colours a glass layer, the way the system tints a glass control. Use a
colour with alpha: the glass still shows what is behind it through the tint.

```json
{
  "style": {
    "material": [
      { "id": "g", "type": "visualEffect", "content": { "glass": "clear", "tint": "#1F3A5F59" } },
      { "id": "c", "type": "corner", "content": { "radius": "capsule" } }
    ]
  }
}
```

| Platform | Tint |
|----------|------|
| iOS 26 | `UIGlassEffect.tintColor`: the system blends the colour into the glass, under its rim and highlights |
| iOS 18 to 25 | The glass fallback (a thin blur) with the colour over it |
| Web | The same order: the blurred backdrop, the glass's own wash, the tint, then the rim |

The tint takes the same values as other colours: hex, a themed colour, a colour
style id or a [colour expression](#color-expressions). It works with
`container: true` (the content sits over the tint) and with `glassAppearance`
(a pinned appearance keeps the author's tint). A tint on a `blur` or
`blurRadius` effect is ignored: put a `fill` over the blur instead.

### Glass shadow

Glass casts a wide, soft shadow, `glass: "clear"` as much as `glass: "normal"`:
on iOS 26 the system draws it, and the web renderer draws the same shadow (a
36-point blur, 9 points down, about 7.5% black, measured on a 350 × 64 capsule
over a light grey). It lies under every other layer of the material. A
`shadow` layer of your own is drawn as well, under the glass.

The web renderer since 0.7.27 also draws the glass itself as measured on iOS
26 (a light blur, a 60% white wash, a faint rim), within 2.6% tone of iOS on
that capsule over light and photo-like backdrops. Before, it drew a stronger
blur, a darker shadow and a brighter rim.

Over darker content the rim of light glass is brighter: over a backdrop of
luminance under 0.35 (a mid grey, a dark page) iOS 26.5 moves its outer point
64, 48 and 27% of the way to white in three thirds from the edge, over a
light cream page 53, 38 and 22%. The web renderer follows both since 0.7.27.

### Adaptive glass (`glassAppearance`)

Glass adapts to what is behind it, as iOS 26 Liquid Glass does: over dark
content it is dark glass with light symbols and text, over light content light
glass with dark ones. It follows the content as it scrolls, with a short
cross-fade and enough hysteresis not to flicker while a photo passes under it.
This applies to regular glass (`glass: "normal"`, the tab bar, floating
controls); `glass: "clear"` keeps its dimmed look over any content, as iOS 26
clear glass does. To pin it, set `glassAppearance` on the view's `style`, or on a tab bar
screen's `content.style` for the tab bar (the platform bar and, since 0.7.24, engine-drawn bars with a `glass` or `edgeEffect` background: their glass and default label colours; see [tab bar screen](components/tab-bar-screen.md#glass-appearance)). (`navigationBar.glassAppearance` pins
the bar's glass items on the web; native navigation bars use the system's
adaptive glass.)

| Value | Glass |
|-------|-------|
| `auto` (default) | Follows the content behind it |
| `light` | Always light glass |
| `dark` | Always dark glass |

```json
{ "type": "view", "content": { "style": {
    "glassAppearance": "dark",
    "material": [ { "id": "g", "type": "visualEffect", "content": { "glass": "normal" } } ] } } }
```

| Platform | Adaptive glass |
|----------|----------------|
| iOS 26+ | The system glass (`UIGlassEffect`, the tab bar) adapts on its own; `light` / `dark` set the glass view's interface style |
| iOS 18–25 | A light or dark blur (`systemUltraThinMaterialLight` / `Dark`) chosen from the luminance of what is behind, sampled a few times a second |
| Android | The glass tint (the tonal surface over the blurred backdrop) follows the luminance of its backdrop |
| Web | The luminance behind the glass element (photos and backgrounds under it) picks light or dark glass |

### Blur Styles

| Value | Appearance | Blur radius (pt) |
|-------|------------|------------------|
| `extraLight` | Extra light blur | 20 |
| `light` | Light blur | 30 |
| `dark` | Dark blur | 20 |
| `regular` | Regular blur | 30 |
| `systemUltraThinMaterial` | Ultra thin material | 22.5 |
| `systemThinMaterial` | Thin material | 29.5 |
| `systemMaterial` | Standard material | 29.5 |
| `systemThickMaterial` | Thick material | 45 |
| `systemChromeMaterial` | Chrome material | 22.5 |
| `systemUltraThinMaterialDark` | Dark ultra thin | 22.5 |
| `systemThinMaterialDark` | Dark thin | 29.5 |
| `systemMaterialDark` | Dark standard | 29.5 |
| `systemThickMaterialDark` | Dark thick | 45 |
| `systemChromeMaterialDark` | Dark chrome | 22.5 |

The blur radius is the Gaussian's standard deviation that the platform's style
uses (iOS 26.5: the style's backdrop blur). The `Light` variants blur as their
adaptive styles do. Renderers that draw a style themselves blur by this radius,
so content under a thick material is smeared as much as on iOS.

Only what lies under the effect's own box is blurred, and near its edges the
blur takes in what is inside the box alone, each point weighted as the
Gaussian weights it (iOS normalises its backdrop blur at the box's bounds).
Content beyond the box never shows in it, and content that ends just inside an
edge spreads to that edge instead of being mirrored back: a white card ending
8 pt above the bottom of a 55 pt ultra thin material on a dark page leaves the
material's bottom edge light (iOS 26.5: 241 at the top, 213 at the bottom),
where a mirrored blur draws 201 and a blur that also reads the page under the
box darker still. The web renderer draws it so in Chromium (since 0.7.27);
other browsers keep their mirrored blur.

### Glass Styles

| Value | Description |
|-------|-------------|
| `normal` | Normal glass |
| `clear` | Clear glass |

### Example

```json
{
  "visualEffect": {
    "blur": "systemThinMaterial"
  }
}
```

---

## Text (TextModel)

Typography styling for text content.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `fontFamily` | string | system font | A font of the app by name (see [Fonts](#fonts)). A custom font draws its own weight; `fontWeight` applies to the system font |
| `fontSize` | number | 17 | Font size in points |
| `fontWeight` | FontWeight | `regular` | Font weight |
| `alignment` | Alignment | `natural` | Text alignment |
| `color` | Color | | Text color |
| `lineHeight` | LineHeight | | Line height |
| `letterSpacing` | LetterSpacing \| number | | Letter spacing (kerning, in points) |
| `kerning` | `auto` / `none` | `auto` | The font's pair kerning: `none` switches it off. See [Kerning](#kerning). Since 0.7.27 |
| `numberOfLines` | number | 0 | Max lines (0 = unlimited) |
| `lineBreakMode` | LineBreakMode | `truncateTail` | How text wraps/truncates on overflow |
| `underline` | boolean | false | Draw a single underline under the text, exactly as wide as the text (see [Underline](#underline)) |
| `strikethrough` | boolean | false | Draw a single strikethrough line through the text |
| `adjustsFontSizeToFitWidth` | boolean | false | Shrink font to fit width instead of truncating |
| `minimumScaleFactor` | number | 0.5 | Smallest font scale autoshrink may use (0–1); only used when `adjustsFontSizeToFitWidth` is true |
| `shadow` | Shadow layer | | A shadow that follows the glyphs, with the fields of a [shadow layer](#shadow) (one layer; of a list the first counts). Labels draw it. See [Text shadow](#text-shadow). Since 0.7.27 |

### Text shadow

`shadow` in a text style casts a shadow from the letters themselves (inline symbols
included), not from the label's box, for text over photos:

```json
{
  "type": "label",
  "id": "coverTitle",
  "content": {
    "properties": { "text": "Autumn walks" },
    "style": {
      "text": {
        "fontSize": 34, "fontWeight": "bold", "color": "#FFFFFF",
        "shadow": { "color": "#000000", "radius": 6, "offset": { "y": 2 }, "opacity": 0.45 }
      }
    }
  }
}
```

- The fields are those of a [shadow layer](#shadow): `color` and `radius` are needed,
  `offset` and `opacity` are optional. A list is read too; its first layer counts.
- `radius` blurs as a view's shadow does (iOS `shadowRadius`; the web blurs twice the radius).
- An icon takes the same `shadow` in its properties: it follows the symbol's or the
  image's shape. See [icon.md](components/icon.md).
- Engines before 0.7.27 draw no shadow.

### Fonts

`fontFamily` names a font. A name the platform already has (a system font, or one the host
app ships) is used as is. An app bundle can also carry its own fonts: the bundle's fonts
manifest maps each name to a family, and optionally to a font **file** in the bundle's
assets:

```json
{
  "fonts": {
    "Display": { "family": "Display Serif", "weight": 600, "file": "fonts/DisplaySerif-SemiBold.ttf" },
    "Mono": { "family": "Mono Regular", "file": "fonts/Mono-Regular.ttf" },
    "Body": { "family": "Body Sans" }
  }
}
```

- Native apps download the files with the other assets and register them with the
  platform's font system before the screen that uses them is shown.
- The web renderer registers every manifest font that has a `file` as a web font
  (`@font-face` from the bundle's asset URL, `font-display: swap`) before it first draws text
  in that font, and measures the text again once the file has loaded.
- A family without a `file` resolves through the fonts the host already provides (on the
  web, the families the host page loads).
- A name that resolves nowhere falls back to the system font.

### FontWeight Values

| Value | Weight |
|-------|--------|
| `ultraLight` | 100 |
| `thin` | 200 |
| `light` | 300 |
| `regular` | 400 |
| `medium` | 500 |
| `semibold` | 600 |
| `bold` | 700 |
| `heavy` | 800 |
| `black` | 900 |

### Alignment Values

| Value | Description |
|-------|-------------|
| `left` | Left aligned |
| `center` | Center aligned |
| `right` | Right aligned |
| `justified` | Justified |
| `natural` | Natural (follows locale) |

### LineBreakMode Values

| Value | Description |
|-------|-------------|
| `wordWrap` | Wrap at word boundaries |
| `charWrap` | Wrap at character boundaries |
| `clip` | Clip at the edge, no truncation |
| `truncateHead` | Truncate at the start (…end) |
| `truncateTail` | Truncate at the end (start…) — UIKit default |
| `truncateMiddle` | Truncate in the middle (sta…end) |

With a `numberOfLines` limit, `wordWrap`, `charWrap` and `clip` stop the text after the last allowed line with no ellipsis (UILabel's drawing with those modes; the web renderer clips whole lines since 0.7.27); the `truncate*` modes put the ellipsis on that line.

### LineHeight Types

| Type | Description |
|------|-------------|
| `auto` | Automatic: the font's natural line height |
| `multiplier` | Multiple of the font's natural line height (see below) |
| `fontSizeFraction` | Fraction of font size |
| `fixed` | Fixed value in points |
| `interLineSpacing` | Additional spacing between lines, in points |

The **natural line height** is the font's own line height at its size: ascender +
descender + line gap (`UIFont.lineHeight` on iOS). It depends on the font: about
1.19 × the size for the system font (SF Pro), often 1.2 to 1.5 × for other
fonts. `multiplier` multiplies it, as UIKit's `lineHeightMultiple` does: `1.0` is
the font's default spacing. The whole difference between the line and the natural
line height goes above each line's glyphs, on every line, the first included: above
1 the glyphs sit lower in their line, below 1 they sit higher and may draw above the
label's top edge. Renderers whose text layout splits leading half and half (CSS)
shift each line by half that difference.

A `fixed` line height splits its **leading** evenly above and below each line's
glyphs, as CSS half-leading does. The leading is the line height minus the
font's ascent + descent; the line gap is not part of the reference. A one-line
label with a fixed line height, centred in a box, therefore draws its glyphs
where the same label without a line height draws them, on every engine. The
rule also holds for a line height below ascent + descent: the glyphs then
overflow the line by the same amount at the top and at the bottom, and are not
cut off, the last visible line of a text cut short by `numberOfLines` included.
The distance between lines is the `value`, and a block of n lines is n × `value`
tall.

This rule is for `fixed` only. `multiplier` is unchanged: its extra height
stays above each line's glyphs, as described above.

#### Leading

`leading` on a `fixed` line height says where the leading goes (since 0.7.27): `"split"` (default) half above and
half below the glyphs, as above; `"above"` all of it above the glyphs (a line lower than the font's own: all the
missing height comes off the top), as UIKit draws a fixed line height by itself. Use it to match a design laid
out that way; the distance between lines and the label's height are the same either way.

```json
"lineHeight": { "type": "fixed", "value": 22, "leading": "above" }
```

> Up to 0.7.18 the native engines put the whole leading of a `fixed` line above
> the glyphs, so centred one-line text sat (line height − (ascent + descent)) / 2
> lower than on the web renderer (14 pt system text on a 22 pt line: 2.67 pt).

`multiplier` is not CSS `line-height`, which is a multiple of the font size. To
carry a CSS value over, divide it by the font's natural height in em (CSS
`line-height: 1.5` on a font whose natural height is 1.2 em is `multiplier`
1.25), or use `fixed` with the size × the CSS value in points.

> Every engine reads `multiplier` this way: iOS, the web renderer, and Android
> (since 0.7.12 for bundle fonts too; up to 0.7.11 Android used SF Pro's natural
> height for every font). Up to 0.7.11 this table said "multiple of font size",
> which no engine did.

### LineHeight Example

```json
"lineHeight": { "type": "multiplier", "value": 1.4 }
```

### Underline

`underline: true` draws one line under the text, in the text's colour, at the
font's underline position and thickness. On every line the underline is exactly
as wide as that line's text: it starts at the line's first glyph and ends at
its last glyph. That covers a wrapped line, a line that ends at a line break,
and a truncated line, whose last glyph is the ellipsis. Letter spacing adds
space between glyphs, not after a line's last one, so with `letterSpacing` the
underline does not run past the text, and the label is as wide as its longest
line. A negative `letterSpacing` does not shorten the underline either: it
still ends under the last glyph. A link needs no separate rule view whose width
has to be guessed:

<!-- @dsl-skip: text style fragment -->
```json
{ "fontSize": 14, "letterSpacing": 2, "underline": true, "numberOfLines": 1 }
```

The rule covers text with `underline` or `strikethrough` only. Text without a
decoration is not covered: whether the spacing after a line's last glyph counts
in the label's width stays as each engine does it today.

`strikethrough` follows the same rule.

### LetterSpacing Types

| Type | Description |
|------|-------------|
| `auto` | Automatic (no kerning applied) |
| `fixed` | Fixed value in points |

### LetterSpacing Example

Object form, or a bare number shorthand for fixed spacing in points:

```json
"letterSpacing": { "type": "fixed", "value": -1.5 }
```

```json
"letterSpacing": -1.5
```

### Kerning

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> kern the text.

Fonts move some pairs of letters closer (pair kerning, as "Ta" or "AV"). `auto`
(default) keeps it; `none` draws every letter at its own advance, as a design
tool shows text with kerning off. A 13 pt "Talent management" is about 1 pt
wider with `none`.

```json
{
  "type": "label",
  "id": "unkernedTitle",
  "content": {
    "properties": { "text": "Talent management" },
    "style": { "text": { "fontSize": 13, "kerning": "none" } }
  }
}
```

- Works on labels, buttons, text fields and text views, and on a label's range
  spans (`kerning` on a span, [label.md](components/label.md#spans)).
- A `letterSpacing` wins: with one set, the spacing is drawn and `kerning` changes
  nothing. `letterSpacing: 0` keeps its meaning.
- iOS: an explicit `.kern` of 0. Web: `font-kerning: none`.

### Complete Example

<!-- @dsl-skip: text style fragment -->
```json
{
  "text": {
    "fontSize": 16,
    "fontWeight": "medium",
    "color": "#333333",
    "alignment": "center",
    "lineHeight": { "type": "multiplier", "value": 1.4 },
    "letterSpacing": { "type": "fixed", "value": 0.5 },
    "numberOfLines": 2
  }
}
```

### Autoshrink Example

Shrink a single-line title to fit narrow containers instead of truncating it:

<!-- @dsl-skip: text style fragment -->
```json
{
  "text": {
    "fontSize": 22,
    "numberOfLines": 1,
    "adjustsFontSizeToFitWidth": true,
    "minimumScaleFactor": 0.6
  }
}
```

---

## Transform

View transformations.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `translateY` | number | 0 | Vertical translation |
| `scale` | number | 1.0 | Scale factor |
| `rotation` | number | 0 | Rotation in degrees |

### Example

```json
{
  "transform": {
    "translateY": -10,
    "scale": 0.95,
    "rotation": 45
  }
}
```

---

## Component Style Summary

### ViewStyle

| Property | Type |
|----------|------|
| `material` | Material |
| `alpha` | number / expression |
| `contentMode` | ContentMode |
| `transform` | Transform |
| `edgeFade` | EdgeFade |
| `cutouts` | Cutout[] |

### Edge Fade

> Since 0.7.26 on iOS and the web renderer; Android is planned. Earlier engines
> draw the content to the edge.

`edgeFade` on a `view` fades its content out towards one or more edges, to clear.
The background behind the view shows through, so it works over any picture or
gradient. A typical use is a list under a floating bar.

```json
{
  "style": {
    "edgeFade": {
      "top": { "length": 24 },
      "bottom": { "length": 48, "inset": 12 }
    }
  }
}
```

Sides: `top`, `bottom`, `leading`, `trailing`. Each takes:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `length` | number | | Points over which the content goes from clear to opaque |
| `inset` | number | `0` | Clear points between the edge and the start of the fade |
| `safeArea` | boolean | `true` | Start from the safe area instead of the view's edge |

### Cutouts

`cutouts` on a `view` cuts shapes out of it: its material, its shadow and its
children are not drawn there, so what is behind the view shows through. A
typical use is a row of overlapping round pictures, each with a clear ring cut
where the next one lies over it.

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> draw the whole view.

```json
{
  "type": "view",
  "id": "avatarFrame",
  "content": {
    "layout": { "width": 40, "height": 40 },
    "style": {
      "material": [
        { "id": "avatarFill", "type": "fill", "content": { "solid": "#D9DEE8" } },
        { "id": "avatarCorner", "type": "corner", "content": { "radius": "capsule" } }
      ],
      "cutouts": [
        { "shape": "circle", "x": 28, "y": -3, "width": 46, "height": 46 }
      ]
    }
  }
}
```

Each cut takes:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `shape` | `circle` / `rect` | `rect` | A circle (an ellipse when `width` and `height` differ) or a rectangle |
| `x`, `y` | number / expression | `0` | The cut's top-left corner in the view's points; it may lie partly outside the view |
| `width`, `height` | number / expression | | The cut's size. A cut without a size is left out |
| `corner` | number / expression | `0` | `rect`: corner radius |

- The view's shadow is cast by the shape without the cuts (iOS); on the web the
  shadow is cut where the cuts are.
- Expressions read the view's scope (an `item` in a list cell) and are worked
  out when the view lays out.
- With an `edgeFade` on the same view the fade wins and the cuts are not drawn.
- Overlapping cuts make one hole on iOS; on the web two cuts that overlap fill
  each other in where they overlap, so keep cuts apart.

### ContentMode Values

How a view positions or scales its content within its bounds. Available on `view`, `image`, `icon`, and most other component styles.

| Value | Behavior |
|-------|----------|
| `scaleToFill` | Stretch to fill, ignoring aspect ratio |
| `scaleAspectFit` | Scale to fit, preserving aspect ratio (may letterbox) |
| `scaleAspectFill` | Scale to fill, preserving aspect ratio (may crop) |
| `redraw` | Redraw on bounds change |
| `center` | Center, no scaling |
| `top` | Pin to top |
| `bottom` | Pin to bottom |
| `left` | Pin to left |
| `right` | Pin to right |
| `topLeft` | Pin to top-left |
| `topRight` | Pin to top-right |
| `bottomLeft` | Pin to bottom-left |
| `bottomRight` | Pin to bottom-right |

> For images, `scaleAspectFill` (fill + crop) and `scaleAspectFit` (fit + letterbox) are the two you'll reach for most.

### LabelStyle

| Property | Type |
|----------|------|
| `text` | TextModel |
| `material` | Material |
| `alpha` | number / expression |

### ButtonStyle

| Property | Type |
|----------|------|
| `text` | TextModel |
| `material` | Material |
| `alpha` | number / expression |

### ImageStyle

| Property | Type |
|----------|------|
| `contentMode` | ContentMode |
| `tintColor` | Color |
| `renderingMode` | RenderingMode |
| `corner` | Corner |
| `material` | Material |
| `alpha` | number / expression |

### IconStyle

| Property | Type | Description |
|----------|------|-------------|
| `tint` | Color | Primary icon tint color |
| `color` | Color | Alternative color property |
| `hierarchicalColor` | Color | Draws the symbol hierarchically in this colour, as `UIImage.SymbolConfiguration(hierarchicalColor:)`. See [Symbol rendering modes](#symbol-rendering-modes). Web since 0.7.27 |
| `paletteColors` | [Color] | Draws the symbol in palette mode, one colour per layer level (primary, secondary, tertiary), as `UIImage.SymbolConfiguration(paletteColors:)`. Since 0.7.27 |
| `symbolRenderingMode` | string | `"monochrome"`, `"hierarchical"`, `"palette"` or `"multicolor"`. Absent: the symbol's own preferred mode, else monochrome. See [Symbol rendering modes](#symbol-rendering-modes). Since 0.7.27 |
| `renderingMode` | RenderingMode | Image rendering mode |
| `fontId` | string | Custom font identifier |
| `symbolFontSize` | number | Symbol font size |
| `symbolWeight` | FontWeight | Weight of a symbol's strokes, with the names of [`fontWeight`](#fontweight-values). Since 0.7.26 on iOS and the web renderer. The web renderer draws `semibold`, `heavy` and `black` as thick as iOS since 0.7.27 (it drew them as `medium` and `bold`); `ultraLight`, `thin` and `light` are drawn as `regular` |
| `symbolScale` | string | `"small"`, `"medium"` (default) or `"large"`: the symbol's scale at its `symbolFontSize`, as `UIImage.SymbolConfiguration(scale:)` (a small `xmark` in a close button). The scale changes the drawn glyph and the icon's size; the point size stays the same. Since 0.7.27 |
| `contentMode` | ContentMode | Content alignment |
| `transform` | Transform | Icon transform |
| `material` | Material | Background material |
| `alpha` | number / expression | Opacity (0.0-1.0) |

### Symbol rendering modes

> Since 0.7.27 on the web renderer; iOS planned. Earlier engines draw the symbol in one colour.

How an SF Symbol's layers are coloured, as UIKit's symbol configurations:

| Mode | Look | UIKit |
|------|------|-------|
| `monochrome` | Every layer in the tint | `.preferringMonochrome()` |
| `hierarchical` | One colour (`hierarchicalColor`, else the tint) at full strength for the primary layer and fainter for the secondary and tertiary ones: a wand drawn solid with its sparkles lighter | `SymbolConfiguration(hierarchicalColor:)` |
| `palette` | One colour per layer level from `paletteColors` (the last one repeats); the tint when none | `SymbolConfiguration(paletteColors:)` |
| `multicolor` | The symbol's own colours (a red heart, a yellow sun); layers that follow the tint take the tint | `.preferringMulticolor()` |

Without `symbolRenderingMode`, `paletteColors` means `palette` and `hierarchicalColor`
means `hierarchical`. With none of the three, the symbol draws in its own preferred mode
(a few symbols prefer hierarchical), else monochrome, as `UIImage(systemName:)` does. A
symbol without layers for a mode draws in monochrome. A variable symbol (`wifi`,
`speaker.wave.3`) takes `properties.variableValue` ([icon.md](components/icon.md)).

```json
{ "type": "icon", "content": {
  "properties": { "type": "symbol", "name": "wand.and.sparkles" },
  "style": { "symbolFontSize": 22, "tint": "#1C1C1E", "symbolRenderingMode": "hierarchical" } } }
```

### RenderingMode Values (for Icons)

| Value | Description |
|-------|-------------|
| `original` | Render with original colors |
| `template` | Render as template (uses tint color) |

### Tint dimming

While a system sheet (`presentation` `sheet`, `pageSheet` or `formSheet`, at any
detent), an alert or an action sheet is up, everything under it draws its tint
colour dimmed, as UIKit does (`tintAdjustmentMode` `.dimmed` on the presenting
views). Nothing has to be declared: it follows from what is drawn in the tint.

- **Dimmed:** an icon's SF Symbol or template image in its `tintColor` / `tint`
  (or the system tint), a symbol in the `hierarchical` mode without a
  `hierarchicalColor`, an image with `renderingMode` `alwaysTemplate`, and a button
  with `style.system` of variant `plain`, `tinted`, `filled`, `borderedTinted` or
  `borderedProminent`.
- **The dimmed tint** is the colour's luminance as a grey, at 80% of the colour's
  alpha: black becomes black at 0.8 (51 over white), the system blue `#0088FF` a
  grey of 134 at 0.8 (158 over white), `#FF383C` 138 at 0.8. The luminance weighs
  the linear sRGB channels 0.2225 / 0.7169 / 0.0606 and is encoded back with the
  sRGB curve. The same in dark mode.
- **A system button** takes its disabled look instead: the fill becomes the system
  fill (`rgba(118,118,128,0.12)`, dark `0.24`) and the title and image the tertiary
  label colour (`rgba(60,60,67,0.3)`, dark `rgba(235,235,245,0.3)`); a `plain`
  button's title black at 0.18 in light mode. Its own `tint` and `foreground` dim
  too. `glass`, `prominentGlass` and `gray` buttons are not dimmed by the web
  renderer (iOS greys a `prominentGlass` one).
- **Not dimmed:** a label's or text field's text colour, a view's fill or
  material, a symbol's `palette` or `multicolor` colours, an image drawn in its
  own colours.
- **Not dimming:** a full-screen or over-full-screen modal, a cross-dissolve, and
  every transition presentation (`popup` and `sheet` presets, a custom `presentation`
  block): only UIKit's own sheets and alerts dim.
- **Timing:** the tint eases into its dimmed form with the presentation (about half
  way at 0.1 s, done by about 0.35 s) and back as the sheet or alert goes away.

Measured on the iOS 26.5 simulator (template symbols, `UIButton.Configuration`
buttons, a label and a view under each presentation style). Since 0.7.27 on the web
renderer; the iOS engine gets it from UIKit. Earlier web renderers drew the tint
unchanged under a sheet.

### TextFieldStyle

| Property | Type |
|----------|------|
| `text` | TextModel |
| `placeholder` | TextModel |
| `tintColor` | Color |
| `padding` | EdgeInsets |
| `material` | Material |
| `alpha` | number / expression |

### TextViewStyle

| Property | Type |
|----------|------|
| `text` | TextModel |
| `placeholder` | TextModel |
| `tintColor` | Color |
| `padding` | EdgeInsets |
| `material` | Material |
| `alpha` | number / expression |

> Every component style below also accepts the shared `contentMode`, `alpha`, and `transform` fields (omitted from the per-component tables for brevity).

### ToggleStyle

| Property | Type | Description |
|----------|------|-------------|
| `onTintColor` | Color | Track color when on |
| `thumbTintColor` | Color | Thumb color |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

See [components/toggle.md](components/toggle.md).

### SliderStyle

| Property | Type | Description |
|----------|------|-------------|
| `minimumTrackTintColor` | Color | Filled track |
| `maximumTrackTintColor` | Color | Unfilled track |
| `thumbTintColor` | Color | Thumb color |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

See [components/slider.md](components/slider.md).

### PickerStyle

| Property | Type | Description |
|----------|------|-------------|
| `text` | TextModel | Menu-mode label text |
| `selectedSegmentTintColor` | Color | Selected segment (segmented mode) |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

See [components/picker.md](components/picker.md).

### DatePickerStyle

| Property | Type | Description |
|----------|------|-------------|
| `tintColor` | Color | Accent color for controls |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

See [components/date-picker.md](components/date-picker.md).

### PageControlStyle

| Property | Type | Description |
|----------|------|-------------|
| `pageIndicatorTintColor` | Color | Inactive dot color |
| `currentPageIndicatorTintColor` | Color | Active dot color |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

The tints win over the dot colors of the control's `properties.style` (`automatic`, `light`, `dark`). See [components/page-control.md](components/page-control.md).

### ActivityIndicatorStyle

| Property | Type | Description |
|----------|------|-------------|
| `indicatorStyle` | `medium` \| `large` | Spinner size |
| `color` | Color (hex) | Spinner tint |
| `material` | Material | Background |
| `alpha` | number / expression | Opacity |

See [components/activity-indicator.md](components/activity-indicator.md).

---

## Style Pointers [Advanced]

Reference shared styles by ID. A pointer is a Style Entity without `content` — just `id` (and optionally `type`):

```json
{
  "style": {
    "text": { "id": "primaryButtonText" }
  }
}
```

The `"type"` field is optional for pointers — the parent key (`"text"`, `"material"`, etc.) already identifies the expected style type. Including `"type"` is still valid and ignored during resolution:

```json
{
  "style": {
    "text": { "id": "primaryButtonText", "type": "text" }
  }
}
```

The pointer is resolved at decode time against styles defined in the app-level `styles` array, allowing styles to be defined once and reused across components.

---

## EdgeInsets

Padding/margin specification.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `top` | number | Top inset |
| `left` | number | Left inset |
| `bottom` | number | Bottom inset |
| `right` | number | Right inset |

### Example

```json
{
  "padding": {
    "top": 12,
    "left": 16,
    "bottom": 12,
    "right": 16
  }
}
```
