# Context Menu

A long press on a component opens a **context menu**: a preview of the content
and a list of actions. This is the native "peek" pattern on iOS. It is set with
`content.contextMenu` on a `view`, `stackView`, `image` or `button`, including a
collection cell's root view.

```json
{
  "type": "view",
  "id": "productCard",
  "content": {
    "contextMenu": {
      "preview": { "component": { "templateId": "ProductQuickView" }, "width": 340 },
      "items": [
        { "id": "add", "title": "Add to bag", "icon": "bag", "actions": [ { "type": "incrementArrayItem", "variableName": "cart", "matchBy": "key", "value": { "key": "{{item.handle}}", "title": "{{item.title}}" } } ] },
        { "id": "wish", "title": "{{wishlist.includes(item.handle) ? 'Remove from wishlist' : 'Add to wishlist'}}", "icon": "{{wishlist.includes(item.handle) ? 'heart.fill' : 'heart'}}", "actions": [ { "type": "toggleArrayValue", "variableName": "wishlist", "value": "{{item.handle}}" } ] },
        { "id": "view", "title": "View product", "icon": "arrow.up.right", "actions": [ { "type": "navigation", "nextScreen": "product", "params": { "product": "{{item}}" } } ] }
      ],
      "onPreviewTap": [ { "type": "navigation", "nextScreen": "product", "params": { "product": "{{item}}" } } ]
    }
  }
}
```

## ContextMenu

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `preview` | ContextMenuPreview | No | The content shown above the menu. Omit it, or give it no `component`, to lift the component itself |
| `items` | ContextMenuItem[] | No | Menu actions, top to bottom, and `{ "type": "divider" }` entries between groups. Empty or missing: preview only |
| `onPreviewTap` | Action[] | No | Runs when the preview is tapped (iOS commit). Usually a navigation to the full screen. Since 0.7.11 it runs as the preview starts to expand, and a navigation it starts skips its own transition: the expanding preview is the transition, and it dissolves straight into the new screen (as Mail and Photos open a previewed item). Before 0.7.11 the navigation ran after the expansion ended, with its own transition |
| `isEnabled` | [boolean](variables.md#boolean-coercion)/expression | No | Default `true`. `false` turns the long press off |
| `trigger` | string | No | `"longPress"` (default) or `"tap"`: a tap opens the items as the system's button menu, with no preview ([Menu on tap](#menu-on-tap)). Since 0.7.27 |

The menu replaces a `longPress` action on the same component. If both are set,
`contextMenu` wins and the engine logs `contextMenu.longPressIgnored`.

### ContextMenuPreview

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `component` | Component | No | Any component (inline or `templateId`). Laid out as its own root. Without it the component itself lifts, on the platter `insets` and `material` describe |
| `width` | number | No | Preview width. Default: screen width − 32 |
| `height` | number | No | Preview height. Default: the component's fitting height at `width` (its content's own height: no stretched gaps), at most 70% of the screen height |
| `insets` | number | No | Without `component`: the platter around the lifted component reaches this many points beyond it on every side. Since 0.7.27 |
| `material` | Material / color | No | Without `component`: the platter's fill, a colour or a material whose first `fill` colour counts (iOS fills the platter with one colour). Default: the system's. Since 0.7.27 |
| `corner` | number | No | Short name of `cornerRadius`; wins when both are set. Since 0.7.27 |
| `cornerRadius` | number | No | Corner radius of the preview. Default: the platform's (iOS about 13 pt). Set `0` for a square brand. iOS applies it to the lift and the dismissal; the expanded platter keeps the system corners. Since 0.7.11; earlier engines draw the platform corners |

The preview is **not interactive**: it can show any content, but taps inside it
only run `onPreviewTap`. Put controls (add to bag, wishlist) in `items`.

### The component on a platter

A card that should lift on a white platter a little larger than itself, with the
system's lift, blur and menu position:

```json
{
  "type": "view",
  "id": "noteCard",
  "content": {
    "contextMenu": {
      "preview": { "insets": 12, "corner": 24, "material": [ { "type": "fill", "content": { "solid": "#FFFFFF" } } ] },
      "items": [
        { "id": "share", "title": "Share", "icon": "square.and.arrow.up", "actions": [] },
        { "type": "divider" },
        { "id": "remove", "title": "Remove", "icon": "trash", "destructive": true, "actions": [] }
      ]
    }
  }
}
```

- iOS draws the platter as the targeted preview's `visiblePath` (the component's
  bounds grown by `insets`, rounded by `corner`) and `backgroundColor`; the lift, the
  menu's place and the dismissal stay the system's.
- With a `component`, `insets` and `material` are ignored: the preview draws its own content.
- Engines before 0.7.27 need a `component` in `preview`: without one they drop the whole
  menu. Gate the app on 0.7.27.

### Dividers

`{ "type": "divider" }` in `items` starts a new group: iOS draws the menu's section
line (inline `UIMenu` sections), Android a divider between the sheet's rows. A divider
at either end, next to another divider or next to only hidden items is left out.
Engines before 0.7.27 skip divider entries (no `id`), so the groups run together.

### ContextMenuItem

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | string | Yes | Stable id |
| `title` | string/expression | Yes | Item title |
| `subtitle` | string/expression | No | Second line |
| `icon` | string/expression | No | SF Symbol name (Android: SF → Material table) |
| `destructive` | boolean | No | Red style |
| `isEnabled` | [boolean](variables.md#boolean-coercion)/expression | No | Default `true` |
| `hidden` | [boolean](variables.md#boolean-coercion)/expression | No | Default `false` |
| `selected` | [boolean](variables.md#boolean-coercion)/expression | No | Default `false`. The row carries the checkmark (the current sort, filter or choice). Since 0.7.27 |
| `actions` | Action[] | Yes | Run after the menu closes. A navigation here keeps its own transition (a zoom from the source element runs once the preview has shrunk back onto it), as the system "Open" item does |
| `runsImmediately` | boolean | No | Default `false`. `true` runs `actions` as the menu starts to close, as a plain `UIAction` handler does, instead of once it has closed: a popup or sheet the item presents comes up while the menu and the dim fade (about 0.2 s sooner). Leave it off for a zoom from the source element, which should grow from the card at rest. A system sheet (`sheet`, `pageSheet` or `formSheet` without a `transition`) presented this way still waits for the menu: it starts once the menu's dismissal is done, about 0.125 s after the pick, as UIKit holds the presentation; a custom popup or sheet starts at once. Since 0.7.27 |

### Menu on tap

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier
> engines open the menu on a long press only.

`"trigger": "tap"` opens the same items with a tap, as the system's button
menu: iOS draws the pull-down menu that grows out of the component
(`UIButton.showsMenuAsPrimaryAction`), Android the dropdown menu, the web
renderer the same as iOS. On iOS and the web the menu opens as the finger goes
down, not on the lift, and a finger slid onto an item and lifted there picks it
(the web since 0.7.27). There is no preview and no lift; `preview` and
`onPreviewTap` are ignored. The tap replaces a `tap` action on the component.
Item actions run as the menu closes.

The platter opens from the component's own frame, whatever it draws: its
trailing (or leading) edge on the component's, its top on the component's top,
or its bottom on the component's bottom when it opens upward (App8 iOS 26.5
lays a clear button over the whole component and UIKit places the menu on that
button's frame: a 45 pt capsule at 329,57 on a 390 x 844 iPhone gets the 250 pt
platter at 124,57). To match an app whose menu sits a few points outside the
glass or icon it draws, give the component that app's button frame, not its
look's. On a button-sized glass capsule (a view with glass material, both sides
up to 64 pt, or a component inside one) nothing of the capsule is drawn while
the menu is open; it comes back as the menu closes into it, as for a
[picker](components/picker.md#while-the-menu-is-open). Android keeps the
anchor shown. The web renderer since 0.7.27; iOS draws it so itself.

```json
{
  "type": "button",
  "id": "sortButton",
  "content": {
    "properties": { "text": "Sort" },
    "contextMenu": {
      "trigger": "tap",
      "items": [
        { "id": "name", "title": "Name", "selected": "{{sort == 'name'}}", "actions": [ { "type": "updateVariable", "variableName": "sort", "value": "name" } ] },
        { "id": "date", "title": "Date", "selected": "{{sort == 'date'}}", "actions": [ { "type": "updateVariable", "variableName": "sort", "value": "date" } ] }
      ]
    }
  }
}
```

### Scope

The preview, item titles and actions are evaluated in the scope of the component
that owns the menu. In a collection cell that includes `item` and `item.$index`.
Item titles are evaluated when the menu opens.

## Platform behavior

| Platform | Native |
|----------|--------|
| iOS | `UIContextMenuInteraction` on the component's view. `previewProvider` returns a view controller that renders `preview.component` with `preferredContentSize` = width × height. Items become `UIAction`s in one `UIMenu`. `willPerformPreviewActionForMenuWith` runs `onPreviewTap` in `animator.addAnimations` with `preferredCommitStyle = .pop`, its navigation without a transition of its own, so the expanding preview dissolves into the new screen (since 0.7.11; before, in `addCompletion`). The screen a preview tap pushes is built while the menu is open (when the press begins), laid out at the window size so its images load, and pushed synchronously in the commit: no frame of the old screen and no empty images between the preview and the new screen. Item actions run when the menu's dismissal ends (`willEndFor` animator completion), so a zoom an item starts grows out of the card at rest instead of over the shrinking preview. `preview.cornerRadius` sets the `UIPreviewParameters.visiblePath` of the lift and the dismissal and the preview's own corners; the expanded platter keeps the system's corners (iOS 26 draws it from a portal of the preview, with no public corner setting). The lift, blur and haptic are the system ones |
| Android | Long press with `HapticFeedbackType.LongPress` opens a Material 3 `ModalBottomSheet`: the preview component on top (interactive taps run `onPreviewTap`), then each item as a list row (leading icon, title, optional subtitle). Choosing a row closes the sheet and runs its actions. Android has no peek-and-pop pattern; a quick-view sheet is the platform convention |
| Web | iOS: the screen blurs and dims, the preview scales in above a glass menu. Android: the bottom sheet |

## Accessibility

iOS adds the menu to the element's accessibility custom actions. Android adds
an `onLongClickLabel` ("Show actions") and exposes each item as a custom
accessibility action.
