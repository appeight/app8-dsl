# Platforms

The App8 DSL renders natively on iOS (UIKit, `app8-ios-sdk`) and Android
(Jetpack Compose, `app8-android-sdk`). One JSON app runs on both. This page
lists what differs between the platforms and how an app says so.

## Principle: app content identical, system chrome native

Everything an app designs itself renders the same on both platforms: views,
labels, images, shapes, materials, colors, fonts, corner radii, layout and
animations. Parts that belong to the operating system follow that system's
conventions, so the app feels at home on each:

| Concern | iOS | Android |
|---|---|---|
| Navigation bar | `UINavigationBar`, large titles, chevron back button | Material 3 top app bar (64dp; `navigationBar.topAppBar` picks `small`, `centerAligned`, `medium` or `large`), arrow back button. Transparent at rest, `surfaceContainer` once content scrolls under it (no blur, no shadow). Over a hero (`topEdgeEffect: hidden`): icons on legibility circles until the hero scrolls away; with any other `topEdgeEffect` over a hero drawn under the bar, the same circles while the bar is at rest. A root screen (first screen of a tab, flow or modal) whose bar has no title, `titleView`, items or search draws no bar, only the status bar inset. Icon buttons carry TalkBack labels (back arrow "Navigate up"; items their `label`, else a name from the symbol) |
| Navigation bar search (`navigationBar.search`) | `UISearchController` (iOS 26 integrated field) | Material 3 app bar with search (56dp field, 4dp above and below, `surfaceContainer` once content scrolls under it; with `hidesWhenScrolling: true` it hides on scroll down and returns on scroll up); own row for `stacked`; expanding action for `integratedButton` |
| Screen transitions (`transition`) | Custom `UIViewControllerAnimatedTransitioning` | Authored transitions on Navigation 3; `system` is Material shared axis X (450ms). The incoming screen is loaded before the transition starts, so it never fades in from blank. Predictive back scrubs the authored pop, or previews `system` the Material way (90% scale, drift, rounded corners) |
| Back navigation | Edge swipe | System back gesture with predictive back preview |
| Bottom bar (`bottomBar`, `style.background: "system"`) | iOS 26: no fill, system bottom scroll-edge effect (`soft` / `hard`); iOS 18 to 25: toolbar appearance (blur and hairline while content is under it) | Material 3 bottom app bar surface: transparent at rest, `surfaceContainer` once content scrolls under it |
| Tab bar (`tabBarScreen`) | `UITabBar` (floating glass capsule on iOS 26) | Material 3 Expressive short navigation bar (64dp; icon beside label from 600dp wide) |
| Tab switch | Instant | Material fade through (300ms). Both keep each tab's screens and state, so a revisit is not rebuilt |
| Full-screen cover dismiss (`fullScreen` without a custom transition) | Slides down | Slides down and fades (250ms) |
| Press feedback (`button`) | Highlight and dim | Ripple |
| Press feedback (tappable views, collection cells) | None unless the component defines a `touchDown` state | Bounded ripple clipped to the view's corners. A `touchDown` state replaces it (brand looks render the same on both platforms); one that changes only `alpha` keeps the ripple too |
| Scroll edges | Rubber band and bounce | Stretch overscroll |
| Scroll indicators | Thin overlay bars that fade. Vertical lists and scroll views show one by default; horizontal collections and horizontal sections only with `showsScrollIndicator: true` | None |
| `system` font | SF Pro | Roboto (Google Sans on Pixel when available) |
| `corner.curve: continuous` | Continuous (squircle) corners | Continuous corners, drawn as a path |
| Sheets (`presentation: sheet`) | `UISheetPresentationController` | Material 3 modal bottom sheet: `surfaceContainerLow`, the large detent starts at the status bar (no 10pt gap, nothing scales behind it) |
| Alerts (`showAlert`) | `UIAlertController` | Material 3 `AlertDialog` |
| Haptics (`haptic`) | `UIFeedbackGenerator` | `HapticFeedbackConstants` |
| `openURL` in sheet | `SFSafariViewController` | Custom Tabs |
| Safe area | Status bar, Dynamic Island, home indicator | Status bar, display cutout, gesture or 3-button navigation bar |

## Platform floors

| Platform | Minimum |
|---|---|
| iOS | 18.0 |
| Android | 12 (API 31) |

The Android floor gives every renderer real background blur (`RenderEffect`),
display corner and cutout geometry, stretch overscroll and dynamic color.
On an older device the Android SDK does not start: `App8.instance(...)` throws
`App8Error.UnsupportedPlatform`, and the host shows its own native fallback.

An app can raise its own floor in `app.json`:

```json
{
  "app": { "name": "Shop" },
  "platforms": {
    "ios": { "minVersion": "18.0" },
    "android": { "minSdk": 33 }
  }
}
```

Floors only go up. Below the app's floor the SDK reports
`App8Error.UnsupportedPlatform` the same way.

## Per-node platform overrides

Any component node may carry an `ios` or `android` object. On that platform
the object is merged over the node before decoding (objects merge key by key,
arrays and scalars replace). On the other platform it is ignored.

```json
{
  "type": "icon",
  "content": {
    "properties": { "type": "symbol", "name": "heart.fill" },
    "android": { "properties": { "name": "favorite" } }
  }
}
```

A screen takes overrides the same way, in `content.android` / `content.ios`
(or on the screen node). They are merged before the screen is read, so they can
change the `navigationBar`, for example to put a sheet's close button where each
platform has it:

```json
{
  "type": "screen",
  "content": {
    "navigationBar": {
      "leftAction": { "label": "Clear", "action": { "type": "updateVariable", "variableName": "f", "value": "" } },
      "rightAction": { "icon": "xmark", "action": { "type": "dismiss" } }
    },
    "android": {
      "navigationBar": {
        "leftAction": { "icon": "xmark", "label": null, "action": { "type": "dismiss" } },
        "rightAction": { "label": "Clear", "icon": null, "action": { "type": "updateVariable", "variableName": "f", "value": "" } }
      }
    }
  }
}
```

A `null` in an override removes the key. The web renderer applies screen
overrides since 0.7.9 (it used the iOS `navigationBar` in Android mode before);
Android always did, and iOS does since 0.7.9.

A node can also exist on one platform only:

```json
{ "type": "view", "platforms": ["android"], "content": { } }
```

Overrides are meant for platform conventions, not for designing two apps.
Prefer one definition.

## Icons

SF Symbols are licensed for Apple platforms only, so the Android SDK never
draws them. An `icon` with `type: "symbol"` resolves on Android in this order:

1. The node's `android` override (`properties.name` as a Material Symbols name).
2. The SDK's built-in table from SF Symbol names to Material Symbols names
   (`symbols/sf-to-material.json` in this repo).
3. Nothing: the icon renders empty and the SDK reports a diagnostics warning
   `icon.unmapped`.

The Android SDK bundles only the Material Symbols it maps, plus a short allowlist
(`engine/extra-icons.txt` in app8-android-sdk: engine chrome and common names such
as `more_vert`, `expand_more`, `menu`), not the full font. An `android` override that
names a Material Symbol outside that set renders empty and reports
`icon.unavailable`; add the name to `extra-icons.txt` and regenerate the font with
`scripts/subset-icons.py` to ship it.

## Image formats

PNG, JPEG, WebP and GIF work everywhere. AVIF decodes on iOS 16+ and on
Android 14+ only: Android 12 and 13 cannot decode it, and the image stays
empty with an `image` diagnostics warning. Ship PNG, JPEG or WebP for apps
that support the Android floor.

## Feature matrix

`✓` supported, `—` not on this platform, `planned` designed but not built yet.
A new DSL feature lands only when both columns are filled (see
[versioning](../VERSIONING.md)).

| Feature | iOS | Android | Notes |
|---|---|---|---|
| `view`, `label`, `image`, `icon`, `button`, `shape` | ✓ | planned | |
| `stackView`, `scrollView`, `collection`, `pageControl` | ✓ | planned | |
| `pageControl` `style` (`automatic`, `light`, `dark`) | ✓ | ✓ | Light or dark capsule and dots; `automatic` follows the screen's appearance. iOS and the web renderer blur the capsule, Android draws it a little more opaque. See [page-control.md](components/page-control.md#light-and-dark). Since 0.7.16 |
| `textField`, `textView` | ✓ | ✓ | Look from DSL styles on both. Android: `BasicTextField`, IME `keyboardType`/`returnKeyType`, `textContentType` → autofill hints, `focus`/`blur` triggers, Material selection handles. See [Input controls](#input-controls) |
| `toggle`, `slider` | ✓ | ✓ | Android: Material 3 `Switch` / `Slider` tinted by the DSL colors, laid out at the iOS size (51×31, 31pt tall) |
| `picker` | ✓ | ✓ | `menu`: pop-up button + Material 3 exposed dropdown menu; `segmented`: Material 3 segmented buttons |
| `datePicker` | ✓ | ✓ | `compact`: pills opening the Material 3 date / time picker dialogs; `inline`: Material 3 `DatePicker`; `wheels`: snapping wheel columns |
| `activityIndicator` | ✓ | ✓ | Android: Material 3 `CircularProgressIndicator` at the iOS sizes (20pt, 37pt `large`), gray by default |
| `shimmer` | ✓ | ✓ | Same sweep on both: 0 → 30% → 0% white band, linear, `duration` (1.5s). Web drew no sweep on the `shimmer` component before 0.7.27 |
| `video` | ✓ | ✓ | Android: Media3 ExoPlayer; same events, marks, posters and end behaviors |
| `native` (host module, props, events → actions with `event`, `native.<module>.<event>` on the bus, `fallback`) | ✓ | ✓ | Android: `App8Config(nativeComponents = …)` with `App8NativeComponent`. Web renderer: `registerNativeComponent` |
| `native` visibility (iOS `isVisible` / `onVisibilityChange`, Android `isVisible`, `appear` / `disappear` actions) | ✓ | ✓ | Visible only on the topmost presented screen of the selected tab, in the foreground, on screen and not hidden; `true` after the appear transition, `false` when a disappear transition starts. Web renderer: `visible` (`live` deprecated). DSL 0.6.3 |
| `bottomBar` (`component`, `insets`, `style.background`, `edgeEffect`, `hidden`) | ✓ | ✓ | Height added to the bottom safe area; above the tab bar when one is shown; `hidden` animates 0.33 s cubic ease-out. Web renderer: iOS edge blur / M3 surface per mode. DSL 0.6.3 |
| `focus`, `focusNext`, `focusPrevious`, `dismissKeyboard` actions | ✓ | ✓ | |
| `keyboard` layout target | ✓ | ✓ | Android tracks the IME insets |
| `tableView` | ✓ | planned | Rendered as a lazy list with grouped sections |
| `map` | ✓ | ✓ | iOS: MapKit. Android: a pluggable `App8MapProvider`; the optional `engine-maps` module draws Google Maps (host supplies the API key). Without a provider: a static tile with pins and a `map.provider.missing` warning |
| `navigationBar.search` | ✓ | ✓ | `bindVariable` written on every edit, `onSubmit` on the search key. Android: `hidesWhenScrolling: true` hides the search app bar on scroll (enterAlways); a stacked search row does not hide yet |
| Screen transitions: presets, custom keyframes, `raise`, `reverse`, registry, screen/app defaults | ✓ | ✓ | Android: per-entry keyframes on Navigation 3; `system` keeps the platform animation; predictive back seeks the pop animation |
| Shared-element transitions (`shared`, element `key`, `morph`, `stagger`) | ✓ | ✓ | Android: `SharedTransitionLayout` `sharedBounds` (`frameFade`) / `sharedElement` (`frame`) |
| Custom modals (`mode: modal`): `dimming`, `interactive`, sized `presentation` (`popup`, `sheet`) | ✓ | ✓ | Android: drag tracks 1:1, edge sheets stretch, system back scrubs the dismissal. The presenting screen's `from` keyframes do not animate under a modal yet |
| `hidesTabBar` | ✓ | ✓ | |
| Tab `badgeColor`, `badgeTextColor` | ✓ | ✓ | iOS `UITabBarItem.badgeColor`; Android `Badge` colors |
| `picker` menu look (`style.label`, `indicator`), `bindKey` | ✓ | ✓ | iOS plain `UIButton` pull-down with `UIMenu`; Android text + icon anchoring `DropdownMenu` |
| `contextMenu` (preview, items, `onPreviewTap`) | ✓ | ✓ | iOS `UIContextMenuInteraction`; Android long press opens a quick-view `ModalBottomSheet` |
| `scrollView` zoom (`minimumZoomScale`, `maximumZoomScale`, `doubleTapZoom`) | ✓ | ✓ | Android: telephoto `zoomable` |
| `scrollView` `stretchesTopChild` | ✓ | ✓ | The hero (first child, descending into containers) grows by the pull; only its background scales, its other children keep their constraints (0.7.14; 0.7.11 scaled the whole hero) |
| `collection` `stretchesTopChild` (0.7.27) | planned | planned | See [collections.md](collections.md#stretchy-top). Web: done (the topmost cell's hero, as on a scroll view). iOS: the same stretch on the first cell (`UICollectionView` top overscroll), reusing CScrollViewView's hero code |
| `scrollView` `contentInsetAdjustment: bottom` | ✓ | ✓ | Only the bottom edge follows the safe area (0.7.11) |
| `tabBarScreen` engine-drawn bar (`shape`, `cornerRadius`, `badgePlacement`, exact `height`) | ✓ | ✓ | Non-glass background: floating (inset, any corners) or edge stripe (0.7.11) |
| `contextMenu.preview.cornerRadius` | ✓ | ✓ | iOS `UIPreviewParameters.visiblePath`; Android sheet preview clip (0.7.11) |
| `zoom` transition with `sourceKey` | ✓ | ✓ | iOS 18 `preferredTransition = .zoom`; Android `sharedBounds` + predictive back |
| Persisted app variables (`persist`) | ✓ | ✓ | iOS `UserDefaults`; Android DataStore |
| Object key access in expressions (`map[key]`) | ✓ | ✓ | |
| `scrollView` `pagingEnabled`, `autoScroll` | ✓ | ✓ | Android: page-snapping fling; marquee drawn as a second copy after `loopGap`. Web renderer: `autoScroll` since 0.7.27 |
| Focused input scrolls above the keyboard | ✓ | ✓ | 20pt gap; Android also extends scroll content by the covered part (hosts use `adjustResize`) |
| Streaming (`streamScreen`, `streamDatasource`, `streamStyles`) | ✓ | ✓ | Datasource updates recompose only readers; screen updates keep variable state |
| `layout.conflict` diagnostics (broken required constraint) | ✓ | ✓ | Names the views the broken constraint relates |
| Layout constraints, priorities, hugging, compression | ✓ | planned | Android solves the same constraints with a Cassowary solver |
| `button` system styles `glass`, `prominentGlass` | ✓ | planned | Android draws glass with blur + tint |
| `material.visualEffect` blur | ✓ | planned | |
| Sheet `detents` `medium`, `large`, number, `NN%` | ✓ | planned | Android bottom sheet anchors |
| Sheet detent `content` (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#sheet-as-tall-as-its-content). iOS: a custom detent measured like a popup with `height: "content"`, invalidated on each layout. Web renderer: the first detent in points or the content opens at its height (numbers opened full height before). Earlier engines open such a sheet large |
| Modal over a modal (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#modal-over-a-modal). Earlier iOS engines do not open a modal from a modal |
| Transition `parts`, part `distance`, `reverse.animation`, `interactive.transition`, `interactive.region` (0.7.27) | planned | planned | See [transitions.md](transitions.md#composite-parts). Web renderer: done (with the composite's matched-element morph, which it did not draw before, and the reverse keyframes). iOS: SharedElementTransitionAnimator schedules ElementFallback per `parts`; the pop animator takes `reverse.animation`; the interactive driver swaps in the swipe transition's animator, starts from a full-width pan for `full`, and cancels on a flick back |
| Morph `fly` (0.7.27) | planned | planned | See [transitions.md](transitions.md#morph-fallback-stagger-per-element-timing). Web renderer: done. iOS: SharedElementTransitionAnimator snapshots the source, translates the snapshot centre to centre with no scale, keeps the destination hidden and unhides it (removing the snapshot) in the completion: no alpha animation |
| Composite `parts.order`, morph `move` with `scale` (0.7.27) | planned | planned | See [transitions.md](transitions.md#composite-parts). Web renderer: done (order by the parts' measured centres). iOS: SharedElementTransitionAnimator sorts each fallback group by its frames' midY before the delays; `move` = CGAffineTransform(scale) translated centre to centre on the real destination, the source snapshot to the destination's centre at `scale` |
| Flow transitions: flow `transition`, `completeFlow.transition`, `flow` action `transition`; history `replace` animates from the replaced step (0.7.27) | planned | planned | See [navigation.md](navigation.md#flow-transitions), [flows.md](flows.md). Web renderer: done. iOS: App8RootViewController.transitionToFlow runs the transition's animator with the old flow's top as `from` instead of the 0.3 s cross-dissolve; the flow step replace uses setViewControllers(animated: true) so the animator gets the replaced controller as `from` |
| Push inside a popup with `height: "content"` (0.7.27) | planned | planned | Web renderer: the card follows the top screen's height. iOS: the card's preferredContentSize from the top screen of its navigation stack |
| `webView` component (0.7.27) | ✓ (0.7.27) | planned | See [components/web-view.md](components/web-view.md). iOS: `WKWebView`, own data store, no bridge. Web renderer: an `iframe`; `onNavigate` only for the address the view opens; a site that forbids framing shows a card with a link where the host checks it. Earlier engines draw nothing |
| `system.region`, `regionName()`, `regionFlag()` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#system-values). Web renderer: the region of the browser's language. Earlier engines: an expression with them fails and shows its raw text |
| `system.keyboard` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#system-values). Web renderer: the visual viewport; the dev simulator draws the iOS keyboard with `&keyboard=1` (`&region=GB` for a region's keys). Earlier engines: undefined, expressions fall back |
| `keyboardScroll` `position: "next"` (0.7.27) | planned | planned | See [scroll-view.md](components/scroll-view.md#where-the-field-comes-to-rest). Web: done. iOS: in the keyboard reveal, the bottom target is the next field's bottom (or the field's bottom plus its height after the last) plus `offset`, the top target the field's top minus `offset` |
| `keyboardAppearance`, `inputAccessory` on text fields and text views (0.7.27) | planned | planned | See [text-field.md](components/text-field.md#keyboard-appearance). Web: drawn by the dev simulator's keyboard; on a phone browser the accessory sits above the browser's keyboard. iOS: `keyboardAppearance`, `inputAccessoryView` from the component |
| `system.keyboard.frame`, `.duration`, `.curve`; screen events `keyboardWillShow`, `keyboardWillHide`, `keyboardWillChangeFrame` (0.7.27) | planned | planned | See [keyboard events](actions.md#keyboard-events). Web: done. iOS: from the keyboard notifications' user info |
| Text field `onFocus`, `onBlur` (0.7.27) | ✓ (0.7.27) | planned | See [text-field.md](components/text-field.md#actions) |
| Text field `disabled` state (0.7.27) | ✓ (0.7.27) | planned | See [text-field.md](components/text-field.md#disabled-look). Web renderer: the disabled look also while focused |
| Span `fontWeight`, `fontStyle` (0.7.27) | ✓ (0.7.27) | planned | See [label.md](components/label.md#spans). Earlier engines draw the label's font |
| Line height `leading: "above"` (0.7.27) | ✓ (0.7.27) | planned | See [styles.md](styles.md#leading). Earlier engines split the leading |
| Collection `reorder` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#reorder). iOS: UICollectionView interactive movement. Web renderer: pointer drags, no haptics. Earlier engines ignore it (no drag) |
| `reorder.acrossSections`, section `accepts` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#across-sections). An empty section takes no drop. Earlier engines do not reorder a collection with several sections |
| Menu picker source hidden while its menu is open (0.7.27) | planned | — (the anchor stays) | See [picker.md](components/picker.md#while-the-menu-is-open). Web: done. iOS: hide the view the picker fills (same frame) or its glass capsule from the menu interaction's willDisplay to willEnd, as UIKit hides the button |
| `reorder.longPress`, `reorder.lift` (0.7.27) | planned | planned | See [collections.md](collections.md#reorder). Web: done (a grip-only list, a drag with no lift). iOS: start the interactive movement only from the handle's pan; no scale or shadow on the moving cell |
| Reorder item `triggers.lift` / `drop` (0.7.27) | planned | planned | See [collections.md](collections.md#reorder). Web: done (the template root's state while picked up). iOS: set the state on the lifted cell's root at the interactive movement's begin and its end. Earlier engines ignore them (no lifted look) |
| View `properties.isEnabled` (0.7.27) | planned | planned | See [view.md](components/view.md). Web: done (no taps, no touch states, no glass grow; the touch stays on the view). iOS: a disabled view swallows its touches without running actions and keeps interactive glass still. Earlier engines ignore it (the view stays tappable) |
| `openURL` presentation `sheet` | ✓ | planned | Custom Tabs |
| `haptic` styles | ✓ | planned | Nearest `HapticFeedbackConstants` |
| Vertical paging collection (`pagingStyle: paging`, `itemHeight: "fill"`, `currentPageVariable` on `type: vertical`) | ✓ | ✓ | One page per swipe or flick, no automatic safe-area insets. iOS: `isPagingEnabled` when a page is the frame, else a one-page snap; Android: `VerticalPager` with `PagerSnapDistance.atMost(1)`. Web renderer: one page per wheel notch or trackpad swipe |
| `if` action (`condition`, `then`, `else`) | ✓ | ✓ | Condition evaluated once with the [boolean coercion](variables.md#boolean-coercion); an unevaluable condition runs `else`. Web renderer: same rules |
| One [boolean coercion](variables.md#boolean-coercion) for every boolean (`if`, `isHidden`, `isEnabled`, toggles, …) | ✓ | ✓ | Android before this release read `"yes"` as true and other strings as unset. Web renderer: same rule |
| `stackView` `style.layoutMargins` (`top`, `leading`, `bottom`, `trailing`) | ✓ | ✓ | iOS `directionalLayoutMargins` + `isLayoutMarginsRelativeArrangement`; Android and web renderer: margins in the stack's solver constraints |
| `sortBy(array, key, ascending)`, `merge(a, b)` expression functions | ✓ | ✓ | Shared input/output table in the conformance repo (`fixtures/functions/sortBy-merge.json`), run by each renderer's tests |
| `startOfWeek(date)`, `weekdayIndex(date)` expression functions (0.7.16) | ✓ | ✓ | First weekday of the device region: iOS `Calendar.autoupdatingCurrent.firstWeekday` (honours the user's first-day setting); Android `WeekFields` of the default format locale (a `-u-fw-` preference wins). Web renderer: `Intl.Locale` week info, with a CLDR fallback table where the browser has none (Firefox). Shared input/output table for en-US, en-GB and de-AT in the conformance repo (`fixtures/functions/week-start.json`), run by each renderer's tests |
| Array and object literals in expressions (`[…]`, `{key: value}`, nested braces) | ✓ | ✓ | Web renderer: same grammar |
| Expressions in `navigationBar.title` (live updates) | ✓ | ✓ | Web renderer: iOS and Android bars |
| Expressions in bar items' `icon`, `label`, `color` (live updates); `action` as an array | ✓ | ✓ | `leftAction`, `rightAction`, `rightActions`. iOS updates the `UIBarButtonItem` in place (symbol replace transition); Android recomposes the top app bar item. Web renderer: iOS and Android bars |
| `image` source without `type` (`url` → remote, `asset` / `name` → local) | ✓ | ✓ | Web renderer: same inference |
| Bundle font files on the web renderer (`@font-face` per manifest font with a `file`) | — | — | Web renderer only; native apps already register bundle font files through the host |
| Unknown action types are skipped (one diagnostic, the list and screen go on) | ✓ | ✓ | Earlier iOS and Android releases reject the screen. Web renderer: always skipped |
| Section headers in `grid` collections (`groupBy`, `sectionDefinitions`), `section.items` in header scope | ✓ | ✓ | Web renderer: same |
| `button` `isEnabled` coercion (`false`, `0`, strings other than `"true"`/`"1"` disable) | ✓ | ✓ | Disabled: no actions, no tap analytics; custom path alpha 0.4 on all renderers |
| Photos: `capturePhoto`, `deletePhoto`, `photo://` references in `image`, launch cleanup, removal by `clearPersistedData` ([photos.md](photos.md)) | ✓ | ✓ | iOS: `UIImagePickerController` camera, `PHPickerViewController` library, action sheet chooser. Android: system camera (`ACTION_IMAGE_CAPTURE`), Photo Picker, bottom sheet chooser. Web renderer: in-page `getUserMedia` camera (file input fallback), file input library, IndexedDB storage. Release 0.7.2; 0.7.0 and 0.7.1 skip both actions and draw a `photo://` image empty, earlier iOS/Android releases reject the screen |
| `alpha` expressions in `style` (every component style; live updates) (0.7.17) | ✓ (0.7.17) | ✓ (0.7.17) | Earlier iOS failed the style on an expression (a bottom bar's component failed its whole screen); earlier Android drew it opaque. Web renderer: always resolved |
| `multiplier` on a position (`centerX` × 2 of the superview = its trailing edge), in the superview's bounds (0.7.17) | ✓ (0.7.17) | ✓ (0.7.17) | iOS: `NSLayoutConstraint(item:attribute:…multiplier:)`; Android: the Cassowary solver measures from the superview's origin. Earlier iOS and Android ignored it; the earlier web renderer also scaled the superview's own offset |
| Bottom bar and context-menu preview components decode leniently; a screen that fails to decode is logged at error level with its id and JSON path (0.7.17) | ✓ (0.7.17) | ✓ (0.7.17) | Earlier: one mistyped value there failed the screen (iOS) or dropped the bar (Android), logged only in debug |
| [Unknown and mistyped values](index.md#unknown-and-mistyped-values) are ignored, never fatal (0.7.10; a mistyped value takes its default, the component and screen stay; one `value.ignored` warning per value; out-of-range numbers clamped) | ✓ (0.7.10) | ✓ (0.7.10) | Earlier releases: iOS and the web renderer rejected the screen (iOS error screen) on a mistyped value on the screen's own fields and dropped a whole child for one bad property; Android dropped a whole child, and some inputs (huge sizes, negative insets, inverted ranges, `NaN` numbers, an unregistered collection template id on iOS) crashed. Web renderer: same rules; its editor preview outlines a component that failed to render |
| Screen `userInterfaceStyle` (`light` / `dark` for one screen: content, bar, back button, status bar, alerts and sheets) | ✓ (0.7.10) | ✓ (0.7.10) | iOS: `overrideUserInterfaceStyle` on the screen's view controller, the navigation bar follows the top screen with the push/pop transition. Android: a color scheme per screen for its content, top app bar and dialogs; system bar icons follow the top screen. Web renderer: same, in iOS and Android modes. See [screen.md](components/screen.md#light-and-dark) |
| Per-node `ios` / `android` overrides | ✓ (0.7.9) | planned | DSL 1.1. iOS applies them to raw JSON before decoding: screens, templates and every nested component slot |
| Inline symbols in `label` text (`spans` with `symbol`, `at`, `scale`, `weight`) (0.7.20) | ✓ (0.7.20) | ✓ (0.7.20) | iOS: `NSTextAttachment` with the SF Symbol at `scale ×` the font's point size, centred on the cap height. Android: the mapped Material Symbol drawn as a glyph of the bundled symbol font in the text, em `1.2 × scale ×` the font size. Web renderer: an inline SVG (SF Symbol outline in iOS mockups, Material Symbol in Android ones). See [label.md](components/label.md#inline-symbols) |
| Wrapping `stackView` (`wrap`, `lineSpacing`, `lineAlignment` on a horizontal stack) (0.7.25) | ✓ (0.7.25) | ✓ (0.7.25) | See [stack-view.md](components/stack-view.md#wrapping). Earlier engines ignore the three properties and keep one row |
| `flow` collection layout (`itemSpacing`, `lineSpacing`, `lineAlignment`, self-sizing items that wrap) (0.7.25) | ✓ (0.7.25) | ✓ (0.7.25) | See [collections.md](collections.md#flow). Earlier engines drop the unknown type and draw a vertical list |
| `app.operations`, `query` variables, `runOperation`, `reloadQuery`, `loadMore`, `patchArrayItem` (0.7.26) | ✓ (0.7.26) | planned | See [operations.md](operations.md). Earlier engines leave a query variable empty and skip the actions |
| Collection `query`, `loadingState` / `errorState` shown by the query, `pagination.screens`, `changes` (0.7.26) | ✓ (0.7.26) | planned | See [collections.md](collections.md#animated-changes). Earlier engines replace the rows without animation |
| Collection `changes` curve: `curve`, `cubicBezier`, `spring`, `animation` (0.7.27) | planned | planned | See [collections.md](collections.md#animated-changes). Web: done (cells and the content brought back to a new end on one curve). iOS: `UIView.animate` with the curve or spring around `performBatchUpdates`. Earlier engines ease in and out |
| Sections: `background`, `groupBy` in `sectionDefinitions`, `itemWidth: "auto"` and `"fill"` in section layouts (0.7.26) | ✓ (0.7.26) | planned | See [collections.md](collections.md#section-backgrounds) |
| `edgeFade`, `visualEffect.blurRadius` and `taper`, `corner.corners`, `symbolWeight` (0.7.26) | ✓ (0.7.26) | planned | See [styles.md](styles.md#edge-fade) |
| `screen.width`, `screen.height`, `screen.safeArea`; `width` and `height` expressions on every component; numbers that follow the screen (0.7.26) | ✓ (0.7.26) | planned | See [variables.md](variables.md#reserved-screen-size) |
| Picker `showsCheckmark`, selected option's `icon` on the closed button (0.7.26) | ✓ (0.7.26) | planned | See [picker.md](components/picker.md#option-icons) |
| App `background` behind every screen (0.7.26) | ✓ (0.7.26) | planned | See [navigation.md](navigation.md#app-background). Earlier engines leave it out |
| `routes`, `linkHosts`, `openRoute`, `openURL` into the app, host `open(link:)` (0.7.27) | ✓ (0.7.27) | planned | See [routes.md](routes.md). Earlier engines ignore routes and skip `openRoute` |
| `flows` of ordered steps, `flow` action, `flow.<id>.*` (0.7.27) | ✓ (0.7.27) | planned | See [flows.md](flows.md). Earlier engines ignore `flows` and skip the `flow` action |
| `interactive.settle` (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#interactive-dismiss--pop). Earlier engines settle over the rest of the animation |
| `interactive.follow: free`, `scale`, `settle.spring` (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#free-drag). Earlier engines pop from the edge |
| `interactive.settle.finishDuration` (0.7.27) | planned | planned | See [transitions.md](transitions.md#free-drag). Web: done. iOS: the free drag's finish takes it in place of `duration`. Earlier engines finish over `duration` |
| Tint dimming under system sheets and alerts (0.7.27) | ✓ (UIKit) | planned | See [styles.md](styles.md#tint-dimming). Web: done (symbols, template images, tinted system buttons). Android: no system equivalent; planned as a scrim only |
| `interactive.holdDimming` (0.7.27) | planned | planned | See [transitions.md](transitions.md#free-drag). Web: done. iOS: keep the dimming view at its alpha during the free drag and animate it to 0 in the finish. Earlier engines lighten the dimming with the drag |
| `interactive.cardBackground` (0.7.27) | planned | planned | See [transitions.md](transitions.md#free-drag). Web: done. iOS: a container view under the dragged screen with the material, given the screen's transform and alpha in update, finish and cancel, removed when the pop ends; none on a button pop. Earlier engines drag the screen as it is |
| Composite part `rank`, `counted` (0.7.27) | planned | planned | See [transitions.md](transitions.md#composite-parts). Web: done. iOS: order each part group by rank before insideOut / outsideIn; group sizes count the parts without `counted: false`. Earlier engines order by the centres |
| Context menu item `runsImmediately` (0.7.27) | planned | planned | See [context-menu.md](context-menu.md#contextmenuitem). Web: done. iOS: run the item's `UIAction` handler actions at once instead of in the `willEndFor` animator completion. Earlier engines run the actions once the menu has closed |
| System sheet after a menu (0.7.27) | ✓ (UIKit) | planned | See [context-menu.md](context-menu.md#contextmenuitem). Web: done (a `sheet`, `pageSheet` or `formSheet` from a `runsImmediately` item starts 125 ms after the pick). iOS: UIKit holds the presentation until the menu is gone |
| Shared-element corner morph on the destination (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#morph-fallback-stagger-per-element-timing) |
| `fill.image` in materials (0.7.27) | ✓ (0.7.27) | planned | See [styles.md](styles.md#image-fill). Earlier engines draw nothing for the layer |
| Glass `tint` (0.7.27) | ✓ (0.7.27) | planned | See [styles.md](styles.md#glass-tint). Earlier engines draw the glass without the colour. The web renderer approximates iOS glass with a CSS backdrop filter: over flat light backdrops a tint lands within 3 colour levels of iOS; a near-white tint of alpha 0.5 and over keeps the backdrop's colour as iOS does, within 6 levels over warm, tan and navy backdrops; a white tint of 0.2 over a coloured backdrop, and light warm tints over photos, can be 10 to 26 levels off |
| Glass that merges, `glassGroup` (0.7.27) | ✓ (0.7.27, iOS 26) | planned | See [styles.md](styles.md#glass-that-merges). iOS before 26 and the web renderer draw each glass alone |
| Glass `tint` inside a `glassGroup` (0.7.27) | ✓ (0.7.27) | planned | Each grouped glass keeps its tint; earlier iOS engines drew it untinted |
| Context menu `trigger: "tap"` and item `selected` (0.7.27) | ✓ (0.7.27) | planned | See [context-menu.md](context-menu.md#menu-on-tap). iOS: the button menu (`showsMenuAsPrimaryAction`); web: the same pull-down |
| Push above the tab bar, `over: "tabs"` (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#push-above-the-tab-bar). Also on route `push` entries |
| Asset pixel scale, `name@2x` / `name@3x` (0.7.27) | ✓ (0.7.27) | planned | See [image.md](components/image.md#pixel-scale). Web: drawn at that density too |
| Date functions take milliseconds (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#clock-date-arithmetic-and-the-week). Earlier engines return `null` for a number |
| `hidesTabBar` per screen (0.7.27) | ✓ (0.7.27) | planned | See [screen.md](components/screen.md). Earlier engines keep the bar hidden above a screen that hides it |
| List layout expressions (0.7.27) | ✓ (0.7.27) | planned | `contentInsets` sides, `itemWidth`, `itemHeight` as expressions; earlier iOS read 0 and 100 |
| `scrollToItem` `offset` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md). Earlier engines ignore it (rest at `position`) |
| `parseJSON(text)` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#parsejson) |
| Screen `statusBar` (0.7.27) | ✓ (0.7.27) | planned | See [screen.md](components/screen.md#status-bar). Web: the tone and hidden state go to the host's device frame (`data-status-bar`) |
| Text and symbol shadow (0.7.27) | ✓ (0.7.27) | planned | `style.text.shadow` on labels, `properties.shadow` on icons. See [styles.md](styles.md#text-shadow) |
| Context menu dividers and the component on a platter (0.7.27) | ✓ (0.7.27) | planned | `{ "type": "divider" }` items; `preview.insets`, `corner`, `material` without a component. See [context-menu.md](context-menu.md#the-component-on-a-platter) |
| Inline symbol `align: "baseline"` (0.7.27) | ✓ (0.7.27) | planned | The system's own placement of a symbol in text. See [label.md](components/label.md#inline-symbols) |
| `requestReview` action (0.7.27) | ✓ (0.7.27) | planned | The system's review prompt; it may show nothing. Web renderer: logged only. See [actions.md](actions.md#request-review) |
| `selectTab` `reselect` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#select-tab). Earlier engines do nothing on the selected tab |
| Tab `isHidden` (0.7.27) | ✓ (0.7.27) | planned | See [tab-bar-screen.md](components/tab-bar-screen.md#hidden-tabs). Earlier engines show every tab |
| `tabTransition` (0.7.27) | ✓ (0.7.27) | planned | See [tab-bar-screen.md](components/tab-bar-screen.md#tab-transition). Earlier engines change tabs at once on iOS; Android keeps its fade through |
| `tabTransition` `crossDissolve` (0.7.27) | planned | planned | See [tab-bar-screen.md](components/tab-bar-screen.md#tab-transition). Web: done. iOS: animate the new tab's alpha 0 -> 1 alongside the old one's 1 -> 0. Engines without it change tabs at once (an unknown type) |
| Pan `onBegan` / `onChanged` / `onEnded` (0.7.27) | ✓ (0.7.27) | planned | See [gestures.md](gestures.md#pan-actions). Earlier engines only write the pan's variables |
| `gestures.pinch`, in-place `zoom` (0.7.27) | planned | planned | See [gestures.md](gestures.md#pinch). Web: done (two pointers; CSS translate/scale over the box's transform; spring back). iOS: `UIPinchGestureRecognizer`, transform = scale then translation, ancestors up to the cell unclipped while zoomed. Earlier engines ignore it |
| Image transform properties (0.7.27) | planned | planned | See [animations.md](animations.md#where-it-works-today). Web: done. iOS: `CImageView` adopts the view's `PropertyTransformHost` |
| `layout.<id>.width` / `.height` (0.7.27) | planned | planned | See [variables.md](variables.md#measured-layout). Web: done (laid out again once when a read size changes). iOS: the screen's view controller reads the named components' frames in `viewDidLayoutSubviews`, writes `layout` and calls `setNeedsLayout` once (no write from the pass that follows). Earlier engines: undefined, expressions fall back |
| `screen.sensorHousing` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#sensor-housing). Earlier engines leave it empty |
| `screen.cornerRadius` (0.7.27) | planned | planned | See [variables.md](variables.md#display-corners). Web: done (the simulated device's display radius). iOS: the table of known screens by window size and top safe area. Android: the display's rounded corner radius (`RoundedCorner`) in dp. Earlier engines leave it empty |
| Several corner layers in one material (0.7.27) | planned | planned | See [styles.md](styles.md#corner). Web: done (per-corner `border-radius`). iOS: a mask path with one radius per corner (`UICornerConfiguration` per corner on glass). Earlier engines use the first corner layer |
| `clipsToBounds: false` lets children past a material corner (0.7.27) | planned | planned | See [styles.md](styles.md#layer-types). Web: done (the children's box is not clipped to the corner). iOS: after `contentView.layer.apply(cornerStyle:)` in `CViewProtocol`, set `masksToBounds` false when `interaction.clipsToBounds` is written false. Earlier engines clip the children to the corner |
| App `overlay` (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#app-overlay). Earlier engines leave it out |
| Anchored popup (`presentation.anchor`, `onFailure`) (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#anchored-popup). Earlier engines open a centred popup |
| `scrollTo` action (0.7.27) | planned | planned | See [actions.md](actions.md#scroll-to). Web: done (start, end, an offset, a collection item; after the layout of the actions before it). iOS: `layoutIfNeeded`, then `setContentOffset(_:animated:)` on the scroll view or collection view. Earlier engines leave the list where it is |
| `flight` action (0.7.27) | planned | planned | See [animations.md](animations.md#flight). Web: done (a copy of the component in a layer above the screen, transform and opacity on one curve, seeded ranges; the screen under a sheet, hidden instances skipped, alpha 0 ones used after the seen ones, corner radius and a curved path). iOS: `snapshotView(afterScreenUpdates:)` added to the window at `convert(bounds, to: window)`, `UIView.animate`, removed in the completion. Earlier engines skip it |
| Text field `inputMaskEagerLiterals`, `inputMaskActiveSectionColor` (0.7.27) | planned | planned | See [text-field.md](components/text-field.md#input-rules). Web: done. iOS: in `shouldChangeCharactersIn`, append the literals after a full section when the change adds text; draw the active section of the mask rest in the colour. Earlier engines write the separator with the next digit and draw the whole rest in the placeholder colour |
| Collection `scrollToItem` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#scroll-to-an-item). Earlier engines leave the list where it is |
| Popup `height: "content"`, `maxHeight` (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#height-from-the-content). Earlier engines open the card at the preset height |
| Modal `dimming.material` (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#dimming-as-a-material). Earlier engines draw the colour |
| Query `debounce` (0.7.27) | ✓ (0.7.27) | planned | See [operations.md](operations.md#queries). Earlier engines load on every change of the params |
| Modal result: `dismiss` `result`/`count`, `onResult` (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#result-from-a-modal). Earlier engines close one level and run nothing |
| Actions `readClipboard`, `importImage` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#read-the-clipboard). Web: `navigator.clipboard.read` (the browser asks; `check` only where the page may already read), `fetch` without credentials (a site that forbids other pages to read its pictures ends in `network`). Earlier engines skip them |
| Actions `copyToClipboard`, `share`, `wait` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#copy-to-clipboard). Web: `navigator.clipboard`, `navigator.share` (else the link is copied). Earlier engines skip them |
| App overlay `level: belowModals` (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#overlay-level). Earlier engines draw the overlay above modals |
| View style `cutouts` (0.7.27) | ✓ (0.7.27) | planned | See [styles.md](styles.md#cutouts). Earlier engines draw the whole view |
| `video` `isPlaying`, `outputVariables` (`position`, `duration`, `progress`, `isPlaying`), `seekVideo` (0.7.27) | ✓ (0.7.27) | planned | See [video.md](components/video.md#position-and-control). iOS: a periodic time observer at the screen's frame rate while playing, `timeControlStatus` for `isPlaying`, exact seeks. Web renderer: `requestAnimationFrame` while playing, `play`/`pause` events, `currentTime`. Earlier engines play by `autoplay`, write nothing and skip `seekVideo` |
| `camera` component, `takePhoto`, `startRecording`, `stopRecording` (0.7.27) | ✓ (0.7.27) | planned | See [camera.md](components/camera.md). iOS: `AVCaptureSession`, preview layer, photo and movie outputs; sound only with the host's `microphone` permission. Web renderer: `getUserMedia`, `MediaRecorder` (WebM or MP4 as the browser records), `zoom` through the track constraint or a scaled picture. Codes (`codes`, `codeDetected`): iOS `AVCaptureMetadataOutput`, web `BarcodeDetector` where the browser has it (else none, with a diagnostic). Earlier engines skip the component and the actions |
| `emitter` component: particle bursts (`fire`) and streams (`isEmitting`) (0.7.27) | planned | planned | See [emitter.md](components/emitter.md). Web: done (canvas, particles a pure function of `seed` and time). iOS: `CAEmitterLayer`. Earlier engines draw nothing |
| Shimmer `target: content` (0.7.27) | ✓ (0.7.27) | planned | See [shimmer.md](components/shimmer.md#target). Earlier engines light the whole box |
| Text style and span `kerning: none` (0.7.27) | ✓ (0.7.27) | planned | See [styles.md](styles.md#kerning). Earlier engines kern the text |
| `groupRows(list, key)` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#grouprows) |
| Live constraint constants (0.7.27) | ✓ (0.7.27) | planned | See [layout.md](layout.md#live-constants). Earlier engines drop a constraint whose constant reads more than `screen` |
| Text field `characters`, `advanceWhenFull`, `onSubmit`, `isEnabled` as an expression (0.7.27) | ✓ (0.7.27) | planned | See [text-field.md](components/text-field.md#input-rules). `maxLength` alone no longer moves the focus; earlier engines ignore the new keys |
| Text field `spellCheck`, `textInsets` (0.7.27) | ✓ (0.7.27) | planned | See [text-field.md](components/text-field.md#text-insets). iOS 17+ also hides the inline prediction. Earlier engines check spelling and keep `style.padding` |
| Text field `inputMaskPlaceholder` (0.7.27) | ✓ (0.7.27, leading-aligned fields) | planned | See [text-field.md](components/text-field.md#input-rules). Web: also centred and right-aligned fields, the typed text and the rest aligned as one. iOS, centred and right-aligned: planned (text and editing rects narrowed on the right by the rest's width, the hint over the whole rect with the field's alignment) |
| Input fixes: `onEvent` action lists, `focus` by an id unique on the screen, bound text written before actions, `dismissKeyboardOnTap: false`, short material layers, names not given show nothing (0.7.27) | ✓ (0.7.27) | planned | See [releases/0.7.27.md](../releases/0.7.27.md) |
| Collection `layout.type: "masonry"` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#masonry). Older engines draw a vertical list |
| Horizontal `itemHeight: "tallest"`, `itemAlignment` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#tallest-item) |
| File and form bodies (`file`, `multipart`, `image`) in `request` and operations (0.7.27) | ✓ (0.7.27) | planned | See [operations.md](operations.md#sending-files). Only `photo://` references the engine made are read. Earlier engines send the body as JSON |
| `request` `scope: "app"`, `progressVariable`, `id`, `cancelRequest`; `wait` `scope: "app"` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#request) and [wait](actions.md#wait). iOS: progress from `URLSessionTaskDelegate`; web: `XMLHttpRequest` upload progress. Calls and waits end at `clearPersistedData()`. Earlier engines end them with the screen and skip `cancelRequest` |
| `system.permissions`, `requestPermission`, `openSettings` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#system-values) and [actions.md](actions.md#request-permission). The engine holds notifications and camera; every other permission comes from the host (`App8PermissionSource` on iOS, `AppRuntime.permissionSource` on the web), else `unavailable`. Web renderer: simulated prompts. Earlier engines leave `system` empty and skip both actions |
| Live sources: operations with `live`, `source`, `params` (0.7.27) | ✓ (0.7.27) | planned | See [operations.md](operations.md#live-sources). iOS: the data source adopts `App8LiveSource`; web: `AppRuntime.liveSource`, fed from `live/<name>.json` by the dev tools. An operation without `url` breaks `app.json` on earlier iOS engines |
| Web flow: `openURL` `returnURL`, `onReturn`, `onCancel`, `returned` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#web-flow-with-a-return). iOS: `ASWebAuthenticationSession` for a custom-scheme `returnURL`, else the in-app browser closed by `open(link:)` |
| Account change in two steps: `endSession`, `startSession`, `session: "none"` (0.7.27) | ✓ (0.7.27) | planned | See [host-integration.md](host-integration.md#account-change). iOS `App8.endSession()` / `App8.startSession()`, web `endSession()` / `startSession()`; `clearPersistedData` is both |
| Videos: `captureVideo`, `video://` references in `video`, `share`, requests (`video` export), `deletePhoto` (0.7.27) | ✓ (0.7.27) | planned | See [photos.md](photos.md#videos). iOS: `PHPickerViewController` / `UIImagePickerController`, `AVAssetExportSession`; web: the file picker, no re-encoding (over the limits not sent) |
| Query `onSuccess` / `onError` (0.7.27) | ✓ (0.7.27) | planned | With `result`, `response`, `isFirst`, `reason`; a reload from them is refused. See [operations.md](operations.md#query-callbacks) |
| Query `pages` (0.7.27) | ✓ (0.7.27) | planned | Paged queries keep each page beside `data`; array actions change both. See [operations.md](operations.md#pages) |
| Day readers of the clock, computed values passed on only when changed (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#computed-variables). `today()`, `daysUntil`, `ageInYears` readers are evaluated again when the day, time zone or locale changes; `now()`/`timeAgo` readers on every tick. A computed list or object equal to the previous one is not passed on. Web: computed values kept until what they read changes |
| A number as `value` of a view's transform and `alpha` (0.7.27) | ✓ (0.7.27) | planned | See [animations.md](animations.md#repeating-animations). iOS up to 0.7.26 dropped a number there, so a constant `repeat` loop stood still |
| `appBackground: false` on a presented screen (0.7.27) | ✓ (0.7.27) | planned | See [navigation.md](navigation.md#app-background). The modal leaves out its copy of the app background; the system sheet background shows |
| `scrollToItem.clamp: false` (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md). The resting place may lie past the range; kept until a drag or a new content size |
| Negative or null width/height from an expression is no length (0.7.27) | ✓ (0.7.27) | planned | See [layout.md](layout.md#expression-dimensions). The constraint goes, also after a number and on cell reuse |
| `alertActions` buttons from a list (`data`), a single object as a list of one (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#show-alert). `item` and `index` in scope for the title and action |
| Variable `onChange` with `oldValue` and `value` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#on-change). Web: app and screen variables |
| `touchDelay: false` on collections and scroll views (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#touches-and-the-keyboard). Web presses show at once already |
| `keyboardDismissMode` on collections; on web also for scroll views (0.7.27) | ✓ (0.7.27) | planned | See [collections.md](collections.md#touches-and-the-keyboard) |
| Icon `contentMode` for symbols (web 0.7.27) | ✓ | planned | See [icon.md](components/icon.md#style-iconstyle). iOS always followed it (UIImageView); the web renderer drew the point size in every mode before 0.7.27 |
| Screen variables per screen instance: a screen opened again starts from its declared values; a screen pushed over itself has its own values (web 0.7.27) | ✓ | planned | See [variables.md](variables.md#screen-scope). The web renderer kept a closed screen's values, and shared one set among open instances, before 0.7.27 |
| Expressions that fail: empty value, never the raw `{{…}}` (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#expressions-that-fail) |
| `random(min, max)`, `shuffle(list)` in action values and initial values (0.7.27) | ✓ (0.7.27) | planned | See [variables.md](variables.md#random). Hosts may fix a seed for tests (iOS launch environment `APP8_RANDOM_SEED` or argument `-App8RandomSeed`, web `?seed=` in the dev simulator); the seeded draws are mulberry32 on every engine |
| Screen `dismissKeyboardOnTap: "outsideControls"`: a tap on a control keeps the keyboard (0.7.27) | planned | planned | See [screen.md](components/screen.md#keyboard-on-tap). Web: done; also `false`. iOS: the tap recognizer must skip touches on controls and on views with tap, long-press or pan actions |
| Image `blurRadius`: the picture blurred, edges extended, 0 to 200 pt (0.7.27) | planned | planned | See [image.md](components/image.md#blur-radius). Web: done, drawn on a canvas once per picture, size and radius (a CSS `blur()` with fading edges where the browser has no canvas filter); iOS: `CIGaussianBlur` over `CIAffineClamp`, cropped to the picture, cached per size |
| `blendMode` `plusDarker`, `plusLighter` on views and images (0.7.27) | planned | planned | See [view.md](components/view.md#blend-mode). Web: done; `plus-lighter` everywhere, `plus-darker` only in Safari, other browsers draw `plusDarker` as `multiply`. iOS: `compositingFilter` `"plusD"` / `"plusL"` |
| `snapshot` action: a component drawn into a temporary picture file (0.7.27) | planned | planned | See [actions.md](actions.md#snapshot). Web: `onError` with `reason: "unsupported"` until there is a need. iOS: `UIGraphicsImageRenderer`, file in the caches folder, accepted by `share`, uploads and saving to Photos |
| `autoScroll` `startOffset`, `resumeDelay`, no auto-scroll with Reduce Motion, a still loop at `speed: 0` with `infinite: true` (0.7.27) | planned | planned | See [scroll-view.md](components/scroll-view.md#auto-scroll). Web: done, with `autoScroll` itself; without `resumeDelay` the web holds still under the finger and goes on as soon as the content rests (iOS keeps moving under it). iOS: install at `startOffset` (modulo the loop), pause the display link while tracking or decelerating when `resumeDelay` is set, `UIAccessibility.isReduceMotionEnabled` |
| Icon `symbolRenderingMode`, `hierarchicalColor`, `paletteColors`, `properties.variableValue` (0.7.27) | planned | n/a (Material icons) | See [styles.md](styles.md#symbol-rendering-modes). Web: done. iOS: `UIImage.SymbolConfiguration` `.preferringMonochrome()`, `(hierarchicalColor:)`, `(paletteColors:)`, `.preferringMulticolor()` applied with the tint, and `UIImage(systemName:variableValue:configuration:)` |
| `symbolWeight` `semibold`, `heavy`, `black` drawn at their thickness on the web (0.7.27) | ✓ | n/a | Web: the exported medium and bold outlines grown by the measured stroke difference; lighter weights drawn as regular |
| Interactive glass lights up while held (about +20 levels, bright rim) (0.7.27) | ✓ (iOS 26 system) | planned | See [styles.md](styles.md#glass-as-a-content-container). Web: done, also when the view has its own `touchDown` state (the state applies on top) |
| Pressed interactive glass grows its content with it (0.7.27) | ✓ (iOS 26 system: the glass's content view) | planned | See [styles.md](styles.md#glass-as-a-content-container). Web: done; a system `glass` / `prominentGlass` button grows its longer side by 16 pt, title and image included (was x 1.12) |
| Icon `symbolScale` (`small`, `medium`, `large`) (0.7.27) | planned | n/a (Material icons) | See [styles.md](styles.md#iconstyle). Web: done, with the approximate SF Symbols ratios (small 0.78, large 1.29 of medium); iOS: `UIImage.SymbolConfiguration(scale:)` |
| Numbers that follow the screen in sized-modal `margin` (whole), `corner`, `maxHeight`, `presentation.width` / `height`, `pointer` sizes, sheet `detents` entries, context menu `preview`, shadow `offset`, `lineHeight` / `letterSpacing` `value`, `insets`, `imagePadding`, `minItemWidth`, `minHeight`, `trackLineWidth`, `loopGap`, `startOffset` (0.7.27) | planned | planned | See [variables.md](variables.md#numbers-that-follow-the-screen). Web: done. iOS: add the keys to `ScreenNumbers.keys` / `keysInside` (presentation, pointer, preview, offset, lineHeight, letterSpacing) and resolve the string entries of `detents` arrays |
| Transition `presentation.background: "clear"` (0.7.27) | ✓ (0.7.27) | planned | See [transitions.md](transitions.md#clear-card). Touches where nothing is drawn go to the dimming |
| `pageControl` `backgroundStyle`: the system dots (0.7.27) | ✓ (0.7.27) | planned | See [page-control.md](components/page-control.md#system-dots). Web: measured on iOS 26 |
| `showAlert` `style: "actionSheet"` with `anchor` (0.7.27) | ✓ (0.7.27) | planned | See [actions.md](actions.md#show-alert). Web: a popover measured on iOS 26 |
| `showAlert` `style: "actionSheet"` `anchor: "none"`: no source view, the centred card with Cancel last (iOS 26 iPhone) | planned | planned | See [actions.md](actions.md#show-alert). Web: done (also a sheet whose component is not on screen). iOS: present the UIAlertController without a `sourceView` |
| `alertActions` `preferred: true` (UIKit `preferredAction`, 0.7.27) | planned | planned | See [actions.md](actions.md#show-alert). Web: done (iOS 26: filled with the tint colour, semibold white title). iOS: set `preferredAction` on the UIAlertController |
| `appear` writes before the first frame (0.7.27) | ✓ | planned | See [actions.md](actions.md#when-appear-runs). iOS always ran `appear` while building the screen; the web renderer runs its leading variable writes while rendering |
| `now()` to the millisecond, `timestamp()` (0.7.27) | planned | planned | See [variables.md](variables.md#clock-date-arithmetic-and-the-week). Web: done. iOS: `isoString` keeps the fraction (`.withFractionalSeconds` when non-zero), `timestamp` in the evaluator and `DependencyExtractor.timeFunctions` |
| `updateVariable` `animation` (animated value, `start`) (0.7.27) | planned | planned | See [actions.md](actions.md#animated-value). Web: done (`requestAnimationFrame`). iOS: a `CADisplayLink` writing the variable per frame |
| Per-property animation `delay`; no implicit fade of `style` changes; a composite part's own change kept (0.7.27, web fixes) | ✓ | planned | See [animations.md](animations.md#notes), [transitions.md](transitions.md#composite-parts). iOS composite parts: planned with Composite parts |
| `alpha` and the transform properties (bare or animated, `repeat`) on every component (0.7.27) | planned | planned | See [animations.md](animations.md#where-it-works-today). Web: done (the component's box). iOS: bind them in the base view (as `CView` does for `alpha`, `transformScale`, `transformTranslateX/Y`, `transformRotation`) for every component |
| Screen event `didAppear` (`delay`) (0.7.27) | planned | planned | See [actions.md](actions.md#when-didappear-runs). Web: done (the settled top screen, as `native` visibility). iOS: `viewDidAppear` of the screen's controller; decode the event (older engines reject the screen) |
| Action `setSheetDetents` (`detents`, `selected`, `animated`) (0.7.27) | planned | planned | See [actions.md](actions.md#change-a-sheets-detents). Web: done (the sheet moves on its settle spring, pushed screens with it; a `content` detent then measures the top screen of the sheet's stack). iOS: `sheetPresentationController.animateChanges` with new `detents` and `selectedDetentIdentifier`, `content` from the top controller of the sheet's navigation controller. Android: the bottom sheet's new anchors |
| `app.platforms` floors | planned | planned | DSL 1.1 |
| `$i18n` in chrome text: tab `label`, `navigationBar` `title` and `backLabel`, bar action `label`, search `placeholder` (0.7.28) | ✓ (0.7.28) | ✓ (0.7.28) | See [localization.md](localization.md). Earlier native engines fail to decode a tab label or bar text given as `{"$i18n": key}`. The web renderer translates these fields already |

Exact Android chrome numbers (heights, paddings, icon sizes, motion) and their
Material sources: `docs/android-chrome-spec.md` in app8-android-sdk. The web renderer's
Android preview draws the same numbers.

## Android system colors

Material 3 chrome on Android (top app bar search field, `tabBarScreen`
navigation bar, sheets, dialogs, pickers, pull-to-refresh, ripple) takes its
colors from the app, never from Material's baseline scheme (purple seed
`#6750A4`, lavender surfaces like `#F3EDF7`). Both Android renderers (the
native SDK and the web renderer) build the same M3 `ColorScheme` with the same
function, so one JSON gives one look.

**Accent** (primary, secondary, tertiary), first match wins:

1. The component's own DSL color: `navigationBar.tintColor`, then
   `navigationBar.search.tintColor` re-theme that screen's chrome; a
   `tabBarScreen` `tintColor` re-themes its tabs.
2. The app's accent: the tab bar `tintColor` (the DSL has no app-level tint),
   which also themes chrome outside the tabs (sheets, dialogs).
3. None: a neutral near-black (`#262626`; `#D9D9D9` in dark). No purple.

**Surfaces** are neutral steps from the system background (white, or black in
dark) toward the label color, the same hue as the background:

| Role | Light | Dark |
|---|---|---|
| `surface`, `background` | `#FFFFFF` | `#000000` |
| `surfaceContainerLow` | `#F7F7F7` (3%) | `#121212` (7%) |
| `surfaceContainer` (navigation bar) | `#F2F2F2` (5%) | `#1C1C1C` (11%) |
| `surfaceContainerHigh` (search field) | `#EBEBEB` (8%) | `#262626` (15%) |
| `surfaceContainerHighest` | `#E3E3E3` (11%) | `#303030` (19%) |
| `onSurface` | label `#000000` | label `#FFFFFF` |
| `onSurfaceVariant` (search icon, placeholder) | `#666666` (60%) | `#999999` (60%) |
| `primaryContainer`, `secondaryContainer` | accent 14% from the background | same |
| `error` | `systemRed` | `systemRed` |

Mixing is per sRGB channel, rounded to 8 bits; `onPrimary` is black or white
by the accent's luminance. Elevation adds no tint (`surfaceTint` is clear).

**Navigation bar items**: selected `tintColor` (default the scheme's
`primary`); unselected `unselectedColor` while it reaches 4.5:1 against the
bar's `surfaceContainer` (alpha composited), else `onSurfaceVariant`, so tab
labels stay readable (the iOS gray defaults read 2.3–3:1 there). The selected
indicator pill is the selected color at 14% alpha.

**Screen backgrounds**: a screen without its own `backgroundColor` shows
`surface`; in a bottom sheet it shows the sheet's `surfaceContainerLow`. A
screen's own `backgroundColor` (brand content) is drawn as authored.

**Light and dark** follow the app's appearance (`userInterfaceStyle`, then
`defaultUserInterfaceStyle`, then the system); `{light, dark}` DSL colors
resolve for that appearance before the scheme is built. A screen with its own
`userInterfaceStyle` ([screen.md](components/screen.md#light-and-dark)) gets
its own scheme, built for that style: its content, top app bar, dialogs and
sheets use it, and the status and navigation bar icons follow the screen on
top (light icons over a dark screen).

**Dynamic color** (wallpaper palette) is off. A native host can opt in with
`App8Config(dynamicColor = true)`; the app's tints then no longer re-theme
chrome. The web renderer always draws the app's colors.

Where the DSL sets a color explicitly (tab bar tint, navigation bar and
search tint), Android uses that exact color, as iOS does. The one exception is
an unselected tab color below 4.5:1, replaced as above.

## Input controls

Text inputs are app content: their fill, border, corners, fonts, colors, padding
and placeholder come from DSL styles on both platforms. Everything the operating
system owns follows the platform:

| Concern | iOS | Android |
|---|---|---|
| Keyboard | `keyboardType` → `UIKeyboardType` | `keyboardType` → IME keyboard type (`numberPad` → number, `decimalPad` → decimal, `URL`/`webSearch` → URI, `phonePad` → phone, `emailAddress` → email) |
| Return key | `returnKeyType` | IME action (`next`, `done`, `go`/`join`/`route`/`continue` → go, `search`/`google`/`yahoo` → search, `send`) |
| Return pressed | The text is written, `onSubmit` then `tap` actions, then the field resigns | Same; focus stays wherever the actions moved it |
| Autofill | `textContentType` | Android autofill content types (`username`, `password`, `newPassword`, `oneTimeCode` → SMS OTP, names, address, card, birth date) |
| Secure entry | Dots | Dots (password transformation) |
| Clear button | `clearButtonMode` | Same modes, drawn like the iOS button |
| Cursor color | `tintColor` | `tintColor` |
| Keyboard avoidance | `keyboard` constraint target | `keyboard` constraint target, from IME insets |
| Toggle, slider | `UISwitch`, `UISlider` | Material 3 `Switch`, `Slider` (steps finer than 10 stops slide without tick marks) |
| Pickers | `UIMenu` pop-up button, `UISegmentedControl` | Exposed dropdown menu, segmented buttons |
| Date picker | `UIDatePicker` compact / inline / wheels | Pills + Material 3 dialogs / Material 3 `DatePicker` / wheel columns |

A `datePicker` writes `yyyy-MM-dd` to its `bindVariable` in every mode on both
platforms (iOS behavior; time-of-day is not written).
