# View

General-purpose container for grouping and layout.

## Content Properties

| Property | Type | Description |
|----------|------|-------------|
| `children` | Component[] | Child components |
| `style` | ViewStyle | View styling |
| `layout` | Layout | Position and size |
| `actions` | Actions | Tap actions |
| `states` | States | State definitions |
| `triggers` | Triggers | State triggers |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression/animated | Hide component; see [Visibility](../components.md#visibility). Wrapped with an `animation`, a change animates ([Animated visibility](../animations.md#animated-visibility)) |
| `properties.isEnabled` | [boolean](../variables.md#boolean-coercion)/expression | Since 0.7.27 (web; iOS planned). `false` makes the view a disabled control (a disabled `UIControl`): it still takes the touches that land on it, but its tap actions do not run, its `touchDown`/`touchUp` triggers do not fire and interactive glass ([`container: true`](../styles.md#glass-as-a-content-container)) does not grow. Unlike `interaction.enabled: false`, nothing under it gets the touch. Default `true` |
| `properties.transformRotation` | number/expression/animated | Rotation in degrees, clockwise, about the centre; animatable ([transformRotation](../animations.md#transformrotation)) |

## Style: ViewStyle

| Property | Type | Description |
|----------|------|-------------|
| `material` | Material | Background material |
| `alpha` | number | Opacity (0.0-1.0) |
| `contentMode` | ContentMode | Content alignment |
| `transform` | Transform | View transform |
| `blendMode` | BlendMode | How the view composites with content beneath it (`normal`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `colorDodge`, `colorBurn`, `softLight`, `hardLight`, `difference`, `exclusion`, `hue`, `saturation`, `color`, `luminosity`, and since 0.7.27 `plusDarker`, `plusLighter`). Same as Figma / CSS `mix-blend-mode`. See [Blend mode](view.md#blend-mode). |

## Blend mode

`blendMode` composites the whole view (its material, content and children, drawn
together first) with what is drawn beneath it, as Core Animation's
`compositingFilter` and CSS `mix-blend-mode`. The default `normal` draws it over.

`plusLighter` adds the colours (a glow: black does nothing, light parts brighten
towards white); `plusDarker` adds them the other way (white does nothing, dark parts
darken towards black). Both since 0.7.27.

A single fill layer has no blend mode: to blend a gradient (a glow over a photo,
a dark wash that keeps the picture's colour), put the gradient on a view of its own
and give that view the `blendMode`.

```json
{ "type": "view", "id": "glow", "content": {
  "style": { "blendMode": "plusLighter", "material": [ { "id": "glowFill", "type": "fill", "content": { "gradient": {
    "start": { "x": 0.5, "y": 0, "color": "#FFFFFF66" }, "end": { "x": 0.5, "y": 1, "color": "#00000000" } } } } ] },
  "layout": { "top": 0, "leading": 0, "trailing": 0, "height": 240 } } }
```

Web: `plusLighter` is `plus-lighter` in every browser; `plus-darker` exists only in
Safari, so the other browsers draw `plusDarker` as `multiply` (close on dark parts,
lighter where both colours are mid-tones). See [platforms.md](../platforms.md).

## ContentMode Values

| Value | Description |
|-------|-------------|
| `scaleToFill` | Stretch to fill |
| `scaleAspectFit` | Fit maintaining aspect ratio |
| `scaleAspectFill` | Fill maintaining aspect ratio |
| `center` | Center without scaling |

See [styles.md → ContentMode Values](../styles.md#contentmode-values) for the full list (edge and corner alignments).

## Example

```json
{
  "type": "view",
  "content": {
    "style": {
      "material": [
        { "fill": { "solid": "#FFFFFF" } },
        { "corner": { "radius": 12, "curve": "continuous" } }
      ],
      "alpha": 1.0
    },
    "layout": {
      "leading": 16,
      "trailing": 16,
      "height": 100
    },
    "children": [ ]
  }
}
```
