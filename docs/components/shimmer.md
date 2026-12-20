# Shimmer

A skeleton-loading container that sweeps a shimmering gradient across its children while content is loading. Wrap placeholder shapes in a shimmer to show the *shape* of upcoming content instead of a bare spinner.

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.isAnimating` | [boolean](../variables.md#boolean-coercion)/expression | `false` | Whether the shimmer sweep is active. Accepts an expression, e.g. `"{{isLoading}}"` |
| `properties.duration` | number | `1.5` | Seconds for one shimmer pass |
| `properties.direction` | Direction | `leftToRight` | Sweep direction |
| `properties.target` | `box` / `content` | `box` | What the sweep lights: the whole box, or only the children's own pixels. See [Target](#target). Since 0.7.27 |
| `properties.effect` | `highlight` / `fade` | `highlight` | How the sweep shows: a white band, or the children fading out in a moving band. See [Effect](#effect). Since 0.7.27 |
| `properties.curve` | `linear` / `easeIn` / `easeOut` / `easeInOut` | `linear` | The band's pace over one pass ([animations.md](../animations.md) curve names). Since 0.7.27 |
| `properties.bandWidth` | number | `1` | `fade`: the band, from where the fade starts to where it ends, as a share of the shimmer's width (height for `topToBottom`). Since 0.7.27 |
| `children` | Component[] | | Placeholder components the shimmer is applied over |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | | Hide component; see [Visibility](../components.md#visibility) |

## Direction Values

| Value | Sweep |
|-------|-------|
| `leftToRight` | Left → right (default) |
| `rightToLeft` | Right → left |
| `topToBottom` | Top → bottom |

## Target

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> light the whole box.

`box` (default) sweeps the band across the whole shimmer, the empty space between
the placeholders included. `content` lights only the children's own pixels: the
band passes over the placeholder shapes and the space between them stays plain.
Use `content` when the shimmer lies on a coloured or photo background.

```json
{
  "type": "shimmer",
  "id": "rowSkeleton",
  "content": {
    "properties": { "isAnimating": "{{isLoading}}", "target": "content" },
    "layout": { "leading": 16, "trailing": 16, "top": 16, "height": 48 },
    "children": [
      {
        "type": "view",
        "id": "rowSkeletonDot",
        "content": {
          "layout": { "leading": 0, "top": 0, "width": 48, "height": 48 },
          "style": { "material": [
            { "id": "dotFill", "type": "fill", "content": { "solid": "#E5E5EA" } },
            { "id": "dotCorner", "type": "corner", "content": { "radius": "capsule" } }
          ] }
        }
      },
      {
        "type": "view",
        "id": "rowSkeletonLine",
        "content": {
          "layout": { "leading": 64, "top": 17, "width": 160, "height": 14 },
          "style": { "material": [
            { "id": "lineFill", "type": "fill", "content": { "solid": "#E5E5EA" } },
            { "id": "lineCorner", "type": "corner", "content": { "radius": 7 } }
          ] }
        }
      }
    ]
  }
}
```

The children's pixels are taken when the sweep starts and when the shimmer
changes size or its variables change (iOS); the web renderer follows them live.

## Effect

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> draw the white band.

`highlight` (default) draws a white band over the box, or over the children with
`target: "content"`. `fade` draws nothing: the children's own pixels fade out
where the band passes and come back behind it, and the space between them is
never touched. The band is a mask with opacity 1, 1, 0, 1, 1: fully clear in its
middle, fading over `bandWidth / 2` on each side. In one pass (`duration`) its
middle moves from half a width before the start edge to half a width past the
end (two widths), at the pace of `curve`, and the pass repeats. `target` does
not apply to `fade`.

At rest (no animation: reduced motion, a still capture) the band lies before
the start edge and the shapes are whole. The band follows the shimmer's size.

```json
"properties": { "isAnimating": "{{isLoading}}", "effect": "fade", "duration": 2, "curve": "easeInOut", "bandWidth": 1.02 }
```

This is the common skeleton fade: a mask three widths wide with stops at 0, 0.33,
0.5, 0.67 and 1, moved by two widths in 2 seconds, ease in and out.

## How to Use It

Build a placeholder that mirrors the real layout — same box sizes and corner radii — give those boxes a neutral fill, and toggle the whole shimmer with your loading flag. Swap it for the real content once loaded (e.g. with a `hidden` expression on each).

## Example

A skeleton card shown while a profile loads:

```json
{
  "type": "shimmer",
  "id": "profileSkeleton",
  "content": {
    "properties": {
      "isAnimating": "{{isLoading}}",
      "direction": "leftToRight"
    },
    "hidden": "{{!isLoading}}",
    "children": [
      {
        "type": "view",
        "content": {
          "style": {
            "material": {
              "id": "avatarSkeleton", "type": "material",
              "content": [
                { "id": "f", "type": "fill", "content": { "solid": "#E5E5EA" } },
                { "id": "c", "type": "corner", "content": { "radius": "50%" } }
              ]
            }
          },
          "layout": { "leading": 20, "top": 20, "width": 56, "height": 56 }
        }
      },
      {
        "type": "view",
        "content": {
          "style": {
            "material": {
              "id": "lineSkeleton", "type": "material",
              "content": [
                { "id": "f2", "type": "fill", "content": { "solid": "#E5E5EA" } },
                { "id": "c2", "type": "corner", "content": { "radius": 6 } }
              ]
            }
          },
          "layout": { "leading": 88, "top": 28, "width": 160, "height": 14 }
        }
      }
    ]
  }
}
```

## See Also

- [ActivityIndicator](activity-indicator.md) — a simple spinner for indeterminate waits
- [Forms & Inputs → Loading states](../forms.md#loading-states)
- [styles.md → Material](../styles.md#material) — building the neutral placeholder boxes
