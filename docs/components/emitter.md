# Emitter

A particle emitter: a burst of confetti for a celebration, or a steady stream of
particles (snow, sparkles). The particles are small coloured shapes that leave a
point or the top edge, fly at a speed and an angle, fall under gravity, spin and
fade at the end of their lives. The emitter draws nothing else and takes no
touches: lay it over the content it celebrates.

> Since 0.7.27 in the web renderer. iOS (`CAEmitterLayer`) and Android are
> planned. Earlier engines draw nothing in its place.

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.fire` | any/expression | | Each new truthy value starts one burst (see [Firing](#firing)). E.g. `"{{celebrateAt}}"` |
| `properties.isEmitting` | [boolean](../variables.md#boolean-coercion)/expression | `false` | While true, particles keep coming; when it turns false no new ones are born and those in the air finish their lives |
| `properties.shapes` | array of Shape | `["rectangle"]` | The shapes particles take; each particle picks one |
| `properties.colors` | array of colors | six system colours | The colours particles take ([colors](../styles.md)); each particle picks one |
| `properties.birthRate` | number | `100` | Particles born per second (at most 2000) |
| `properties.duration` | number | `0.25` | Seconds one burst keeps emitting |
| `properties.lifetime` | number | `2.5` | Seconds a particle lives |
| `properties.lifetimeRange` | number | `0.5` | Each particle's lifetime varies by up to this, either way |
| `properties.velocity` | number | `300` | Start speed, points per second |
| `properties.velocityRange` | number | `100` | Each particle's speed varies by up to this, either way |
| `properties.angle` | number | `0` | Direction particles leave in, degrees: `0` up, `90` right, `180` down, `-90` left |
| `properties.spread` | number | `30` | Each particle's direction varies by up to this many degrees, either way |
| `properties.gravity` | number | `400` | Downward acceleration, points per second squared (negative: upward) |
| `properties.size` | number | `8` | A particle's size in points (the long side of a rectangle) |
| `properties.sizeRange` | number | `3` | Each particle's size varies by up to this, either way |
| `properties.spin` | number | `180` | Rotation speed, degrees per second |
| `properties.spinRange` | number | `360` | Each particle's spin varies by up to this, either way |
| `properties.fadeOut` | number | `0.5` | Seconds over which a particle fades out at the end of its life |
| `properties.source` | `point` / `line` | `point` | Where particles are born: the emitter's centre, or anywhere along its top edge |
| `properties.seed` | integer | `0` | The random seed: the same seed gives the same particles (see [Same picture every time](#same-picture-every-time)) |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility). A hidden emitter starts no burst |

Particles are clipped to the emitter's frame: give it the area the particles may
fill, often the whole screen (`"layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 }`).

## Shape Values

| Value | Particle |
|-------|----------|
| `rectangle` | A rectangle half as high as wide (default) |
| `square` | A square |
| `circle` | A dot |
| `triangle` | A triangle |
| `strip` | A thin strip, a quarter as high as wide (streamers) |

## Firing

`fire` starts bursts. Each time its value changes to a new truthy value (not
`false`, `0`, `""` or null), one burst begins: it emits `birthRate` particles a
second for `duration` seconds, and is over when its last particle dies. An
emitter that appears with a truthy `fire` bursts once at once. A timestamp makes
a good value, as each write is new:

```json
{ "type": "updateVariable", "variableName": "celebrateAt", "value": "{{now()}}" }
```

Bursts may overlap. `isEmitting` is for an effect that lasts (snow while a
screen is shown); both may be used on one emitter.

Reduce Motion (the system setting, `prefers-reduced-motion` on the web): the
emitter draws nothing.

## Same picture every time

Each particle's path is a fixed function of `seed`, the burst's number on this
emitter (0 for the first) and the time since its burst began: no step-by-step
simulation. So two runs that fire at the same moment draw the same particles,
and a capture that freezes the clock (atlas `freeze`) holds exactly the frame it
stopped at. Engines draw the particles from their own random sequence, so iOS
and the web give the same kind of burst from one spec, not the same pixels.

## Example

A confetti burst from the top edge when an order succeeds:

```json
{
  "type": "emitter",
  "id": "orderConfetti",
  "content": {
    "layout": { "leading": 0, "trailing": 0, "top": 0, "bottom": 0 },
    "properties": {
      "fire": "{{celebrateAt}}",
      "source": "line",
      "shapes": ["rectangle", "strip", "circle"],
      "colors": ["#FF3B30", "#FFCC00", "#34C759", "#007AFF"],
      "birthRate": 160,
      "duration": 0.4,
      "velocity": 120,
      "velocityRange": 80,
      "angle": 180,
      "spread": 25,
      "gravity": 300,
      "lifetime": 3,
      "seed": 7
    }
  }
}
```

A burst from a point (a button's centre) shooting up and falling back: put a
small emitter over the point, `source` `point`, `angle` `0`, `spread` `40`,
`velocity` `450`, `gravity` `600`, and give it room to draw (an emitter as large
as the area the particles cross).

## Platform notes

- iOS (planned): a `CAEmitterLayer` (`emitterShape` `.point` or `.line`, one
  `CAEmitterCell` per shape and colour, `birthRate` set for `duration` seconds
  per burst, `seed`), `masksToBounds` on the emitter's view.
- Web: a canvas the size of the emitter, redrawn each frame while particles
  live.
