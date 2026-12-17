# Label

Text display component.

## Content Properties

| Property | Type | Description |
|----------|------|-------------|
| `properties.text` | string \| LocalizedString | Text content. A plain string (supports `{{expressions}}`) or the `{"$i18n": "key"}` localization marker — see [localization.md](../localization.md) |
| `properties.numberOfLines` | number | Max lines (`0` = unlimited). Also settable via the text style. Set `1` on every label that is a one-liner by meaning: prices, totals, quantities, badges, button titles, tab and chip labels, dates. A one-line label hugs its text and never wraps, whatever its container; give its container room (or let it hug) instead of letting it wrap. Since 0.7.11 a label whose text changes re-measures, so a longer value never wraps because the shorter one fitted |
| `properties.backgroundColor` | color/expression | Background color. Accepts an expression or the wrapped `{ value, animation }` form |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | Hide via expression, e.g. `"{{!isChecked}}"` |
| `properties.spans` | Span[] | Inline rich-text overrides on character ranges — see [Spans](#spans) |
| `style` | LabelStyle | Text styling |
| `layout` | Layout | Position and size |
| `states` | States | State definitions |

## Spans

`spans` apply per-character-range style overrides on top of the base text style — for a colored keyword or a different font on one word, without splitting into sibling labels. A span with a `symbol` instead puts a symbol inside the line of text — see [Inline symbols](#inline-symbols).

Spans belong to labels. A button's `title` takes no `spans`: for a title with mixed styles, draw a
label and lay a plain button over it, or give a view with the label `actions`.

| Field | Type | Description |
|-------|------|-------------|
| `from` | number | Start index (inclusive, UTF-16 offset). Range spans |
| `to` | number | End index (exclusive). Range spans |
| `fontFamily` | string | Font override for the range: a font name as in a text style's `fontFamily`, at the label's font size. A name the app does not have changes nothing. The line grows to the tallest font in it. The web renderer draws it since 0.7.27 |
| `kerning` | `auto` / `none` | Range spans: the font's pair kerning in the range, over the text style's (see [Kerning](../styles.md#kerning)). Since 0.7.27 |
| `fontWeight` | FontWeight | Range spans: the weight of the text in the range (`regular`, `semibold`, `bold`…), over the span's `fontFamily` or the label's font. The system font takes every weight; another family its bold face from `semibold` up, when it has one. Since 0.7.27 |
| `fontStyle` | `normal` / `italic` | Range spans: italic text in the range, from the family's italic face when it has one. Since 0.7.27 |
| `color` | string | Hex color override for the range; on a symbol span, the symbol's color |
| `symbol` | string/expression | SF Symbol name drawn inline at `at` (Android: SF → Material table). Makes the span a symbol span. An empty name (e.g. `"{{done ? 'checkmark' : ''}}"`) draws nothing. Since 0.7.20 |
| `at` | number | Symbol spans: the UTF-16 offset of the text the symbol goes before. Default: the end of the text. Clamped to the text. Since 0.7.20 |
| `scale` | number | Symbol spans: the symbol's point size as a multiple of the font size at its position. Default `1`. Since 0.7.20 |
| `weight` | FontWeight | Symbol spans: the symbol's weight. Default: the weight of the font at its position. Since 0.7.20 |
| `spacing` | number | Symbol spans: the space between the symbol and a character it touches, in em of the font size at its position. Default `0.25` (`0` with `align: "baseline"`). Since 0.7.20 |
| `align` | `capHeight` / `baseline` | Symbol spans: the symbol's vertical placement. `capHeight` (default): centred on the capitals. `baseline`: the system's own placement of a symbol image in text. See [Vertical position](#inline-symbols). Since 0.7.27 |

Out-of-range indices are clamped silently. For ASCII/BMP text the offsets match character positions.

```json
{
  "type": "label",
  "content": {
    "properties": {
      "text": "Total: $42.00",
      "spans": [
        { "from": 7, "to": 13, "color": "#34C759", "fontFamily": "Menlo" }
      ]
    }
  }
}
```

### Inline symbols

A span with `symbol` draws an SF Symbol inside the text, as part of its line, the way an iOS text attachment with a symbol image does: it is sized to the text, takes the text's color, wraps and truncates with the text and is part of the label's size. Use it for a checkmark after "Added", a chevron after a link, a star before a rating, instead of an `icon` and a `label` in a stack, or a Unicode glyph the label's font may not have.

<!-- @dsl-type: Component -->
```json
{
  "type": "label",
  "content": {
    "properties": {
      "text": "Added",
      "spans": [
        { "from": 0, "to": 5, "color": "#1E7D32" },
        { "symbol": "checkmark", "at": 5 }
      ]
    },
    "style": { "text": { "fontFamily": "Georgia", "fontSize": 15 } }
  }
}
```

| Rule | |
|---|---|
| Position | The symbol goes before the character at `at` (a UTF-16 offset in the text as displayed, after `{{expressions}}` and localization). `at` defaults to the end of the text; values below 0 are 0, values past the end are the end. Several symbols at one offset are drawn in the order of `spans`. Symbols do not move the offsets of other spans: `from`, `to` and `at` all count the text alone. |
| Size | A symbol of point size `scale × font size`, where the font is the one at its position (the base text style, or a range span's font that covers the character before it). The default `scale: 1` is the size an SF Symbol configured with the text's font has: about as tall as the capitals. Android and the web renderer draw the Material Symbol in an em of `1.2 × scale × font size`, as for an [icon](icon.md) (a Material glyph fills about 5/6 of its em), in a box of its live area: `scale × font size` wide, the em overflowing it evenly. Autoshrink scales symbols with the text. |
| Vertical position | `align: "capHeight"` (default): centred on the text's capitals: the middle of the symbol is half the cap height above the baseline, for any `scale`. `align: "baseline"` (0.7.27): the symbol is placed as the system places a symbol image in text when an app appends `NSAttributedString(attachment: NSTextAttachment(image:))` to its text, the usual way in UIKit. The rule: the attachment's bounds stay unset (the symbol image's own size, baseline offset and alignment insets place it: the bottom of its cap-height alignment rect on the baseline); its character carries the system font at the symbol's point size (`scale` × the text's size) and nothing else (no letter spacing or paragraph style), because the system draws a symbol image in text at its character's font size, not at the image's own point size: an attachment with no font draws at a label's default 17 pt, whatever the image was made at. To match a native screen that appends the attachment with no font, give `scale` 17 ÷ the font size; no space is added around it (`spacing` defaults to `0`) and nothing glues it to the word, so a line may break before it as in a native label. The label is then as tall and as wide as a native label with that text. `capHeight` and `baseline` can differ by up to about 2 pt in height and place; use `baseline` to match a native screen drawn that way. Engines before 0.7.27 draw `capHeight`, so apps made before it do not change |
| Spacing | `spacing × font size` of space (default `0.25` em) on each side of the symbol that touches a non-space character, another symbol included; none on a side next to white space or at the start or end of the text; between two symbols both spacings add up. Letter spacing still applies on top. The space is outside the symbol's box (iOS: the attachment image; Android and web: the live-area box), so the gap looks the same on every platform. `"spacing": 0` glues the symbol to the word. The symbol and the word it touches still do not break apart. |
| Color | The text color at its position (the base color, or a range span's `color` that covers the character before it); the span's own `color` wins. A symbol at offset 0 takes the style of the first character. |
| Weight | The weight of the font at its position (`fontWeight` of the text style; a custom font's own weight), unless `weight` is set (`ultraLight` … `black`, as [FontWeight](../styles.md#fontweight-values)). |
| Line breaking | A symbol is one unbreakable glyph. A line can break where the text can, and at a space next to a symbol; a symbol that touches a word (no space between) stays on that word's line. `numberOfLines`, `alignment`, `lineBreakMode` and truncation treat it as part of the text. Truncation drops a symbol that does not fit whole (it is never cut in half). |
| Text changes | The symbol is placed again, and the label measured again, whenever the text, the spans or the style change. `at` is clamped against the new text. |
| Accessibility | Decorative: VoiceOver and TalkBack read the text without the symbol. Say it in the text when it matters. |
| Unknown symbol | An SF Symbol the platform does not have (or, on Android, a name without a Material Symbol) draws nothing and logs a warning, as an `icon` does. |
| Older engines | Engines before 0.7.20 ignore a symbol span (`value.ignored` for its missing `from`) and draw the text without it. |

A name followed by a verified seal, placed as a native label places it:

<!-- @dsl-type: Component -->
```json
{
  "type": "label",
  "content": {
    "properties": {
      "text": "Anna Berg",
      "spans": [ { "symbol": "checkmark.seal.fill", "color": "#0A84FF", "align": "baseline" } ]
    },
    "style": { "text": { "fontSize": 26, "fontWeight": "semibold" } }
  }
}
```

A symbol with no text around it (`"text": ""`) is a label that holds only the symbol, sized like text of its style.

## Style: LabelStyle

| Property | Type | Description |
|----------|------|-------------|
| `text` | TextModel | Typography styling |
| `material` | Material | Background material |
| `alpha` | number | Opacity (0.0-1.0) |

## Example

<!-- @dsl-type: Component -->
```json
{
  "type": "label",
  "content": {
    "properties": {
      "text": "Hello, {{userName}}!"
    },
    "style": {
      "text": {
        "fontSize": 24,
        "fontWeight": "bold",
        "color": "#333333",
        "alignment": "center"
      }
    },
    "layout": {
      "leading": 20,
      "trailing": 20,
      "top": 50
    }
  }
}
```
