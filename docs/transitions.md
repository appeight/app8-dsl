# Screen Transitions

A **transition** describes how one screen gives way to the next — the animation
that plays when you push, pop, present, or dismiss. It is the navigation-level
companion to the [animation primitive](animations.md): a transition animates a
set of view properties (opacity, translate, scale, rotate) on the **outgoing**
and **incoming** screens from a `begin` keyframe to an `end` keyframe, under a
shared animation descriptor.

Transitions are fully generic (author any begin/end property states), come with
ergonomic presets, are reusable across flows via a registry, and support
gesture-driven interactive dismiss/pop.

```jsonc
// Push the detail screen with a slide from the trailing edge.
{ "type": "navigation", "nextScreen": "detail", "transition": "slide" }
```

---

## Where a transition can be declared

A transition is resolved by precedence — the first one found wins:

1. **Navigation action** — `transition` on a `navigation` action (highest priority).
2. **Target screen default** — `content.transition` on the screen being navigated to.
3. **App default** — `defaultTransition` in `app.json` (lowest-priority fallback).

The same order holds for every push: in a flow, inside a tab, inside a modal, from a route and for a screen built ahead (a context menu preview). The pop runs the same transition back, with its interactive pop. iOS up to 0.7.26 applied it only in a flow: a push inside a tab ran only the zoom and `none` (everything else was the system push), and a push inside a modal ran only the action's transition.

```jsonc
// app.json
{
  "transitions": [ /* reusable named transitions, see Registry */ ],
  "defaultTransition": { "id": "slideTrans" }     // applies to every push unless overridden
}

// a screen
{ "type": "screen", "content": { "transition": { "preset": "fade" }, /* … */ } }

// a navigation action (wins over both of the above)
{ "type": "navigation", "nextScreen": "detail", "transition": { "id": "zoomModal" } }
```

Screen and app defaults apply to **push** navigations. Custom **modal** transitions
are declared explicitly on the action (see [Routing](#routing-push-vs-modal)).

---

## Reference forms

A `transition` value can be written four ways — identical to the
[animation](animations.md) model:

| Form | JSON | Meaning |
|------|------|---------|
| Preset shorthand | `"slide"` | bare string = a named preset |
| Pointer | `{ "id": "slideTrans" }` | reference into the `transitions` registry |
| Wrapped inline | `{ "id": "x", "type": "transition", "content": { … } }` | named, defined in place |
| Flat inline | `{ "preset": "slide", "edge": "trailing" }` | anonymous, inline |

---

## Inline transition fields

```jsonc
{
  "mode": "push",                 // "push" (nav stack) | "modal" (present). Optional — presets pick a default.
  "preset": "slide",              // optional named preset that seeds the keyframes
  "edge": "trailing",             // edge presets enter from: leading | trailing | top | bottom
  "animation": { "duration": 0.35, "curve": "easeInOut" },  // any animation, or { "id": "smooth" }

  // Fully custom keyframes — override / replace the preset seed.
  "from": { "begin": { /* TransitionState */ }, "end": { /* … */ } },  // outgoing screen
  "to":   { "begin": { /* … */ },               "end": { /* … */ } },  // incoming screen

  "reverse": "auto",              // "auto" (default) or { from, to, animation } for an asymmetric exit
  "parts": { "stagger": 0.015, "outPhase": 0.5, "distance": 50 },  // shared only: see Composite parts
  "raise": "incoming",            // z-order: "incoming" (default) | "outgoing" — see Layering

  "dimming":     { "color": "#000000", "opacity": 0.4, "dismissOnTap": true },  // modal backdrop (optional)
  "interactive": { "enabled": true, "edge": "trailing", "threshold": 0.3, "velocity": 800,
                   "settle": { "duration": 0.15, "curve": "easeOut" },     // settle: see Interactive dismiss / pop
                   "region": "full",                                        // where the pop starts: see Region
                   "transition": { "preset": "slide" } },                   // the swipe's own transition: see Swipe transition

  "presentation": { /* modal-only: sized popup / sheet container — see below */ }
}
```

`animation` accepts the full [animation](animations.md) descriptor — named curves,
custom `cubicBezier`, and `spring`. A `{ "id": "…" }` resolves against the app
[`animations` registry](animations.md#registry).

### TransitionState

A keyframe applied to one screen's view. Every field is optional and defaults to
identity, so you specify only what moves.

```jsonc
{
  "opacity": 1.0,                       // 0…1, default 1
  "translate": { "x": "100%", "y": 0 }, // number = points, "NN%" = fraction of container width (x) / height (y)
  "scale": 0.9,                         // number (uniform) or { "x": .., "y": .. }, default 1
  "rotate": 0,                          // degrees, clockwise, default 0
  "anchor": { "x": 0.5, "y": 0.5 }      // scale/rotate origin in 0…1, default centre
}
```

`translate` uses **percent-of-container**, so `"100%"` is exactly one screen
width/height on any device — the key to robust slide/cover transitions.

`opacity` is **absolute** per keyframe: omitting it means the natural,
fully-opaque resting state (`1`). So an `end` keyframe that leaves `opacity` out
always animates the screen back to fully visible — a `begin` that fades a screen
in (`opacity: 0`) doesn't need to repeat `opacity: 1` at `end`.

## Layering (`raise`)

The container z-order is set by `raise`, defined in forward terms:

| `raise` | Forward stacking | Use it for |
|---------|------------------|------------|
| `incoming` (default) | entering/revealed screen **on top** | slide / zoom / cover *in* over the old screen |
| `outgoing` | leaving screen **on top** | the old screen moves **away to reveal** a stationary new screen underneath |

The reverse (pop/dismiss) mirrors the chosen stacking automatically, so the exit
reads as the exact inverse of the entrance.

```jsonc
// Old screen slides down and off, revealing the new screen sitting beneath it.
{
  "mode": "push",
  "raise": "outgoing",
  "from": { "begin": {}, "end": { "translate": { "x": 0, "y": "100%" } } },
  "to":   { "begin": {}, "end": {} }
}
```

---

## Presets

Each preset expands to begin/end keyframes plus a default animation. Any explicit
field on the transition overrides the preset's value.

| Preset | Default mode | Behavior |
|--------|--------------|----------|
| `slide` | push | Incoming enters from `edge` (default trailing); outgoing parallaxes the opposite way. The default tunable push. |
| `fade` / `crossDissolve` | push | Incoming fades in over the outgoing. |
| `scale` / `zoom` | modal | Incoming scales up from 92% while fading in (spring). With `sourceKey`, `zoom` is the **native zoom** from a source element instead, and it follows the action's `presentation` (a push unless `mode: "modal"`). See [Native zoom](#native-zoom-from-a-source-element). |
| `cover` | modal | Incoming slides in from `edge` (default bottom); pairs well with `dimming`. |
| `popup` | modal | **Sized** centered card (scale + fade, dimming, rounded). See [Sized modal presentation](#sized-modal-presentation-popups--sheets). |
| `sheet` | modal | **Sized** bottom-anchored card (slides up, dimming, rounded top, swipe-to-dismiss). See [Sized modal presentation](#sized-modal-presentation-popups--sheets). |
| `shared` | push | **Shared-element** morph — matched elements fly between screens (hero / composite). See [Shared-element transitions](#shared-element-transitions-zoom--composite). |
| `none` | push | Instantaneous (no animation). |
| `system` | push / modal | Sentinel — installs **no** custom animation; uses UIKit's native push / modal. Opt back out per-navigation. |

```jsonc
{ "type": "navigation", "nextScreen": "photo", "transition": { "preset": "cover", "edge": "bottom" } }
```

---

## Native zoom (from a source element)

`zoom` with a `sourceKey` grows the **whole incoming screen** out of one element
on the current screen (a product card image, a gallery thumbnail) and shrinks it
back into that element on dismiss. It is the platform zoom transition, with the
platform's interactive dismissal. Works for push and for modal presentation.

```jsonc
// card tap → product screen, zooming out of the card image
{ "type": "navigation", "nextScreen": "product", "params": { "product": "{{item}}" },
  "transition": { "preset": "zoom", "sourceKey": "{{'card-' + item.handle}}" } }

// product image tap → full-screen gallery; on dismiss, zoom back into the image of the current page
{ "type": "navigation", "nextScreen": "gallery", "presentation": "fullScreen",
  "transition": { "preset": "zoom", "sourceKey": "{{'gallery-' + galleryPage}}", "alignmentKey": "{{'galleryPage-' + galleryPage}}" } }
```

| Field | Type | Description |
|-------|------|-------------|
| `sourceKey` | string/expression | Matches `content.transition.key` of an element on the **presenting** screen. Evaluated in the action's scope when the transition starts, and again in the presenting screen's scope when the dismissal starts, so the zoom can return to a different element (the current gallery page) |
| `alignmentKey` | string/expression | Optional. An element on the **incoming** screen that the source lines up with (iOS `alignmentRectProvider`). Default: the incoming element with the same key as the source when both show a photo (a full-screen photo viewer whose pages carry the gallery's keys), else the whole screen. An aspect-fit image lines up by the picture it draws, not its frame (see "Lining up a photo") |
| `dismissGesture` | `any` / `down` / `none` | Default `any`. `any`: drag in any direction (and pinch in) shrinks the screen toward the source; `down`: vertical drag only; `none`: no interactive dismissal |

Rules:
- **Lining up a photo.** When the alignment element (explicit, or the default
  same-key photo) is an image drawn `scaleAspectFit` that fills its element
  (a viewer page edge to edge, with bars above and below the photo), the zoom
  lines up with the photo it draws: the centred part of that picture with the
  source's shape. The card's aspect-filled photo and the viewer's aspect-fit
  photo then coincide at both ends of the zoom: no bars, no size jump. Before
  the viewer's image has loaded, the source photo's aspect stands in.
- **Overlays.** The incoming screen's controls floating over the alignment
  element (painted above its branch and overlapping it: a close button, a page
  counter, a like button) do not follow the zoom's geometry. They keep their
  size and place and fade: in over the second half of the opening, out over
  the first 30% of the closing, and with the finger during an interactive
  dismissal (back in if it is cancelled). Only the zoomed content (the photo
  and the screen behind it) grows and shrinks.
- A key that matches nothing on the presenting screen (cell scrolled away) falls
  back to a cross-dissolve, both ways.
- The source element is hidden while the incoming screen is up, as the system does,
  unless it fills (most of) the presenting screen (the photo of a full-screen
  pager page): then it stays visible, so the screen behind never turns blank
  while the incoming screen shrinks back into it.
- A zoom with `presentation: "push"` is a navigation push: the presenting screen
  stays in place at full size underneath; it is never scaled like a page sheet.
- A vertical drag over a scroll view scrolls it (`any` and `down`): only a pull
  down while the scroll view rests at its top (offset at or above its top inset,
  not decelerating) starts the dismissal, as the system zoom does. Scrolling down
  and back up never shrinks the screen.
- A pull-down at the top of a scroll view with `stretchesTopChild` stretches its
  first child and never starts the dismissal. Dismiss such a screen with a
  horizontal drag (iOS: from anywhere outside a horizontal scroller; the leading
  edge always works) or the back button.
- A horizontal paging collection or a zoomed scroll view on the incoming screen
  keeps its own pans; dismissal starts from a pan its content cannot use (at
  scale 1, or a vertical pan in a horizontal pager).

| Platform | Native |
|----------|--------|
| iOS 18+ | `viewController.preferredTransition = .zoom(options:) { context in sourceView(for: sourceKey) }`, pushed in the navigation stack (a push, never a modal). `UIZoomTransitionOptions.interactiveDismissShouldBegin` returns `false` for `dismissGesture: none` and for vertical-only when the pan is horizontal. `alignmentRectProvider` returns the `alignmentKey` element's frame (without `alignmentKey`: the same-key photo's), after laying out the incoming screen so collection cells exist (since 0.7.11; before, a gallery cell was not found and the whole screen zoomed). For an aspect-fit photo it returns the source-shaped part of the drawn picture, since UIKit fits the alignment rect into the source (since 0.7.14). The overlays are hidden for the transition and still copies of them at their own size fade above it in the transition coordinator's alongside animation, which the interactive dismissal scrubs (since 0.7.14). The same API serves push and modal present. The system zoom moves geometry only: it grows the new screen out of the source's frame and never cross-fades images. Use a source smaller than the screen that shows the same image as the alignment element (a card, a thumbnail); from a full-screen source there is nothing to grow and the new screen only fades in |
| Android | The incoming screen is drawn posed on the source (scaled so the `alignmentKey` element covers the source rect, clipped to the source's shape and corner) and eased to full screen. When the source shows an image and the alignment element exists, a box travels from the source into the alignment element (which stays hidden until it lands) and back: it shows the source's image at the source and cross-dissolves into the alignment element's image on the way (both aspect-filled in the moving box), so neither end blinks when the two images differ: a shared-element morph. Cubic ease-out, about 0.36 s in and 0.32 s out. Dismiss: predictive back scrubs the shrink; with `dismissGesture: any`, a drag on a modal follows the finger with scale and completes past 25% or a fling |
| Web | Same pose and morph as Android; drag-to-dismiss with rubber-banded scale on iOS. Same default alignment (same-key photo, aspect-fit picture) and overlay fade as iOS: the overlays are counter-scaled against the zooming screen's pose and faded. A source that fills (most of) the presenting screen keeps that screen's own overlays (labels, buttons, page dots) above the zooming screen: they fade out as it opens and the screen closes under them |

---

## Sized modal presentation (popups & sheets)

By default a custom modal covers the whole screen. Add a **`presentation`** block
(modal-only) to size the container — relatively or absolutely, like layout — and
give it chrome (corner radius, shadow). The transition's motion (`preset` / `from`
/ `to` / `animation`) is unchanged; `presentation` only controls *where and how big*
the container sits and how it is clipped. The presented screen's own
`style.material` remains its background.

The one-liner presets cover the common cases; both are fully overridable:

```jsonc
"transition": "popup"     // centered card: scale+fade, dimming, 86% wide, rounded
"transition": "sheet"     // bottom card: slides up, dimming, rounded top, swipe-to-dismiss
```

Fully spelled out:

```jsonc
{ "type": "navigation", "nextScreen": "details", "transition": {
  "mode": "modal",
  "preset": "scale",                       // motion — any modal preset
  "animation": { "spring": { "damping": 0.78 } },
  "dimming": { "color": "#000000", "opacity": 0.5, "dismissOnTap": true },
  "interactive": { "enabled": true, "edge": "bottom" },
  "presentation": {
    "width":  "86%",                       // points (number) | "NN%" | "fill"
    "height": { "ratio": 0.62 },           // points | "NN%" | { "ratio": k } (×width) | "fill"
    "align":  "center",                    // center | top | bottom | leading | trailing
    "margin": 16,                          // number, or { top, bottom, leading, trailing }
    "corner": 28,                          // number | "NN%" | { "radius", "curve" }
    "shadow": { "layers": [ { "color": "#000000", "radius": 30, "offset": { "x": 0, "y": 12 }, "opacity": 0.22 } ] },
    "ignoresSafeArea": false,
    "avoidsKeyboard": true
  }
} }
```

### Fields

- **`width` / `height`** — each axis sizes independently:
  - a number → absolute points;
  - `"NN%"` → fraction of the available area (container minus safe area minus `margin`);
  - `"fill"` → fill the available axis;
  - `{ "ratio": k }` → **(height only)** `k ×` the resolved width — an aspect lock;
  - `"content"` → **(height only)** as tall as the presented screen's content, up to
    `maxHeight`. See [Height from the content](#height-from-the-content). Since 0.7.27.
- **`maxHeight`** — with `height: "content"`: the most the card grows to, points or
  `"NN%"` of the available height. Default: the available height (the safe area less the
  margins).
- **`align`** — which edge the box anchors to; the cross axis always centers.
  `center` centers both. `bottom` makes a sheet; `top` a banner.
- **`margin`** — inset from the available area (a single number or per-edge).
  The margin, or an edge of it, may be an expression only when it reads nothing but
  `screen` (see [numbers that follow the screen](variables.md#numbers-that-follow-the-screen);
  a single expression for the whole margin since 0.7.27, as are `corner`, `maxHeight`,
  `width`, `height` and the `pointer` sizes).
  Any other expression, such as one over `system.keyboard.isVisible`, counts as 0.
  For a card that keeps clear of the keyboard, use `keyboardAlignment: "safeArea"`.
- **`corner`** — corner radius clipped onto the container. Reuses the
  [`Corner`](styles.md) grammar but `curve` is optional here (defaults to
  `continuous`), so `28` or `"50%"` work directly. For `bottom`/`top` alignment only
  the leading edge's corners are rounded (clean sheet/banner).
- **`shadow`** — a drop shadow rendered *behind* the clipped container. Reuses the
  [`Shadow`](styles.md) grammar; use inline hex colours (like `dimming`).
- **`ignoresSafeArea`** — lay out within the full container bounds instead of the
  safe area (default `false`; the `sheet` preset sets `true` to hug the bottom edge).
- **`avoidsKeyboard`** — re-center the container above the keyboard when it appears
  (default `true`).
- **`keyboardAlignment`** — where a card with `align` `center`, `leading` or
  `trailing` centres while the keyboard is up. Default: in the room the card has
  without the keyboard (`margin` and `ignoresSafeArea` included), cut at the keyboard's
  top. `"safeArea"`: halfway between the top of the safe area and the keyboard's top,
  whatever `margin.top` and `ignoresSafeArea` say; the leading and trailing margins
  still apply. With the keyboard down nothing changes. Since 0.7.27; older engines
  use the default, so the card sits a little higher or lower.

### Clear card

`presentation.background` (since 0.7.27) says what the card draws behind its screen:

- `"app"` (the default): a copy of the app background ([navigation.md](navigation.md)),
  the card's surface and its `shadow`, as before.
- `"clear"`: nothing. No copy of the app background, no surface and no shadow: the dimmed
  screen below shows wherever the presented screen draws nothing (a screen without
  `backgroundColor` of its own). A touch on such a spot is a touch on the dimming, so
  `dimming.dismissOnTap` decides whether it closes the card. What the screen draws (its
  components, its navigation bar) takes touches as usual.

```json
{
  "type": "navigation",
  "nextScreen": "badge",
  "transition": {
    "preset": "popup",
    "dimming": { "color": "#000000", "opacity": 0.4, "dismissOnTap": true },
    "presentation": { "width": 300, "height": 400, "corner": 28, "background": "clear" }
  }
}
```

Only a modal card has a background to leave out (`mode: "modal"` or a modal preset:
`popup`, `sheet`, `scale`, `zoom`, `cover`); on a push it does nothing, and bundle lint
says so (`transition.background`). `appBackground: false` on the action
([navigation.md](navigation.md)) is a different thing: it keeps the system surface.
Engines before 0.7.27 draw the card as `"app"`.

### Dimming & dismissal

`dimming` fades a backdrop in behind the card. `dismissOnTap` (default `true`) makes
a tap on the backdrop dismiss the modal. Combine with `interactive` for
swipe-to-dismiss (the `sheet` preset enables a downward swipe by default). All three
compose: tap-outside, swipe, or an in-card back/close button all dismiss through the
same path.

The backdrop tap is a tap (iOS: a tap recognizer on the dimming view): nothing happens
at the touch down, so a focused field keeps its keyboard while the finger is on the
backdrop. At the lift the modal dismisses, and a field focused inside it ends editing
with it, so its keyboard goes down alongside the dismissal, not one touch earlier.

A `presentation` block can be attached to **any** modal preset (`scale`, `cover`, …),
not just `popup`/`sheet` — those two are just curated defaults.

### Dimming as a material

> Since 0.7.27 on iOS and the web renderer. Android: planned. Older engines draw the
> `color` (black without one).

`dimming.material` draws a [material](styles.md) behind the card instead of the flat
colour: a gradient that darkens toward the bottom, a blur of the screen behind, or both.
It fades in and out exactly as the colour does, to `opacity`.

```json
{
  "type": "navigation",
  "nextScreen": "taskSummary",
  "transition": {
    "preset": "popup",
    "dimming": {
      "opacity": 1,
      "material": [
        { "id": "dimBlur", "type": "visualEffect", "content": { "blurRadius": 6 } },
        { "id": "dimShade", "type": "fill", "content": { "gradient": {
          "start": { "x": 0.5, "y": 0, "color": "#00000022" }, "end": { "x": 0.5, "y": 1, "color": "#000000AA" } } } }
      ]
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `material` | Material | | Layers as in a view's `style.material` (fills, gradients, blur), written inline. Drawn instead of `color` |
| `color` | hex | `#000000` | The flat colour, used when there is no `material` |
| `opacity` | number | `0.4` | The dimming's opacity when it has faded in; the material's own alphas count too |
| `dismissOnTap` | boolean | `true` | A tap on the dimming closes the modal |

A material that is not a list of layers is ignored and the colour draws.

### Height from the content

> Since 0.7.27 on iOS and the web renderer. Android: planned. Older engines do not know
> `"content"` and open the card at the preset's height (a popup: 0.62 × its width).

`height: "content"` makes the card as tall as what the screen shows: a short message gets
a short card, a long list a tall one.

```json
{
  "type": "navigation",
  "nextScreen": "eventDetails",
  "transition": {
    "preset": "popup",
    "presentation": { "width": "90%", "height": "content", "maxHeight": "80%" }
  }
}
```

- The height is measured as a self-sizing list row is: the screen is laid out at the card's
  width and its constraints decide the height. Pin the last child to the screen's bottom
  (with the gap you want under it), as in a row template. Children pinned only by their top
  do not make the card taller. A child pinned only to the bottom (a button bar) counts: it is
  measured below the other children, with its bottom gap. The same holds for a sheet with
  `detents: ["content"]`.
- The card stops at `maxHeight` (default: the safe area less the margins). Longer content is
  cut off, unless it sits in a scroll view or a collection: such a view counts with the
  height of its content, then gets less room and scrolls.
- The card follows the content while it is open: when text, a hidden child or a list's data
  changes its height, the card moves to the new height as a sheet changes detent (a spring of
  about 0.4 s without bounce). Centred cards stay centred, `bottom` sheets keep their bottom.
- Works with every `align` and with an [anchored popup](#anchored-popup).
- A push inside the card (a `navigation` from the screen in it, its own navigation
  stack as in a sheet): the card takes the height of the screen on top. The push or pop
  moves the card to the new screen's height on the same spring while the screen slides
  in or out. Since 0.7.27 on the web renderer; iOS and Android planned (iOS: the card's
  `preferredContentSize` from the top screen, animated alongside the push).

### Anchored popup

Since 0.7.27. A sized modal with an `anchor` sits beside a component on the
screen or a tab of the tab bar instead of in the middle: a tip that explains a
button, a short menu under a field. A pointer can point at the anchor.

```jsonc
{ "type": "navigation", "nextScreen": "tasksTip",
  "transition": { "preset": "popup", "presentation": {
    "anchor": { "tab": "tasks" },              // or { "component": "addButton" }
    "edge": "top",                             // the card sits above the anchor
    "spacing": 6,
    "margin": 16,
    "width": 240, "height": 96,
    "corner": 16,
    "pointer": { "width": 18, "height": 9, "radius": 2 },
    "lift": true
  } },
  "onFailure": { "type": "updateVariable", "variableName": "tipShown", "value": false } }
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `anchor` | `{ component }` or `{ tab }` | | What the card points at: a component by its `id` (the topmost one drawn, when a list repeats it), or a tab of the tab bar on screen by its `id`. Both may be expressions, resolved in the action's scope |
| `edge` | `top` / `bottom` | `top` | Which side of the anchor the card sits on |
| `spacing` | number | 8 | Points between the anchor and the tip of the pointer (the card's edge without a pointer) |
| `margin` | number / object | 16 | The least distance from the card to the screen edges, inside the safe area. Without an anchor `margin` keeps its usual meaning and default (0) |
| `pointer` | `{ width, height, radius }` | none | A triangle from the card toward the anchor's middle: `width` of its base (16), `height` (8), `radius` rounding its tip (2). It is drawn in the card's own fill and casts the card's `shadow` with it |
| `lift` | boolean | `false` | The anchor is drawn above the dimming and can be tapped: the tap closes the popup (its screen's `disappear` event runs) and then goes on to the anchor (a tab is selected, the component's `tap` actions run). Only the anchor itself is lifted, its own shape and content as drawn when the popup opened; what is behind it (a bar's glass, the selection marker) stays dimmed |

Rules:
- `width` and `height` size the card as for any sized modal; `align` does not
  apply. The card is centred on the anchor, then moved inside the margins; the
  pointer keeps pointing at the anchor's middle but never enters the card's
  rounded corners.
- The pointer's room is part of the popup: the screen inside it is inset by the
  pointer's height on that side, like a safe area, so its content stays in the card.
- **The anchor must be on screen.** A component that is not drawn (hidden, in
  another tab, scrolled out of the screen) or a tab that is hidden or whose bar
  is not shown leaves the popup closed, logs a warning, and runs the action's
  `onFailure`.
- The anchor's place is measured when the popup opens. The popup does not
  follow the anchor if it moves later.
- A tab anchor of a bar drawn by a [component](components/tab-bar-screen.md)
  is the tab's equal share of the bar. To point at a part of such a bar, give
  that part an `id` and anchor the `component`.
- No new action: an anchored popup is a `navigation` with a modal transition.
  It closes the way every popup does: a tap on the dimming (`dismissOnTap`), a
  `dismiss` action, or a tap on a lifted anchor.

| Platform | Anchored popup |
|----------|----------------|
| iOS | Since 0.7.27 |
| Android | Planned |
| Web renderer | Since 0.7.27 |

---

## Shared-element transitions (zoom & composite)

A **shared-element** transition morphs individual *matched* elements from one
screen into their counterparts on the next — a thumbnail that grows into a
full-screen hero (SwiftUI-style zoom), or several elements that fly independently
into their new positions (composite). It is opted into with the **`shared`**
preset and needs **no element ids** in the transition itself.

### How matching works

Matching is by a **transition key declared on each component**, never by the
component's `id` (which stays free for state, layout, and analytics). A component
opts in by giving its `content.transition` an **element context**:

```jsonc
{
  "id": "hero-card", "type": "view",        // id is untouched
  "content": {
    "transition": {
      "key": "hero",          // matched across screens
      "morph": "frameFade",   // frame | fade | frameFade (default) | move | fly
      "fallback": "fade",     // fade (default) | slideTop | slideBottom | none
      "distance": 50,         // optional: points a slideTop / slideBottom part travels (0.7.27)
      "stagger": 0.04,        // optional: delay this element's morph (composite)
      "rank": 2,              // optional: place in its part group's list (composite parts, 0.7.27)
      "counted": false,       // optional: leave it out of the group sizes (composite parts, 0.7.27)
      "animation": { "cubicBezier": [0.2, 0.9, 0.1, 1], "duration": 0.5 }  // optional
    },
    /* … */
  }
}
```

At transition time the engine collects each screen's `[key → view]`, keeps the
keys present on **both** screens, and morphs each matched pair from the outgoing
element's frame to the incoming element's frame. **One** matched key reads as a
zoom; **several** matched keys read as a composite. The screen-level `from`/`to`
keyframes still animate the **backdrop** (the non-matched content) underneath.

The matched elements take no part in those keyframes: while the rest of the
arriving screen fades in and rises (a flow-over's `to.begin` of `opacity: 0` and a
100 point offset), its matched element stays fully shown on its own path, so the
outgoing render fading over it reads as one opaque card flying from its cell to its
place. An element nested in a container that draws something of its own (a
background, a border, a shadow) fades with that container. A key counts as present
once the arriving screen's `appear` actions have run: a key made from a variable
`appear` sets (`"{{'product-' + item.id}}"` with `item` copied from a parameter)
matches. Since 0.7.27 on the web renderer; iOS and Android: planned (the arriving
element still takes its screen's keyframe there).

> `content.transition` carries two kinds of context, told apart by the presence of
> `key`: on a **screen root** it is the screen's default `ScreenTransition`
> (above); on a **child component** it is this element-participation context.

### Authoring flow

Because matching is a plain key intersection, give each screen **unique** keys
(one `hero`). The natural pattern is to open a *source* screen first, then trigger
the *destination* — so each screen has exactly one element per key:

```jsonc
// app.json — opt in with the `shared` preset; no ids here
{ "id": "heroZoom", "type": "transition",
  "content": { "preset": "shared", "animation": { "id": "dramatic" } } }

// source screen: the element to zoom + a trigger to the destination
{ "id": "hero-card", "type": "view", "content": {
    "transition": { "key": "hero" },
    "actions": { "tap": { "type": "navigation", "nextScreen": "heroDest",
                          "transition": { "id": "heroZoom" } } } } }

// destination screen: the same key, full-screen
{ "id": "hero-card", "type": "view", "content": { "transition": { "key": "hero" } } }
```

The reverse (pop / dismiss) morphs the destination element back to the source
element automatically.

### `morph`, `fallback`, `stagger`, per-element timing

- **`morph`** — how the matched element's *appearance* transfers while its frame
  and corner radius interpolate. `frameFade` (default) **cross-dissolves** a render
  of the outgoing element (fading out on top) into the **real** incoming view
  (morphing into place underneath), so differing content/corners blend smoothly and
  there is no hand-off snap at completion. `fade` cross-dissolves **without** moving
  the frame — use it for co-located elements. `frame` slides a single opaque source
  render into place with **no** dissolve, revealing the real destination at the end
  — use it when source and destination are visually identical. A completed free drag
  (`interactive.follow: "free"`) flies the leaving element home the same way when the
  element it lands on has `frame` or `fly`: one opaque render, the real element shown
  when it lands (since 0.7.27 on the web renderer; with `frameFade` the render fades out
  over the real element as before).
  `move` (since 0.7.27) moves the element **centre to centre at one uniform scale**
  instead of stretching its frame: a render of the outgoing element flies to the
  incoming element's centre, passing from its own size to `scale` and fading out,
  while the real incoming element starts at the outgoing one's centre at `scale`,
  invisible, and lands on its own frame at full size and opacity. Each keeps its own
  shape and corners. Use it for elements that differ in shape (a round mark that
  becomes a wide pill), where `frameFade` would stretch the content.
  `fly` (since 0.7.27) flies a render of the outgoing element **centre to centre at
  its own size**, fully shown, and swaps in the real incoming element when it lands:
  no scaling and no cross-fade (UIKit's "replace when the animation ends"). The
  incoming element stays hidden until then. Use it for a title that moves into a
  differently sized title, where any frame morph would stretch the text and a
  cross-fade would show both. `scale` is not read. Earlier engines play `fly` as
  `frameFade`.
- **`scale`** — with `morph: "move"`, the uniform scale both elements pass through
  (default `1`, a pure move; `0.85` dips the cross-fade slightly). Read from the
  incoming element, like the other morph settings. Earlier engines play `move` as
  `frameFade`.
- **Corners** morph with the frame: the source render's corner moves from
  the source's to the destination's, and the real destination starts with the
  source's corner and ends with its own (20 to 0 squares off, 20 to 30 rounds
  further). Since 0.7.27; earlier the real destination kept its own corner,
  scaled with the frame.
- **`fallback`** — what happens to a keyed element with **no** counterpart on the
  other screen: `fade` (default), `slideTop` / `slideBottom` (fade + slide, 40 points
  or `distance`), or `none` (ride the backdrop).
- **`distance`** — points a `slideTop` / `slideBottom` part travels (since 0.7.27;
  default the transition's `parts.distance`, else 40).
- **`stagger`** — delays an element by N seconds inside the duration: it starts
  later and ends with the others (a fraction of the duration), so a composite plays
  element-by-element. It applies to a matched element's morph and to a part's fade or
  slide (the part's since 0.7.27), and wins over the `parts` order.
- **`rank`** and **`counted`** — where an unmatched element sits in the
  [composite parts](#composite-parts) order (since 0.7.27).
- **`animation`** — a lone hero may carry its **own** timing (any named curve,
  custom `cubicBezier`, or `spring`); for multi-element composites the
  transition-level `animation` drives and `stagger` orders the elements.

### Composite parts

> Since 0.7.27 on the web renderer. iOS and Android: planned. Older engines play
> every part over the whole duration at once and slide it 40 points.

A composite whose screens are built from a top part (titles, a field) and a bottom
part (the buttons) reads best when the leaving screen's parts go first and quickly,
and the arriving screen's parts follow one after another. `parts` on the `shared`
transition orders the keyed elements that have **no** counterpart (their
`fallback`); matched keys still morph from the start.

```json
{
  "preset": "shared",
  "animation": { "duration": 0.4, "spring": { "damping": 1 } },
  "parts": { "stagger": 0.015, "outPhase": 0.5, "distance": 50 }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `stagger` | number (s) | `0.015` | The step between parts |
| `outPhase` | number | `1` | The share of the duration the leaving screen's parts take (0 to 1) |
| `distance` | number (pt) | `40` | How far `slideTop` / `slideBottom` parts travel; an element's own `distance` wins |
| `order` | `insideOut` / `outsideIn` / `document` | `insideOut` | Which part of a group moves first |

A part's own look keeps changing under the composite: a part whose `isHidden` or `alpha` changes
while the transition runs (shown by an `appear` that waits 0.15 s) takes the new value, and the
composite's slide and fade multiply it. The web renderer before 0.7.27 put back the look the part
had when the transition started, so a part shown during it stayed hidden.

- The parts form three groups on each screen: `slideTop`, `slideBottom` and the
  rest (`fade`). Within a group the n-th part (from 1) starts `n × stagger` after
  the transition starts.
- `order` decides which part is first, by where the parts are on screen (their
  vertical centres): `insideOut` starts with the part nearest the middle of the
  screen and works outwards, so the top group runs from its lowest part up and
  the bottom group from its highest part down; `outsideIn` the other way (the
  top group from the top, the bottom group from the bottom edge); `document` in
  the order the screen lists them. The rest (`fade`) always keep the document
  order. `insideOut` is the default because the motion then spreads from the
  content towards the screen edges on both screens, the leaving parts clearing
  the middle first and the arriving ones filling it first, as composite screen
  transitions in UIKit apps are usually built. Since 0.7.27; before it, both
  groups ran in the document order (`document`).
- The leaving screen's parts fade out (and slide away) over `outPhase × duration`.
- The arriving screen's parts start after as many steps as the leaving screen's
  largest group has parts, then one step apart within their group, each over the whole
  duration. The step is never longer than the duration over the arriving screen's
  largest group.
- Each part moves on the transition's curve or spring, fitted into its own time. The
  transition lasts until its last part lands.
- An element's own `stagger` replaces its place in the order.
- A part inside another part of the same screen rides that part: only the outer one
  fades and slides, and what it contains goes with it, as UIKit moves the subviews of a
  view it animates. Animated as well, the inner one would fade twice (its opacity times
  its container's) and show late. A list that is a part keeps its keyed cells (keys for
  another transition's match) still inside it. Since 0.7.27 on the web renderer; before,
  both played.
- The pop plays the same rules from the popped screen to the one below.

**Declared order.** A screen can list its parts instead of leaving the order to
where they are drawn: an element's `rank` (a number) is its place in its
group's list, counted from the top of the screen, the way a screen keeps its
top and bottom components in a list. Once any part of a group has a `rank`,
`order` runs over the ranks instead of the vertical centres: `insideOut` starts
the top group at its highest rank and the bottom group at its lowest, `outsideIn`
the other way, `document` with the lowest rank. A group's unranked parts count as
listed after the ranked ones, in document order (so under `insideOut` they lead
the top group and close the bottom one). The rest (`fade`) run in rank order once
they have ranks. A rank orders only the element's own fade or slide: the same
key matched on another screen morphs from the start as usual, where a pinned
`stagger` would also delay its morph.

**Counted parts.** `counted: false` keeps a part in the order but leaves it out of
the group sizes: it does not lengthen the arriving parts' wait (the leaving
screen's largest group) or shorten the step (the arriving screen's largest
group). Use it for a keyed element that has a counterpart on other screens and
is a part only when it has none, so the screen's timing stays that of its own
parts whatever the other screen is:

```json
{ "key": "searchField", "fallback": "slideTop", "rank": 3, "counted": false }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `rank` | number | | The part's place in its group's list, from the top; with ranks, `order` follows them instead of the centres |
| `counted` | bool | `true` | `false`: in the order, out of the group sizes |

Since 0.7.27 on the web renderer; iOS and Android: planned. Earlier engines
ignore both and order the parts by their centres (0.7.27) or the document order.

`shared` also accepts `mode: "modal"`, `dimming`, and `interactive` like any other
preset. **Reduce Motion** collapses a shared transition to a plain cross-dissolve.

### Correctness

The morph is deliberately **asymmetric**, and that is what makes it robust. The
*outgoing* element is always fully painted on screen, so the engine lifts a
snapshot of it above both screens to fade and move out. The *incoming* element is
the **real view** — never a snapshot — given a transform that starts it at the
source frame and animates back to identity. So the destination is rendered live by
UIKit at every step: there is **no dependency on the incoming screen having
painted** (the cause of an intermittently blank destination), and the real view is
never rasterized or upscaled (so it stays sharp). The source snapshot fading out
over the real destination *is* the cross-dissolve; both follow the same morphing
frame, so the element reads as one object. On every completion path (success *and*
cancel) the snapshot is removed, the real views are unhidden, and all transforms
are reset to identity — a matched element is never left blank, translucent,
transformed, or duplicated.

---

## Reverse (dismiss / pop)

By default the dismiss/pop animation is the forward transition **played backwards**
(`"reverse": "auto"`). For an asymmetric exit, provide explicit keyframes:

```jsonc
{
  "preset": "slide",
  "reverse": {
    "from": { "begin": {}, "end": { "opacity": 0, "scale": 0.9 } },
    "to":   { "begin": {}, "end": {} }
  }
}
```

`from` is the screen that leaves (the popped or dismissed one), `to` the one revealed
under it; each goes from its `begin` to its `end`. A side left out is its forward
counterpart played backwards. For example, the screen below rises from 100 points
lower while it fades in, and the popped screen fades out where it is:

```json
"reverse": {
  "from": { "begin": {}, "end": { "opacity": 0 } },
  "to": { "begin": { "opacity": 0, "translate": { "x": 0, "y": 100 } }, "end": {} }
}
```

A finger-driven pop plays the reverse keyframes too, and in a `shared` transition the
matched elements still morph back.

**`reverse.animation`** (since 0.7.27) gives the pop or dismiss a button or a backdrop
tap starts its own timing: any [animation](animations.md), or `{ "id": … }`. It may be
the only field: then the keyframes are the forward ones played backwards. A finger-driven
pop keeps the `settle` rules. Older engines use the transition's `animation` both ways.

```json
{ "preset": "popup", "animation": { "duration": 0.4, "spring": { "damping": 0.75 } },
  "reverse": { "animation": { "duration": 0.4, "spring": { "damping": 1 } } } }
```

| Platform | Reverse keyframes | `reverse.animation` |
|----------|-------------------|---------------------|
| iOS | Yes | Planned |
| Android | Planned | Planned |
| Web renderer | Since 0.7.27 (earlier the forward ones played back) | Since 0.7.27 |

The screen that remains visible always rests at identity (full opacity, no
transform) — a transition never leaves a screen scaled, shifted, or faded.

---

## Routing (push vs modal)

The navigation **action** decides the route; the transition decides how it looks:

- No `presentation` (or `"push"`) → **push** onto the nav stack. The transition's
  forward keyframes play on push, reversed on pop/back.
- A modal `presentation` (`sheet`, `fullScreen`, …) → **system modal** with native
  animation (see [navigation.md](navigation.md#presentation-styles)).
- An action transition whose `mode` is `"modal"` → **custom modal** — the
  engine-driven transition replaces the system modal animation, with optional
  `dimming` and interactive swipe-to-dismiss.

---

## Interactive dismiss / pop

Set `interactive.enabled` to drive the dismiss (modal) or pop (push) with a pan
gesture. Drag toward the dismissal `edge`; lifting past `threshold` (fraction of
the screen) **or** above `velocity` (points/sec) completes, otherwise it eases
back.

```jsonc
{
  "preset": "cover",
  "mode": "modal",
  "dimming": { "color": "#000000", "opacity": 0.5 },
  "interactive": { "enabled": true, "edge": "bottom", "threshold": 0.3, "velocity": 700 }
}
```

**Feel.** While your finger is down the sheet tracks it **1:1** (linear), so the
card sits exactly under the gesture. On release it settles with a single, monotonic
**ease-in-out** over the rest of the `animation` duration (no spring overshoot — one
clean release). A dismiss or pop that a button or a backdrop tap starts is not
driven by a finger and plays the transition's own `animation`, spring included, as
the forward transition does. Up to 0.7.25 iOS settled it with the ease-in-out too.

**Settle.** `settle` in `interactive` sets how a finger-driven pop or
dismiss finishes once the finger lifts, and how a cancelled one returns:

```jsonc
"interactive": { "enabled": true, "edge": "bottom", "settle": { "duration": 0.15, "curve": "easeOut" } }
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `duration` | number | | Seconds for the rest of the way, whatever is left: a release at 90% and one at 20% both take this long |
| `curve` | string | `easeInOut` | `linear`, `easeIn`, `easeOut` or `easeInOut`, the [animation](animations.md) curve names |
| `cubicBezier` | number[4] | | A custom curve, as in an animation. Wins over `curve` |
| `spring` | object | | `{ "damping": 0.8 }`, 0 to 1: a [free drag](#free-drag) returns and flies home on this spring, over `duration` (the transition's own without it). Since 0.7.27; an edge drag ignores it |
| `finishDuration` | number | `duration` | Seconds a completed [free drag](#free-drag) takes to fly home, when it should differ from the return (a cancelled drag keeps `duration`). Since 0.7.27; an edge drag ignores it |

Without `settle` the release settles as described above: an ease-in-out over
the rest of the `animation` duration. A `settle` without `duration` keeps that
time and changes only the curve. `settle` does
not apply to a pop or dismiss that a button or a backdrop tap starts. Since
0.7.27; earlier engines ignore it.

**Sized sheets** (the `sheet`/`popup` presets, or any modal with a `presentation`
block anchored `bottom`/`top`) are driven from the *frame*, so dragging toward the
edge slides the card off 1:1, and dragging the *other* way **stretches** the sheet —
its far edge stays anchored while it grows with elastic resistance, so the
background fills and edge-pinned content (e.g. a bottom `Done` button) stays put.
It eases back to its resting size on release. Full-screen interactive transitions
rubber-band via transform instead (nothing to stretch).

For a custom interactive push, the engine installs its own screen-edge gesture and
disables the system swipe-back so the two never fight.

**Release.** When the transition writes `interactive`, a finger that lifts faster
than `velocity` toward the dismissal finishes the pop; faster than `velocity` the
other way cancels it; slower, it finishes past `threshold`. So
`"threshold": 0.5, "velocity": 200` finishes on a flick above 200 points a second, or
past half way below that. Since 0.7.27 a flick back cancels even past the threshold;
earlier engines finished it. Without `interactive` a pop follows the system's rule
(UINavigationController's back swipe): a flick either way decides, otherwise the pop
finishes only past half way.

How far and how fast are measured as UIKit's pan measures them: the distance counts
from where the drag began (past the touch slop of about 10 points, so a finger lifted
half the screen away from its touch-down has moved the screen a little less than half
way), and the speed is that of the last 0.1 s before the lift, so a finger held still
before lifting has none: it never finishes on speed, however fast it moved earlier.
The web renderer before 0.7.27 counted from the touch-down and kept a small speed from
a held finger, so a swipe held at half way finished where iOS cancels.

### Region

`interactive.region` (since 0.7.27) says where the finger may start a pop:

- `"edge"` (the default for a custom transition): at the leading edge.
- `"full"`: anywhere on the screen with a mostly horizontal drag toward the
  dismissal, except over a horizontal list or pager that can use the drag (as the
  [free drag](#free-drag) starts). A vertical drag scrolls as usual.

```json
"interactive": { "enabled": true, "region": "full", "threshold": 0.5, "velocity": 200, "settle": { "duration": 0.15, "curve": "easeOut" } }
```

Older engines start the pop at the edge. A free drag has its own start rules and
ignores `region`.

### Swipe transition

`interactive.transition` (since 0.7.27) is the transition a **finger-driven** pop plays
instead of this one: a composite or a cross-dissolve that pops with a plain slide when
the user swipes, and with its own keyframes from the back button. Any of the
[reference forms](#reference-forms): a preset name, `{ "id": … }` or inline fields.

```json
{
  "preset": "shared",
  "parts": { "stagger": 0.015, "outPhase": 0.5, "distance": 50 },
  "interactive": {
    "enabled": true, "region": "full", "threshold": 0.5, "velocity": 200,
    "settle": { "duration": 0.15, "curve": "easeOut" },
    "transition": { "preset": "slide", "animation": { "duration": 0.3, "spring": { "damping": 1 } } }
  }
}
```

- The finger moves the swipe transition's keyframes (its reverse ones when it has them).
- The release, `settle`, `region` and `threshold` / `velocity` stay this transition's;
  the swipe transition's own `interactive` is ignored, and so is a swipe transition
  inside it.
- A pop from a button or a `navigation` with `isBack` plays this transition, not the swipe's.
- With `follow: "free"` the card is the swipe: `transition` does nothing.

Older engines play the transition's own keyframes under the finger.

### Free drag

`"follow": "free"` lets the finger take a pushed screen anywhere on its way
back, the way a photo leaves a full-screen viewer. It works on the pop of a
`shared` or a `slide` push:

```json
{
  "preset": "shared",
  "animation": { "spring": { "damping": 0.85, "velocity": 0 }, "duration": 0.5 },
  "dimming": { "color": "#000000", "opacity": 0.3 },
  "interactive": {
    "enabled": true,
    "follow": "free",
    "scale": 0.6,
    "threshold": 0.3,
    "velocity": 600,
    "settle": { "duration": 0.45, "spring": { "damping": 0.8 } }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `follow` | string | `edge` | `edge`: the screen slides along the dismissal edge. `free`: it follows the finger on both axes |
| `scale` | number | `0.6` | The smallest the screen shrinks to, 0.2 to 1 |
| `rubberBand` | bool or number | | Rubber-bands the drag and the shrink: `true` is UIKit's coefficient `0.55`, a number from 0 to 1 its own. Without it the screen follows the finger 1:1 and shrinks linearly. Since 0.7.27 |
| `corner` | number | display's | The card's corner radius in points while it is dragged and flies, `0` for square corners. Without it the card takes the display's corners. Since 0.7.27 |
| `holdDimming` | bool | `false` | `true` keeps `dimming` at full strength while the finger drags (and while a cancelled drag returns); it fades only as the pop finishes, with the card's flight home. Without it the dimming lightens as the drag goes on. Since 0.7.27 |
| `cardBackground` | material | | A material (a styles reference such as `{ "id": "appBackground" }`, or a list of layers, as a view's `style.material`) drawn under the dragged screen inside the card, only while the finger has it, on its flight home and on a cancelled return. A pop a button starts draws none. Since 0.7.27 |

- The drag starts at the leading edge, or with a mostly horizontal drag
  toward the dismissal anywhere a horizontal list under the finger does not
  want it. A vertical drag scrolls as usual.
- The screen follows the finger: 1:1 toward the dismissal, with a rubber band
  the other way and vertically. It shrinks with the horizontal distance down
  to `scale`, takes the display's corners (or `corner`), and the screen below shows through
  `dimming` (black at 30% without one), lighter as the drag goes on: at half way it is
  half as dark. With `holdDimming` it stays at full strength under the finger and fades
  out only in the finish, over the flight home (a transition that draws its dimming
  as one view and animates it away only when the pop completes).
- `cardBackground` makes the card opaque where the screen is clear (over an
  [app background](navigation.md#app-background) the screens usually are): the
  material fills the card under the screen, with the card's corners, scale,
  offset and fade, from the moment the drag starts until the card has flown
  home or back. The screen itself stays clear, so a pop a button starts still
  uncovers the screen below as the leaving screen fades (it comes in with the
  progress `q`; an opaque leaving screen would hold it back to about `q·q`).
  Give the material to the screen only when the screen should be opaque at
  rest too.
- On a push (`mode: "push"`) the `dimming` belongs to this drag only: the push
  itself and a pop a button starts draw no dimming, and nothing dims the screen
  below while the pushed screen rests on it.
- Progress is the horizontal distance over the screen's width. Lifting the
  finger past `threshold`, or faster than `velocity` points a second toward the
  dismissal, completes the pop: each matched element flies from where it is in
  the card to its counterpart, and the rest of the card fades and shrinks into
  it. A `slide` push has no matched elements; its card fades and shrinks where
  it is.
- Otherwise the screen springs back to full size. Both take `settle`:
  its `spring`, its `duration` (`finishDuration` for the flight home when
  it has one), or its curve; without a settle a spring
  with damping 0.86 over the transition's duration (0.42 s on the way back).
  A spring over a duration settles within it, as
  `UIView.animate(withDuration:usingSpringWithDamping:)` does: a
  `{ "duration": 0.25, "spring": { "damping": 1 } }` settle is about
  three-quarters of the way after 75 ms and done at 0.25 s.
- The `from` and `to` keyframes do not play on a free pop: the card is the
  exit. A pop from a back button plays them as before.
- While the finger is down the tab bar stays hidden if the popped screen
  hides it (`hidesTabBar`): the screen below shows through the dimming without
  it, and the bar comes back only when the pop completes. A cancelled drag
  leaves it hidden. Since 0.7.27.

**Rubber band.** With `rubberBand` the screen resists the finger instead of
following it. With `rb(x, c, d) = (1 - 1 / (x·c / d + 1))·d`, the coefficient
`c`, `p` the progress (horizontal distance toward the dismissal over the
screen's width), `dx` and `dy` the finger's travel and `W` the screen's width:

- Scale: `s = 1 - rb(p, c, 1 - scale)`. It nears `scale` and never reaches it.
- Toward the dismissal: `tx = rb(dx, c, W)`.
- The other way: `tx = -rb(abs(dx), c, 100)`, never more than 100 points.
- Vertically: `ty = rb(abs(dy), c, 200)` with the sign of `dy`, never more than 200 points.

The offset is taken after the scale: the card's centre moves `s·tx`, `s·ty`.
`"scale": 0.4, "rubberBand": 0.55` gives `s = 1 - rb(p, 0.55, 0.6)`, the
curve of a native zoom's drag-to-dismiss.

```json
"interactive": { "enabled": true, "follow": "free", "scale": 0.4, "rubberBand": 0.55, "threshold": 0.3, "velocity": 600 }
```

```json
"interactive": { "enabled": true, "follow": "free", "holdDimming": true, "threshold": 0.5, "velocity": 200, "settle": { "duration": 0.25, "finishDuration": 0.125, "spring": { "damping": 1 } } }
```

A clear screen over the app background, dragged as an opaque page:

```json
"interactive": { "enabled": true, "follow": "free", "holdDimming": true, "cardBackground": { "id": "appBackground" }, "threshold": 0.5, "velocity": 200 }
```

Android plans it (platforms.md). Earlier engines ignore `follow` and pop
from the edge; engines before 0.7.27 ignore `holdDimming` and lighten the
dimming with the drag, and ignore `cardBackground` (a clear screen's card shows
the dimmed screen below through it).

---

## Registry

Define reusable transitions once in `app.json`, reference them by pointer
anywhere — exactly like the [`animations` registry](animations.md#registry). A
registry transition can reference an animation by pointer too.

```jsonc
{
  "animations": [
    { "id": "smooth", "type": "animation", "content": { "duration": 0.45, "cubicBezier": [0.2, 0.8, 0.2, 1.0] } }
  ],
  "transitions": [
    { "id": "slideTrans", "type": "transition",
      "content": { "preset": "slide", "edge": "trailing", "animation": { "id": "smooth" } } },
    { "id": "coverModal", "type": "transition",
      "content": { "preset": "cover", "mode": "modal",
                   "dimming": { "color": "#000000", "opacity": 0.5 },
                   "interactive": { "enabled": true } } }
  ],
  "defaultTransition": { "id": "slideTrans" }
}
```

```jsonc
// referenced at a navigation action
{ "type": "navigation", "nextScreen": "detail", "transition": { "id": "slideTrans" } }
```

---

## Accessibility

When **Reduce Motion** is enabled, every custom transition automatically degrades
to a short cross-dissolve. Authors don't need to special-case it.

---

## Example

The **Screen Transitions** example app (`TestExamples/apps/TransitionGallery`)
exercises every preset, a fully custom keyframe transition, a screen-level
default, the `system` passthrough, instant `none`, and an interactive
swipe-to-dismiss cover modal. It also includes two **shared-element** demos: a
**hero zoom** (`heroSource` → `heroDest`, a card that grows to full screen with a
custom cubic-bézier curve) and a **composite** (`compositeSource` →
`compositeDest`, three elements morphing independently with staggered timing) —
each destination offering *back to source* (pop) and *back to list* (pop-to-root).

See also: [navigation.md](navigation.md) · [animations.md](animations.md) · [actions.md](actions.md)
