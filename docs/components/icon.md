# Icon

Displays an icon — an SF Symbol, a bundled asset, or a remote image — with an optional tint and background. The `type` selects the source.

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.type` | IconType | | Icon source — see [Icon Types](#icon-types) |
| `properties.name` | string | | SF Symbol name (`type: "symbol"`) or asset name (`type: "asset"`) |
| `properties.url` | string | | Image URL (`type: "remote"`) |
| `properties.tintColor` | color/expression | | Tint color. Accepts an expression, e.g. `"{{item.iconColor}}"`, or the wrapped `{ value, animation }` form |
| `properties.variableValue` | number/expression | | 0 to 1 for a variable symbol (`wifi`, `speaker.wave.3`, `chart.bar.fill`): the layers past the value are drawn faint, as `UIImage(systemName:variableValue:)`. Absent: every layer full. Since 0.7.27 (web; iOS planned) |
| `properties.shadow` | Shadow layer | | A shadow that follows the symbol's or image's shape, as a text style's `shadow` (see [Text shadow](../styles.md#text-shadow)). Since 0.7.27 |
| `properties.backgroundColor` | color/expression | | Background color. Accepts an expression or the wrapped `{ value, animation }` form |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide via expression, e.g. `"{{!isChecked}}"` |
| `style` | IconStyle | | Icon styling — see [styles.md → IconStyle](../styles.md#iconstyle) |
| `layout` | Layout | | Position and size |

> **Tint via property or style**: the `tintColor` property is expression- and animation-friendly — prefer it for dynamic colors. The static `tint`/`color` on [IconStyle](../styles.md#iconstyle) is equivalent for fixed colors.

## Icon Types

| `type` | Source | Companion property |
|--------|--------|--------------------|
| `symbol` | SF Symbol | `name` (e.g. `"heart.fill"`) |
| `asset` | Bundled image asset | `name` |
| `remote` | Remote image | `url` |
| `none` | Renders nothing | — |

> SF Symbol **weight and scale** are set through the icon's [IconStyle](../styles.md#iconstyle) (`symbolFontSize`, `symbolWeight`, `symbolScale`, `renderingMode`, …), not as `properties`. Its colours by layer (hierarchical, palette, multicolor) too: see [Symbol rendering modes](../styles.md#symbol-rendering-modes).

## Style: IconStyle

The most-used fields are below; see [styles.md → IconStyle](../styles.md#iconstyle) for the full set (`renderingMode`, `symbolFontSize`, `fontId`, `contentMode`, `transform`, …).

| Property | Type | Description |
|----------|------|-------------|
| `tint` | Color | Icon color (static; for dynamic use the `tintColor` property) |
| `symbolFontSize` | number | SF Symbol point size |
| `material` | Material | Background |
| `alpha` | number | Opacity |
| `contentMode` | `center` / `scaleAspectFit` / `scaleAspectFill` / `scaleToFill` | How a symbol sits in the icon's frame. Default `center`: drawn at `symbolFontSize`, centred, overflowing a smaller frame evenly. The scale modes scale the symbol's image (its whole box at `symbolFontSize`, with the room around the glyph) to fit, fill or stretch to the frame, as `UIImageView` does: `circlebadge.fill` fitted to a 9.67 pt frame shows a dot of about 7.9 pt. Web renderer since 0.7.27 (it drew the point size in every mode) |

## Example

<!-- @dsl-type: Component -->
```json
{
  "type": "icon",
  "content": {
    "properties": {
      "type": "symbol",
      "name": "heart.fill",
      "tintColor": "{{isLiked ? '#FF3B30' : '#C7C7CC'}}"
    },
    "style": {
      "symbolFontSize": 24
    },
    "layout": {
      "width": 44,
      "height": 44
    }
  }
}
```

## See Also

- [styles.md → IconStyle](../styles.md#iconstyle) — full icon styling surface
- [image.md](image.md) — for content images rather than glyphs
