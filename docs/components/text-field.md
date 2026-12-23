# TextField

Single-line text input.

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.placeholder` | string | | Placeholder text |
| `properties.text` | string/expression | | Initial/current text (use `bindVariable` for two-way sync) |
| `properties.bindVariable` | string | | Variable for two-way binding |
| `properties.keyboardType` | KeyboardType | `default` | Keyboard type |
| `properties.textContentType` | TextContentType | | Autofill hint |
| `properties.returnKeyType` | ReturnKeyType | `default` | Return key label |
| `properties.isSecure` | boolean | false | Password field |
| `properties.isEnabled` | boolean/expression | true | Whether the field takes changes; see [Disabled while focused](#disabled-while-focused) |
| `properties.autocapitalization` | Autocap | `sentences` | Auto-capitalization |
| `properties.autocorrection` | boolean | true | Auto-correction. `false` also leaves out the prediction bar above the keyboard |
| `properties.maxLength` | number | | Max character count; a change that would go over is refused |
| `properties.advanceWhenFull` | boolean | false | With `maxLength`: the next field takes the focus once the text is full |
| `properties.inputMask` | string | | Digit mask: `#` takes one digit, every other character is written as is (`"(###) ###-####"`). See [Input rules](#input-rules) |
| `properties.inputMaskPlaceholder` | string | | With `inputMask`: the part not typed yet, drawn after the typed text in the placeholder colour (`"MM / DD / YYYY"`). See [Input rules](#input-rules). Since 0.7.27 |
| `properties.inputMaskEagerLiterals` | boolean | `false` | With `inputMask`: once a section is full, the characters after it up to the next `#` are written too (`0314` gives `03 / 14 / `), so the caret stands where the next digit goes. See [Input rules](#input-rules). Since 0.7.27 |
| `properties.inputMaskActiveSectionColor` | color | | With `inputMaskPlaceholder`: the placeholder section the next digit goes into is drawn in this colour (`YYYY` after `03 / 14 / `); the rest keeps the placeholder colour. See [Input rules](#input-rules). Since 0.7.27 |
| `properties.characters` | string | | The characters that may be typed or pasted, as a regex character class (`"0-9"`, `"[A-Z ]"`); others are left out |
| `properties.allowedCharacters` | string | | Regex pattern matched against each insertion (typed character or pasted text); an insertion with no match is refused. Prefer `characters` |
| `properties.clearButtonMode` | ClearButtonMode | `never` | When the clear (✕) button shows |
| `properties.spellCheck` | boolean | true | Spell checking. `false` also switches off autocorrection and the prediction bar above the keyboard |
| `properties.keyboardAppearance` | string | `default` | `default` (the screen's appearance), `light` or `dark`: the keyboard's colours. See [Keyboard appearance](#keyboard-appearance) |
| `properties.inputAccessory` | Component | | A component shown above the keyboard while this field has the focus. See [Input accessory](#input-accessory) |
| `properties.textInsets` | object | | `leading`, `trailing`, `top`, `bottom`: where the text starts and ends inside the field, numbers or expressions followed live. See [Text insets](#text-insets) |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility) |

## ClearButtonMode Values

| Value | Clear button shows |
|-------|--------------------|
| `never` | Never (default) |
| `whileEditing` | Only while editing |
| `unlessEditing` | Only when not editing |
| `always` | Always (when there is text) |

## KeyboardType Values

| Value | Description |
|-------|-------------|
| `default` | Standard keyboard |
| `asciiCapable` | ASCII only |
| `numbersAndPunctuation` | Numbers and punctuation |
| `URL` | URL keyboard |
| `numberPad` | Number pad |
| `phonePad` | Phone number pad |
| `namePhonePad` | Name and phone pad |
| `emailAddress` | Email keyboard |
| `decimalPad` | Decimal number pad |
| `twitter` | Twitter keyboard |
| `webSearch` | Web search keyboard |
| `asciiCapableNumberPad` | ASCII number pad |

### Which keyboard comes up

The field's keyboard is UIKit's for the same properties:

- Without `keyboardType` the letters come up, whatever `textContentType` says: an email, phone or
  one-time-code field needs its `keyboardType` too. Only `creditCardNumber` brings the number pad by itself.
- Without `autocapitalization` an empty field starts in capitals (`sentences`), with the `emailAddress` and
  `URL` keyboards as well. Set `"autocapitalization": "none"` for email addresses, links, user names and codes.
  `namePhonePad` and secure fields never capitalise.
- The number pads have no return key and no prediction bar, and are lower than the letters.
- A secure field, or one with `textContentType` `username` or `password`, offers saved passwords in the bar.

## TextContentType Values (Autofill)

| Value | Autofill |
|-------|----------|
| `name` | Full name |
| `namePrefix` | Name prefix (Mr., Dr., etc.) |
| `givenName` | First name |
| `middleName` | Middle name |
| `familyName` | Last name |
| `nameSuffix` | Name suffix (Jr., III, etc.) |
| `nickname` | Nickname |
| `jobTitle` | Job title |
| `organizationName` | Organization |
| `location` | Location |
| `fullStreetAddress` | Full street address |
| `streetAddressLine1` | Street address line 1 |
| `streetAddressLine2` | Street address line 2 |
| `addressCity` | City |
| `addressState` | State |
| `addressCityAndState` | City and state |
| `sublocality` | Sublocality |
| `countryName` | Country |
| `postalCode` | Postal code |
| `telephoneNumber` | Phone |
| `emailAddress` | Email |
| `URL` | URL |
| `creditCardNumber` | Credit card |
| `username` | Username |
| `password` | Password |
| `newPassword` | New password |
| `oneTimeCode` | OTP/verification code |

## Autocapitalization Values

| Value | Description |
|-------|-------------|
| `none` | No auto-capitalization |
| `words` | Capitalize first letter of each word |
| `sentences` | Capitalize first letter of each sentence |
| `allCharacters` | Capitalize all characters |

## ReturnKeyType Values

`default`, `go`, `google`, `join`, `next`, `route`, `search`, `send`, `yahoo`, `done`, `emergencyCall`, `continue`

iOS 26 draws the return key as a symbol: `default` a return arrow; `go`, `join` and `route` a right arrow,
`search`, `google` and `yahoo` a magnifying glass, `send` an up arrow, `done` a check mark and `emergencyCall`
a phone, all on the accent colour; `next` and `continue` a chevron on a plain key.

## Keyboard Appearance

`keyboardAppearance` sets the keyboard's colours while the field has the focus: `default` follows the screen
(light or dark), `light` and `dark` keep one look whatever the screen's (`UITextInputTraits.keyboardAppearance`).
A `dark` keyboard over a light screen is a lighter grey than the dark-mode keyboard, as on iOS.

## Input Accessory

`inputAccessory` is a component the keyboard carries above itself while this field has the focus
(`inputAccessoryView`): full width, as tall as its own layout says (`layout.height`, or its content's
height), moving in and out with the keyboard. It counts as part of the keyboard: `system.keyboard.height`,
the `keyboard` layout target and the keyboard events include it, as UIKit counts an input accessory view
in the keyboard's frame. Its actions and bindings run in the screen's scope.

```json
{
  "type": "textField",
  "id": "message",
  "content": {
    "properties": {
      "bindVariable": "message",
      "inputAccessory": {
        "type": "view",
        "id": "accessory",
        "content": {
          "style": { "backgroundColor": "#F2F2F7" },
          "layout": { "height": 44 },
          "children": [
            {
              "type": "button",
              "id": "done",
              "content": {
                "properties": { "title": "Done" },
                "layout": { "trailing": -16, "centerY": 0 },
                "actions": { "tap": { "type": "dismissKeyboard" } }
              }
            }
          ]
        }
      }
    }
  }
}
```

## Style: TextFieldStyle

| Property | Type | Description |
|----------|------|-------------|
| `text` | TextModel | Input text styling |
| `placeholder` | TextModel | Placeholder styling |
| `tintColor` | Color | Cursor/selection color |
| `padding` | EdgeInsets | Content padding |
| `material` | Material | Background |

## Triggers

| Trigger | When |
|---------|------|
| `focus` | Field gains focus |
| `blur` | Field loses focus |

### Colour while editing

The text colour at rest and while editing (any key of the style: placeholder, material) come
from two states the triggers name; the state's `style` merges over the base style. No new
property is needed.

```json
"style": { "text": { "fontSize": 17, "color": "#8E8E93" } },
"triggers": { "focus": "editing", "blur": "rest" },
"defaultStateName": "rest",
"states": {
  "rest": { "style": { "text": { "fontSize": 17, "color": "#8E8E93" } } },
  "editing": { "style": { "text": { "fontSize": 17, "color": "#1C1C1E" } } }
}
```

iOS has done this since the triggers came. The web renderer takes the `focus` state's
style while the field is edited since 0.7.27; before, it kept the look at rest. Text views
do the same.

## Actions

| Trigger | When |
|---------|------|
| `onTextChange` | Each change; `$value` holds the new text, and the `bindVariable` already holds it too (with `inputMask`, the masked text), so the actions may read or write it |
| `onSubmit` | Return on the keyboard |
| `tap` | Return on the keyboard, after `onSubmit` (not a tap on the field) |
| `onFocus` | The field gains the focus (since 0.7.27) |
| `onBlur` | The field loses the focus (since 0.7.27) |

On Return the text is written into `bindVariable` first, then `onSubmit` runs, then the
field's `tap` actions, then the keyboard closes unless one of the actions moved the focus
(`focusNext`, `focus`). `tap` on Return is kept for apps written before `onSubmit` (0.7.27);
new screens use `onSubmit`.

```json
{
  "type": "textField",
  "id": "taskTitle",
  "content": {
    "properties": {
      "placeholder": "New task",
      "bindVariable": "newTask",
      "returnKeyType": "done"
    },
    "layout": { "leading": 16, "trailing": -16, "height": 44 },
    "actions": {
      "onSubmit": [
        { "type": "appendToArray", "variableName": "tasks", "value": "{{newTask}}" },
        { "type": "updateVariable", "variableName": "newTask", "value": "" }
      ]
    }
  }
}
```

## Input rules

- `characters` is a regex character class, written bare (`"0-9A-F"`) or in brackets
  (`"[0-9A-F]"`). Each typed or pasted character outside it is left out; a paste of
  `"12-34"` into a field with `"0-9"` gives `"1234"`. An invalid class is ignored.
- `inputMask` is a digit mask, not a pattern: each `#` takes the next digit, the other
  characters are written in between, and characters that are not digits are dropped. The
  variable holds the formatted text (`"(555) 123-4567"`). Typing stops at the mask's end.
- `inputMaskPlaceholder` is as long as `inputMask`, one character for each mask position
  (`"## / ## / ####"` with `"MM / DD / YYYY"`). Once something is typed, the placeholder
  from the typed length on is drawn right after the typed text, in `style.placeholder`'s
  colour (the system placeholder colour by default) and the field's font: `03 / 1` shows
  `03 / 1D / YYYY`. It is never part of the text or the variable, and the caret and the
  delete key do not see it. With nothing typed the field's `placeholder` shows as usual
  (give it the same text to show the whole mask). In a centred or right-aligned field the
  typed text and the rest are aligned as one text: `03 / 1D / YYYY` stands centred, so the
  typed `03 / 1` starts left of where it would stand alone. It is not drawn on a secure
  field. Engines before 0.7.27 draw only the typed text.
- `inputMaskEagerLiterals: true` writes a section's separator as soon as the section is
  full: typing `0314` into `## / ## / ####` gives `03 / 14 / ` (the variable holds it too)
  and the caret stands after it. Deleting does not write it again: a delete after `03 / 14 / `
  gives `03 / 14`, the next one `03 / 1`. The first separator waits for the first digit
  (an empty field stays empty). Without it the separator is written with the next digit.
- `inputMaskActiveSectionColor` colours the section of `inputMaskPlaceholder` the next digit
  goes into: after `03 / 14 / ` the `YYYY`, after `03 / 1` the `D`; separators and later
  sections keep the placeholder colour. Apps use their tint to show where typing goes.
- `maxLength` refuses a change that would make the text longer. With `"advanceWhenFull": true`
  the next field on the screen takes the focus once the text reaches `maxLength`, as
  one-time-code boxes do. Engines before 0.7.27 moved the focus for every field with a
  `maxLength`; a code field that relied on it sets `advanceWhenFull`.
- `allowedCharacters` (older) matches its regex against the whole insertion, so a list of
  characters written as text (`"0123456789"`) matches nothing typed one by one. Use
  `characters` instead.

```json
{
  "type": "textField",
  "id": "codeBox1",
  "content": {
    "properties": {
      "bindVariable": "code1",
      "keyboardType": "numberPad",
      "textContentType": "oneTimeCode",
      "maxLength": 1,
      "characters": "0-9",
      "advanceWhenFull": true
    },
    "layout": { "width": 44, "height": 52 }
  }
}
```

## Spell check

`"spellCheck": false` is for text that is not prose: codes, names of things, tags, search
terms. The field shows no spelling marks, does not autocorrect and the keyboard has no
prediction bar (iOS: `spellCheckingType`, `autocorrectionType` and `inlinePredictionType`
off; web: `spellcheck`, `autocorrect` and `autocomplete` off). `"autocorrection": false` alone
also leaves out the prediction bar (iOS 26.5: `autocorrectionType` `.no` with spell checking on
shows the keyboard without it, 308 points high on a 390 point wide phone instead of 335); spelling
marks stay.

## Text insets

`textInsets` sets where the text starts and ends inside the field. Each edge given wins over
`style.padding` for that edge (12 points leading and trailing by default); an expression
follows its variables while the field is on screen. Use it when something is laid over the
field, such as a chip at its leading end or a button at its trailing end, so the text stops
before it and scrolls under nothing.

While the field is being edited, its text keeps the caret in sight when the text rect
narrows (an inset that grows as a badge appears at the trailing end) or the text is set from
outside: with the caret at the end, the end of the text shows and its start scrolls out, as
UITextField does (web since 0.7.27). A field not being edited shows the start.

A tap puts the caret where iOS does: not between two letters of a word but at the word's nearer
end, and after the space that follows a word when the tap lands within about 2 points of that
word's end (web since 0.7.27; in a text view the word's end only).

```json
{
  "type": "view",
  "id": "tagRow",
  "content": {
    "layout": { "leading": 16, "trailing": -16, "height": 44 },
    "children": [
      {
        "type": "textField",
        "id": "tagField",
        "content": {
          "properties": {
            "placeholder": "Add a tag",
            "bindVariable": "tagText",
            "spellCheck": false,
            "textInsets": { "leading": 12, "trailing": "{{tagText == '' ? 12 : 44}}" }
          },
          "style": {
            "material": [ { "fill": { "solid": "#F2F2F7" } }, { "corner": { "radius": 10 } } ]
          },
          "layout": { "top": 0, "bottom": 0, "leading": 0, "trailing": 0 }
        }
      },
      {
        "type": "button",
        "id": "addTag",
        "content": {
          "properties": { "text": "Add", "isHidden": "{{tagText == ''}}" },
          "layout": {
            "trailing": -4, "width": 36, "height": 36,
            "constraints": [ { "type": "centerY", "target": "superview" } ]
          }
        }
      }
    ]
  }
}
```

## Focus and menus

A system menu leaves the focus where it is: the field that has the focus keeps it, and the
keyboard stays up, while a picker's menu or a [context menu](../context-menu.md) opens, is open and
closes. Choosing an item does not move it either; an action of the item can (`focus`, `dismissKeyboard`).
The tap that opens a menu does not count as a tap that closes the keyboard (`dismissKeyboardOnTap`).
Before 0.7.27, iOS closed the keyboard when a menu opened and opened it again on the next tap in a field,
and the layout jumped twice.

## Disabled while focused

`isEnabled` takes a boolean or an expression and follows it. When it turns false on the
field that has the focus, the field keeps the focus, the keyboard and its blinking caret, and
refuses every change; it takes the disabled look once it loses the focus. Before 0.7.27, iOS closed the keyboard.

## Disabled look

A field whose `isEnabled` is false shows its state named `disabled`, when it has one (since 0.7.27), as a
button's states give it its disabled look: its `style` (text colour, material, placeholder) merges over the base
style. A focused field takes it once it loses the focus. Enabled again, the field goes back to the state it had.
Text views do the same.

```json
{
  "type": "textField",
  "id": "promoCode",
  "content": {
    "properties": { "placeholder": "Code", "bindVariable": "promoCode", "isEnabled": "{{!codeApplied}}" },
    "style": { "text": { "fontSize": 17, "color": "#1C1C1E" } },
    "states": {
      "disabled": { "style": { "text": { "fontSize": 17, "color": "#8E8E93" } } }
    },
    "layout": { "leading": 16, "trailing": -16, "height": 44 }
  }
}
```

## Example

<!-- @dsl-skip: component example with complex style -->
```json
{
  "type": "textField",
  "id": "emailField",
  "content": {
    "properties": {
      "placeholder": "Email address",
      "bindVariable": "email",
      "keyboardType": "emailAddress",
      "textContentType": "emailAddress",
      "returnKeyType": "next",
      "autocapitalization": "none",
      "autocorrection": false
    },
    "style": {
      "material": [
        { "fill": { "solid": "#F5F5F5" } },
        { "corner": { "radius": 8 } }
      ],
      "text": { "fontSize": 16, "color": "#333333" },
      "placeholder": { "fontSize": 16, "color": "#999999" },
      "padding": { "left": 12, "right": 12 }
    },
    "layout": {
      "leading": 20,
      "trailing": 20,
      "height": 50
    },
    "triggers": {
      "focus": "focused",
      "blur": "normal"
    },
    "states": {
      "normal": {
        "style": { "material": [{ "outline": { "lineWidth": 0 } }] }
      },
      "focused": {
        "style": { "material": [{ "outline": { "lineWidth": 2, "fill": { "solid": "#007AFF" } } }] }
      }
    }
  }
}
```
