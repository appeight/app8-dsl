# TextView

Multi-line text input.

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.text` | string/expression | | The text shown when there is no `bindVariable`. An expression follows its variables (a text loaded after the screen opened shows), except while the view is being edited |
| `properties.placeholder` | string | | Placeholder text |
| `properties.bindVariable` | string | | Variable for two-way binding |
| `properties.keyboardType` | KeyboardType | `default` | Keyboard type |
| `properties.textContentType` | TextContentType | | Autofill hint |
| `properties.returnKeyType` | ReturnKeyType | `default` | Return key label |
| `properties.keyboardAppearance` | string | `default` | `default`, `light` or `dark`, as on a [text field](text-field.md#keyboard-appearance) |
| `properties.inputAccessory` | Component | | Shown above the keyboard while this view has the focus, as on a [text field](text-field.md#input-accessory) |
| `properties.autocapitalization` | Autocap | `sentences` | Auto-capitalization |
| `properties.autocorrection` | boolean | true | Auto-correction. `false` also leaves out the prediction bar above the keyboard |
| `properties.maxLength` | number | | Max character count |
| `properties.isEnabled` | boolean/expression | true | Enable input; false on the focused view keeps the focus and refuses changes (as [text field](text-field.md#disabled-while-focused)) |
| `properties.scrollEnabled` | boolean | true | Enable scrolling. `false`: without a height in the layout, the view is as tall as its text (see [Height from the text](#height-from-the-text)) |
| `properties.autoGrow` | boolean | false | The height follows the text, between `minHeight` and `maxHeight`; the view scrolls past `maxHeight` |
| `properties.minHeight` | number | 44 | Minimum height when autoGrow |
| `properties.maxHeight` | number | 200 | Maximum height when autoGrow |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility) |

## Height from the text

A text view with `autoGrow: true`, or with `scrollEnabled: false`, is as tall as
its text at the width the layout gives it, plus `style.padding` (12 on every
edge by default), and never less than one line. With `autoGrow` the height stays
between `minHeight` (default 44) and `maxHeight` (default 200) and the text
scrolls past it; it grows and shrinks as the text changes, typed or set through
`bindVariable`. A height in the layout wins over it. So a read-only text view
(`isEnabled: false`) that shows a bound text needs no height of its own.

A text view that is read-only (`isEnabled: false`) before it takes the focus stays
selectable, as a `UITextView` with `isEditable` false: a long press selects the word
under the finger. It brings no keyboard, no focus look and no `focus` / `blur`
trigger. One that turns read-only while focused keeps its focus and keyboard (see
`isEnabled` above). The web renderer selects too since 0.7.27.

Before 0.7.27, iOS made no height for `autoGrow` (a text view without a height
drew nothing until the first edit) and the web left `autoGrow` out.

## Line breaking

A text view breaks its lines greedily, as `UITextView` does with a plain text
(TextKit 2, measured on iOS 26.5, editable or read-only): a short last word stays
alone on the last line ("Your friends are gonna need" / "this"). A
[label](label.md) breaks as `UILabel` does, with UIKit's push-out rule: a lone
short last word of a two-line paragraph takes the word before it along ("Your
friends are gonna" / "need this"). For read-only text that should break like a
label, use a label.

## Triggers

| Trigger | When |
|---------|------|
| `focus` | Field gains focus |
| `blur` | Field loses focus |

## Style: TextViewStyle

| Property | Type | Description |
|----------|------|-------------|
| `text` | TextModel | Input text styling |
| `placeholder` | TextModel | Placeholder styling |
| `tintColor` | Color | Cursor/selection color |
| `padding` | EdgeInsets | Content padding |
| `material` | Material | Background |

## Example

<!-- @dsl-type: Component -->
```json
{
  "type": "textView",
  "content": {
    "properties": {
      "placeholder": "Enter your notes...",
      "bindVariable": "notes",
      "autoGrow": true,
      "maxHeight": 200
    },
    "style": {
      "material": [
        { "fill": { "solid": "#F5F5F5" } },
        { "corner": { "radius": 8 } }
      ],
      "text": { "fontSize": 16, "color": "#333333" },
      "placeholder": { "fontSize": 16, "color": "#999999" },
      "padding": { "top": 12, "left": 12, "bottom": 12, "right": 12 }
    },
    "layout": {
      "leading": 20,
      "trailing": 20,
      "height": 120
    }
  }
}
```
