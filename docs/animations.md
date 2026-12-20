# Animations

The `animation` primitive describes how a property change should transition over time. It drives:

- **State transitions** — every `state.animation` field on a `StatefulContent` view (button, view, etc.). When the component moves between states (touchDown → "pressed", focus, hover, …), the runner uses this descriptor to animate **alpha, transform, and material layers** (gradient fill, shadow, outline, cornerRadius) under one synchronized transition.
- **Per-property variable changes** *(parsing only — runtime hookup pending)* — properties driven by `{{expression}}` values can declare an `animation` next to the `value` so future variable mutations animate.
- **Default press feedback** — buttons without explicit `states` use a built-in animation as touch-down/up feedback.
- **Screen transitions** — the [transition](transitions.md) system reuses this primitive for the timing of screen-to-screen animations.

The same primitive shows up everywhere — one schema, one runner, one mental model.

## Anatomy

```jsonc
{
  "duration": 0.15,                 // seconds, required
  "delay": 0,                       // seconds, optional, default 0
  "options": ["beginFromCurrent"],  // optional, see Options

  // Timing — supply at most one of `curve`, `cubicBezier`, or `spring`.
  // If you pass several, precedence is: spring > cubicBezier > curve.
  "curve": "easeOut",               // linear | easeIn | easeOut | easeInOut
  "cubicBezier": [0.25, 0.1, 0.25, 1.0],
  "spring": { "damping": 0.8, "velocity": 0.9, "mass": 1.0, "stiffness": 100 }
}
```

| Field | Type | Notes |
|-------|------|-------|
| `duration` | `Number` | Seconds. Required. UIView's spring API requires a duration even though a true spring runs until rest. |
| `delay` | `Number` | Seconds. Default `0`. |
| `options` | `[String]` | See [Options](#options). |
| `curve` | `"linear" \| "easeIn" \| "easeOut" \| "easeInOut"` | Named easing. |
| `cubicBezier` | `[x1, y1, x2, y2]` | Custom cubic-bezier control points. |
| `spring` | `{ damping, velocity, mass?, stiffness? }` | See [Spring](#spring). |

### Options

| Value | Effect |
|-------|--------|
| `beginFromCurrent` | Maps to `UIView.AnimationOptions.beginFromCurrentState` so a re-press during a release picks up the in-flight presentation values. |
| `allowUserInteraction` | Permits touch input during the animation. |
| `repeat` | Loops the animation forever. See [Repeating animations](#repeating-animations). |
| `autoreverse` | Plays back in reverse after each forward pass. |

State-driven animations always run with `beginFromCurrentState` and `allowUserInteraction` added on top of whatever you specify in `options` — re-pressing during settle should always feel right. You don't need to pass them.

### Spring

| Field | Default | Notes |
|-------|---------|-------|
| `damping` | `0.85` | Damping fraction in `[0, 1]`. Lower = bouncier. Maps to `usingSpringWithDamping:` for view animations. |
| `velocity` | `0` | Initial velocity. Positive values continue the gesture's direction. |
| `mass` | *unset* | Optional. When provided, the runner uses `UIViewPropertyAnimator` with `UISpringTimingParameters(mass:stiffness:damping:initialVelocity:)`. |
| `stiffness` | *unset* | Optional. Required alongside `mass`. |

Most authors only need `damping` and `velocity`. The standard recipe for a settle is `{ damping: 0.8, velocity: 0.9 }`.

A `damping` spring (no `mass` / `stiffness`) settles within `duration`, as
`UIView.animate(withDuration:usingSpringWithDamping:)` picks it: the stiffness puts the motion within
0.001 of its end when the duration runs out. With ω the spring's angular frequency and ζ the damping,
that is `e^(-ζωt) / √(1 - ζ²) = 0.001` below damping 1 and `(1 + ωt)·e^(-ωt) = 0.001` at 1
(`ωt = 9.23`). A 0.4 s spring with damping 1 is half way at 73 ms and 90 % there at 168 ms; 0.5 s
with damping 0.9 at 92 and 198 ms. Measured on iOS 26.5 (a 0.4 s, damping 1 transition: ω 23-25). The
web renderer before 0.7.27 used `ζωt = 7.82` for every damping, which made damping-1 springs about
20 % slow (90 % at 199 ms for the 0.4 s one).

## State Transitions

Each `state.animation` describes how the component animates **into** that state. Pair `pressed` with a snappy ease-out and `normal` with a longer settle so the press feels reactive but the release feels smooth:

```json
{
  "type": "view",
  "content": {
    "triggers": { "touchDown": "pressed", "touchUp": "normal" },
    "defaultStateName": "normal",
    "states": {
      "normal": {
        "style": { "alpha": 1.0, "material": [...] },
        "animation": {
          "duration": 0.4,
          "spring": { "damping": 0.8, "velocity": 0.9 }
        }
      },
      "pressed": {
        "style": { "alpha": 0.85, "material": [...] },
        "animation": {
          "duration": 0.15,
          "curve": "easeOut"
        }
      }
    }
  }
}
```

What animates during a state transition:

- `alpha`, `transform` (UIView)
- Gradient fill colors and locations (CAGradientLayer)
- `shadowColor`, `shadowRadius`, `shadowOffset`, `shadowOpacity`
- Outline `strokeColor` (when only the color changes — `lineWidth` / `position` changes still recreate the layer)
- `cornerRadius`

All run under one duration so the visual change reads as a single coordinated event. See [states.md](states.md) for the trigger / child-state model.

A state without `animation` applies at once (no transition). Going back to the base look,
when no state is in force (the state's name is cleared, or names a state that `states` does
not have), runs 0.2 s easeInOut. This holds for touch triggers, `childStates` and a
`defaultStateName` expression alike (iOS `StateManager`; web since 0.7.27 for alpha).

## Reusable Registry

Define named animations once at the app level and reference them from anywhere:

```jsonc
// app.json
{
  "title": "MyApp",
  "navigation": { /* … */ },
  "animations": [
    {
      "id": "fastPress",
      "type": "animation",
      "content": { "duration": 0.15, "curve": "easeOut" }
    },
    {
      "id": "settle",
      "type": "animation",
      "content": {
        "duration": 0.4,
        "spring": { "damping": 0.8, "velocity": 0.9 }
      }
    }
  ]
}
```

Reference by id — same `Pointer` form as [styles](styles.md):

```json
{
  "states": {
    "pressed": { "animation": { "id": "fastPress" } },
    "normal":  { "animation": { "id": "settle"    } }
  }
}
```

The engine resolves pointers at decode time using the registry from `app.json`. A pointer that doesn't exist in the registry is preserved as-is and falls back to instantaneous at runtime.

## Per-Property Animations

Property values that drive animatable view properties accept an optional `animation` describing how variable changes should transition. Both shapes parse — wrap when you want the change to animate, leave it bare otherwise:

```json
{
  "properties": {
    "transformTranslateX": {
      "value": "{{ x }}",
      "animation": { "duration": 0.2, "curve": "easeOut" }
    },
    "alpha": {
      "value": "{{ visible ? 1 : 0 }}",
      "animation": { "id": "settle" }
    }
  }
}
```

```json
{
  "properties": {
    "transformTranslateX": "{{ x }}"
  }
}
```

### Where it works today

| Component | Animatable expression-driven properties |
|---|---|
| `view` | `transformScale`, `transformTranslateX`, `transformTranslateY`, `transformRotation`, `alpha`, `backgroundColor` |
| `image` | `transformScale`, `transformTranslateX`, `transformTranslateY`, `transformRotation`, as on a `view` (since 0.7.27 on the web renderer; iOS planned, where an image ignores them) |
| every component (`label`, `button`, `icon`, `image`, `stackView`, `scrollView`, `collection`, …) | `alpha`, `transformScale`, `transformTranslateX`, `transformTranslateY`, `transformRotation`, as on a `view`: bare or wrapped with an `animation`, the same legacy timings, `repeat` loops (since 0.7.27 on the web renderer; iOS and Android planned, where only a `view` reads them) |
| every component | `isHidden` (see [Animated visibility](#animated-visibility)) |
| `label` | `backgroundColor` |
| `icon` | `tintColor`, `backgroundColor` |
| `shape` | `progress` |

### Precedence

When a variable change fires and the property is animatable, the runtime picks an `Animation.Inline` to drive `AnimationRunner.run` in this order:

1. **Per-property `animation`** wrapped on the property value — wins when present. Pointer references resolve at decode time against the app-level `animations` registry.
2. **Legacy fallback** — preserves bit-for-bit historic behavior so existing screens animate exactly as before:
   - `transformScale` / `transformTranslateX` / `transformTranslateY`: `0.3s spring (damping 0.75, velocity 0.3)`
   - `transformRotation` and `isHidden`: instantaneous
   - `alpha`: `0.25s easeOut`
   - `shape.progress`: derived from the legacy `animationDuration` + `animationCurve` siblings on the same Properties object
   - All other color/visual properties: instantaneous (matches what they did before)

So a label, an icon or a stack that fades and slides in with a spring (the `UIView.animate` of a
label's `alpha` and `transform` in a source app) takes the properties itself, with no wrapper view:

```json
{
  "type": "label",
  "content": {
    "properties": {
      "text": "Saved",
      "alpha": { "value": "{{shown ? 1 : 0}}", "animation": { "duration": 0.5, "spring": { "damping": 0.8, "velocity": 0 } } },
      "transformTranslateY": { "value": "{{shown ? 0 : 12}}", "animation": { "duration": 0.5, "spring": { "damping": 0.8, "velocity": 0 } } }
    }
  }
}
```

The component's box takes them: a stack fades with everything in it. When a component has both
`properties.alpha` and `style.alpha`, the property wins, as on a view.

Per-property animation also takes precedence over the active state animation. Rationale: an author who attached a descriptor to *this property* expects it to win over a generic state transition.

### First apply

The first time a property gets a value (component initialization, or first time a `dynamicBackgroundView` is added) is always **instantaneous** regardless of the descriptor — there's no meaningful "from" value to animate from. Subsequent variable-driven changes use the descriptor. The exception is a `repeat` animation, which starts its loop on the first apply (see [Repeating animations](#repeating-animations)).

### Notes

- A bare `isHidden` (no `animation`) still applies at once.
- `delay` counts on every per-property animation: the change waits that long, then moves
  (`transformTranslateX`, `alpha`, `isHidden`, live layout constants, `shape.progress`). The web
  renderer ignored it before 0.7.27 except on state animations and `shape.progress`.
- A `style` value (`style.alpha`, a colour) that changes because a variable changed applies at once
  unless a state's animation drives it (App8 iOS `bindStyle(_:animation:)`). The web renderer before
  0.7.27 faded every other `style.alpha` change over 0.6 s, so a row's alpha read from a scroll
  offset lagged the scroll and a value set by `appear` faded in.
- Layout-driving expressions (`width` / `height`) are not animatable through this path — they need a separate layout-transition API.

### transformRotation

`view.properties.transformRotation`: degrees, clockwise, about the view's centre. A number or an expression, bare or wrapped with an `animation`. It composes with the other transform properties and with `style.transform` as translate, then rotate, then scale (iOS `CGAffineTransform(translationX:y:).rotated(by:).scaledBy(x:y:)`, Android `graphicsLayer { translationX; translationY; rotationZ; scaleX; scaleY }`, web `translate() rotate() scale()`). An animated change takes the shortest path only when the author writes it: the value interpolates numerically, so `0 → 180` turns clockwise and `180 → 0` turns back. A full turn turns too: `0 → 360` spins once (since 0.7.9 on iOS, which stood still before because the start and end transforms are equal).

A disclosure chevron that turns as its row opens:

```json
{
  "id": "chevronTurn",
  "type": "view",
  "content": {
    "properties": {
      "transformRotation": {
        "value": "{{ includes(openRows, 'shipping') ? 180 : 0 }}",
        "animation": { "duration": 0.3, "cubicBezier": [0.33, 1, 0.68, 1] }
      }
    },
    "children": [
      { "id": "chevron", "type": "icon", "content": { "properties": { "type": "symbol", "name": "chevron.down" } } }
    ]
  }
}
```

### Repeating animations

> Since 0.7.9 on iOS, Android and the web renderer. Engines up to 0.7.8 play
> a `repeat` once on the web, and an iOS rotation by a full turn does not move.

A per-property `animation` with `"options": ["repeat"]` loops from the
property's start value to its value, then starts over, for as long as the
property keeps that value. With `autoreverse` it goes back and forth instead.

- **Start value.** On a change, the previous value. On the first apply, and
  whenever the view is set up again (a reused collection cell, a screen built
  again), the property's rest value: `0` for `transformRotation`,
  `transformTranslateX` and `transformTranslateY`, `1` for `transformScale` and
  `alpha`. So a value that is already set when the view appears still loops: a
  sticker with `"transformRotation": { "value": -360, "animation": { "duration": 10, "curve": "linear", "options": ["repeat"] } }`
  spins from the start, and an expression such as `{{spin ? -360 : 0}}` spins
  once `spin` turns true.
- **Rotation is an angle.** A rotation interpolates the angle in degrees, not the
  transform, so a full turn (`0 → -360`, `0 → 720`) spins instead of standing still
  (the start and end transforms are the same).
- **Always running while visible.** The loop runs whenever the view is on screen:
  after a cell is reused or scrolled away and back, after a tab switch, under and
  after a sheet, and after the app returns from the background. A loop that was
  stopped by the platform restarts from its start value. Loops on views off
  screen may be paused to save power.
- **Stopping.** A change to a value without `repeat` (or to a bare value) stops
  the loop and animates (or jumps) to the new value. A rest-value loop (`0 → 0`)
  does nothing.
- **A number or an expression.** `"value": -820` and `"value": "-820"` are the
  same, wrapped or bare, for every property here. (iOS up to 0.7.26 dropped a
  number for `transformTranslateX`, `transformTranslateY`, `transformScale` and
  `alpha`, so a constant loop written with a number stood still.)
- Repeat applies to the per-property `animation` of `transformRotation`,
  `transformTranslateX`, `transformTranslateY`, `transformScale` and `alpha`.
  State transitions ignore `repeat`.

A ticker that scrolls a 1200 pt strip forever (for text, `scrollView.autoScroll`
is usually simpler):

```json
{
  "transformTranslateX": {
    "value": -1200,
    "animation": { "duration": 30, "curve": "linear", "options": ["repeat"] }
  }
}
```

### Animated visibility

`properties.isHidden` on any component accepts the wrapped form. When its value changes after the first apply, the change animates with the descriptor; the bare form keeps applying at once.

```json
{
  "id": "shippingBody",
  "type": "view",
  "content": {
    "properties": {
      "isHidden": {
        "value": "{{ !includes(openRows, 'shipping') }}",
        "animation": { "duration": 0.3, "cubicBezier": [0.33, 1, 0.68, 1] }
      }
    },
    "children": [ … ]
  }
}
```

**In a `stackView`** (an arranged subview, the disclosure / accordion case) the change is one animated layout pass, as UIKit does with `UIView.animate { view.isHidden = …; view.alpha = …; root.layoutIfNeeded() }`:

- The component's size along the stack axis grows from 0 to its laid-out size when it appears, and shrinks to 0 when it disappears; the stack's spacing around it grows or shrinks with it.
- Every frame that changes as a consequence moves and resizes on the same curve and duration: the siblings after it, the stack, its ancestors, the content size of an enclosing scroll view, and views constrained to any of them. Nothing jumps to its final place first.
- The component's content is laid out at its final size from the first frame and clipped to the component's animating bounds, so it is revealed (or covered) by the moving edge rather than squeezed; there is no overlap with the views after it.
- Alpha fades on the same timing: 0 → 1 while appearing, 1 → 0 while disappearing. At the end of a disappearance the component is hidden (not drawn, no touches, no space), exactly as with the bare form.
- A new change while one is running starts from the current, in-flight state (`beginFromCurrent`), so tapping a row twice quickly reverses smoothly.

**Elsewhere** (not an arranged subview) it keeps its frame either way, as a hidden view does: the change is an alpha cross-fade (1 → 0 then hidden, or shown at 0 → 1).

Shared by all renderers:

- The first apply (the screen appearing, a cell being bound or reused for another item) is instantaneous: a section that starts open is open, without an animation.
- Reduce Motion: the change applies at once.
- The component's own `alpha` (style or property) is the value it fades to; an animated `alpha` property on the same view keeps its own timing.
- Touches go to the component from the moment it starts appearing and stop the moment it starts disappearing.
- Scroll position: the content above the component does not move; a scroll view that would be scrolled past its new end (the last section closing at the bottom) animates its offset back inside on the same curve, without a bounce.

For a disclosure row, give the body, the chevron and anything else that follows the same state one shared descriptor, usually a cubic ease-out of about 0.3 s (`"cubicBezier": [0.33, 1, 0.68, 1]`): the content below, the body's fade and the chevron's turn then move as one.

## Flight

A `flight` action lifts a picture of a component off the screen and animates it, above
everything else on the screen, to another component's frame, or in place (a tilt, a lift, a
fade); then the picture is removed. It is how an app shows a card's cover flying into a tab,
or a fulfilled card's cover lifting off a grid, without a screen change. The fields are in
[actions.md](actions.md#flight).

<!-- @dsl-skip: iOS planned (0.7.27) -->
```json
{
  "type": "flight",
  "from": "wishCover",
  "to": "profileTabIcon",
  "duration": 0.6,
  "curve": "easeIn",
  "scaleTo": 0.5,
  "rotateTo": { "min": -8, "max": 8 },
  "opacityTo": 0.4,
  "hideSource": true,
  "onComplete": [{ "type": "updateVariable", "variableName": "badge", "value": "{{badge + 1}}" }]
}
```

- **The picture** is the component as drawn at the moment the action runs (iOS
  `snapshotView(afterScreenUpdates: false)`), at its frame on the screen (iOS
  `convert(bounds, to: window)`), in a layer above the screen, its bars and its sheets
  (iOS: the window). Its own alpha is not part of it: the picture starts at full opacity
  (a stand-in at alpha 0 flies as it would look shown) and ends at `opacityTo`. It takes no
  touches; the screen under it keeps working.
- **Inside a list** `from` is the instance in the item that ran the action: the tapped
  card's own cover, not the first cover of the list. Elsewhere it is the one component with
  that `id` drawn on the screen. A `to` component is looked up the same way, nearest `from`.
  A hidden instance is skipped: one under `isHidden` (also while it fades out), inside a
  hidden view, or a copy a list keeps out of sight. An instance at alpha 0 (itself or a view
  around it) is laid out and counts, after the seen ones: with a seen instance of the same
  `id` that one is used, else the alpha 0 one. So an invisible stand-in can be a waypoint:
  one flight lands on it, and another, run from its `onComplete`, lifts off from it.
- **Under a sheet**: `from` and `to` are looked up on the screen that runs the action, then
  on the screens drawn under it, the nearest first: a sheet's button can fly a card of the
  screen the sheet was presented from. There the instance is the one in the item last
  touched on that screen (the card whose menu opened the sheet).
- **Where it lands**: with `to` a component, the picture's centre moves onto that
  component's centre and it scales to fit inside its frame with its aspect kept (a 160 × 200
  cover flying to a 40 × 40 icon ends 32 × 40); `scaleTo` multiplies that. With `to` a frame
  (`{ x, y, width, height }` in screen points) the same. Without `to` it stays at its own
  frame and only `scaleTo`, `rotateTo` and `opacityTo` change.
- **Corners**: the picture is drawn with the source's corner radius and lands with
  `cornerRadiusTo` (points, as drawn on the screen); without it, with `to` a component, with
  that component's corner radius, else its own. The radius changes on the same curve as the
  rest (a square cover landing on a round avatar rounds as it shrinks).
- **Path**: straight by default. `path: { "control": { "x", "y" } }` flies along a curve
  (a quadratic Bézier) whose control point is that offset, in points, from the midpoint of
  the straight path: `{ "x": 0, "y": -120 }` arcs up on the way.
- **Timing**: `duration` (seconds, default `0.4`), `delay`, and `curve`, `cubicBezier` or
  `spring` as in [Anatomy](#anatomy), on the action itself or as an `animation` descriptor
  (inline or `{ "id" }` from the [registry](#reusable-registry)). Transform and opacity run
  on one curve.
- **Ranges**: `scaleTo` and `rotateTo` take a number or `{ "min", "max" }`; a range is drawn
  once per run (a decimal between them). With `seed` (an integer) the draws come from the
  same seeded generator as [`random`](variables.md#random), so every run looks the same;
  without it they come from the system's generator (or the host's fixed seed for tests).
  An expression such as `"{{random(-8, 8)}}"` works too.
- **The source**: `hideSource: true` hides the component itself while its picture flies (it
  keeps its space and takes no touches) and shows it again when the picture is removed.
  Without it both are seen.
- **After it lands** the picture is removed and `onComplete` runs. The rest of the action
  list does not wait for the flight; put what must follow it in `onComplete`. When the screen
  leaves during the flight, the picture still lands and is removed, and `onComplete` does
  not run.
- Reduce Motion: the picture goes straight to its end and is removed after `delay`.
- A `from` that is not laid out on the screen, or hidden: nothing flies (a warning) and
  `onComplete` does not run. A `to` component that is not drawn: it flies in place.

Platforms: web since 0.7.27; iOS and Android planned (iOS: a snapshot view in the window,
`UIView.animate` of its center, bounds-fitted transform and alpha, removed in the
completion). Earlier engines skip the action.

## Defaults

| Situation | Behavior |
|-----------|----------|
| No `animation` on a state | Instantaneous transition. |
| No `states` on a button | Built-in press-feedback animation (~150ms ease-out). |
| `curve: "spring"` (legacy, no parameters) | Spring with `damping: 0.85`, `velocity: 0`. |
| Reduce Motion enabled (system setting) | All animations collapse to instantaneous. |
| Animation pointer fails to resolve | Instantaneous + warning. |

## Quick Reference

```json
// Snappy press feedback
{ "duration": 0.15, "curve": "easeOut" }

// Bouncy settle on release
{ "duration": 0.4, "spring": { "damping": 0.8, "velocity": 0.9 } }

// Custom timing curve
{ "duration": 0.3, "cubicBezier": [0.25, 0.1, 0.25, 1.0] }

// Critically damped layout settle
{ "duration": 0.5, "spring": { "damping": 1.0, "velocity": 0 } }

// Linear, kept simple
{ "duration": 0.2, "curve": "linear" }
```
