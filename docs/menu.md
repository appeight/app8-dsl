# Menu

A tap on a component can open a **menu** anchored to it, instead of running a
list of actions: the list of choices opens at the control that was tapped. This is the native pull-down menu (`UIButton.menu` on
iOS, `DropdownMenu` on Android). It is set with `content.menu` on a `button`,
`view`, `stackView` or `image`, including a collection cell's root view.

Use it when one control offers a few choices (add a photo from the camera or the
library, share or delete, sort orders). For a long-press preview with actions,
use [`contextMenu`](context-menu.md).

```json
{
  "type": "button",
  "id": "addPhoto",
  "content": {
    "properties": { "text": "Add photo" },
    "menu": {
      "items": [
        { "id": "camera", "title": "Take Photo", "icon": "camera",
          "actions": [ { "type": "capturePhoto", "source": "camera", "onSuccess": { "type": "updateVariable", "variableName": "photo", "value": "{{photo.ref}}" } } ] },
        { "id": "library", "title": "Choose from Library", "icon": "photo.on.rectangle",
          "actions": [ { "type": "capturePhoto", "source": "library", "onSuccess": { "type": "updateVariable", "variableName": "photo", "value": "{{photo.ref}}" } } ] },
        { "id": "remove", "title": "Remove Photo", "icon": "trash", "destructive": true,
          "hidden": "{{photo == null}}",
          "actions": [ { "type": "updateVariable", "variableName": "photo", "value": null } ] }
      ]
    }
  }
}
```

A `capturePhoto` with `source: "cameraOrLibrary"` in a tap's actions builds this
menu by itself ([anchored chooser](photos.md#the-chooser)), so the two first items
above need no menu of their own.

## Menu

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `title` | string/expression | No | A small header above the items |
| `items` | MenuItem[] | Yes | Choices, top to bottom. When every item is hidden, a tap does nothing |
| `isEnabled` | [boolean](variables.md#boolean-coercion)/expression | No | Default `true`. `false` turns the menu off: a tap runs the component's `tap` actions again (and a `cameraOrLibrary` capture in them gets its [anchored chooser](photos.md#the-chooser)) |

### MenuItem

The same fields as a [context menu item](context-menu.md#contextmenuitem):

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | string | No | Stable id. Default: the item's index |
| `title` | string/expression | Yes | Item title |
| `subtitle` | string/expression | No | Second line (iOS and the web renderer's iOS mode: smaller secondary text; Android: a second, smaller line under the title in the same row) |
| `icon` | string/expression | No | SF Symbol name (Android: SF → Material table) |
| `destructive` | boolean | No | Red style |
| `isEnabled` | [boolean](variables.md#boolean-coercion)/expression | No | Default `true` |
| `hidden` | [boolean](variables.md#boolean-coercion)/expression | No | Default `false` |
| `actions` | Action[] | Yes | Run after the menu closes, in the component's scope. An action started here that presents something (a camera, a sheet, a screen) starts when the menu has closed |

Choosing nothing (a tap outside, the back gesture, Escape) closes the menu and runs
nothing.

### Rules

- **Replaces `tap`.** A component with an enabled `menu` opens it on tap. Its
  `tap` actions do not run; when both are set the engine logs `menu.tapIgnored`
  once. `tap` analytics still fire.
- **With `contextMenu`.** Both can be set: the tap opens `menu`, the long press
  opens `contextMenu`.
- **Scope.** Titles, `hidden` and `isEnabled` are evaluated each time the menu
  opens, in the scope of the component (in a collection cell: `item`,
  `item.$index`).
- **Disabled buttons.** A `button` with `isEnabled` false opens no menu.
- **Collection cells.** A `menu` on a cell's root view takes the cell's tap: the
  collection's `onItemTap` does not run for that tap.
- **All items hidden.** The tap opens nothing and runs nothing; `tap` analytics
  still fire.
- **Closing.** Item actions start once the menu is closing. iOS and the web renderer
  start them when the close animation ends (iOS waits at most 1 s; an unchosen
  anchored chooser's `onCancel` runs 0.35 s after that); Android starts them as it begins
  (Material 3 does not report its end), which is safe for a camera, picker or
  navigation the action opens.

## Platform behavior

| Platform | Native |
|----------|--------|
| iOS | `button`: `UIButton.menu` with `showsMenuAsPrimaryAction = true`. On iOS 26 the button morphs into its menu. Other components, and a button that also has a `contextMenu`: a clear `UIControl` behind the content whose menu the tap presents (`performPrimaryAction()`); the menu opens next to the component, without the morph. Items are `UIAction`s (`.destructive`, `.disabled`, `subtitle`) in one `UIMenu` whose title is `title`. The items are built when it opens, so expressions are current |
| Android | A Material 3 `DropdownMenu` anchored to the component: below it when it fits, above it otherwise, aligned to its start edge. Items are `DropdownMenuItem`s with a leading icon; destructive items use the error color; `title` is a non-clickable header row |
| Web | iOS mode: a popover anchored to the element with the iOS menu look (blurred light material, 13 pt corners, rows with trailing symbols, scale-in from the element). Android mode: the M3 menu (surface container, 4 dp corners, leading icons). Escape or a click outside closes it |

## Accessibility

iOS: a plain button is the system's own menu button; other components get the button
trait (UIKit has no public pop-up trait). Android: the component gets an `onClickLabel` ("Show menu") and the
dropdown is a popup that TalkBack reads item by item.

## Versioning

`menu` arrives with release train **0.7.21** on iOS, Android and the web renderer.
Older engines ignore the unknown `content.menu` key and run the component's `tap`
actions, so keep a `tap` that does something useful (for example a `capturePhoto`
with `cameraOrLibrary`, which falls back to the old chooser) when the bundle runs on
older hosts.
