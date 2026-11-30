# Image

Image display component.

## Content Properties

| Property | Type | Description |
|----------|------|-------------|
| `properties.url` | string | Remote image URL. Without `type`, the image is a `remoteAsset` |
| `properties.asset` | string | Local asset name. Without `type`, the image is a `localAsset` |
| `properties.name` | string | Asset name (or URL) for an explicit `type`. Without `type`, the same as `asset` |
| `properties.focus` | Focus | Optional point of the image to keep in view when `scaleAspectFill` crops it. See [Focus](#focus) |
| `properties.type` | string | Optional: `"remoteAsset"` or `"localAsset"`. Inferred when absent (see [Image source](#image-source)) |
| `style` | ImageStyle | Image styling |
| `layout` | Layout | Position and size |
| `properties.isHidden` | [boolean](../variables.md#boolean-coercion)/expression | Hide component; see [Visibility](../components.md#visibility) |

## Image source

`type` is optional. Without it the source comes from the first property present:

| Properties | Image |
|------------|-------|
| `url` | `remoteAsset` from `url` |
| `asset` | `localAsset` named `asset` |
| `name` | `localAsset` named `name` (an `http(s)` value is loaded as a URL) |
| `type: "remoteAsset"` + `url` or `name` | remote, from that value; a value that is not an absolute URL is a file in the bundle's assets |
| `type: "localAsset"` + `name` or `asset` | local asset |

A local asset name resolves through the app's asset map first (the host's
`getAsset(assetName:)`, see [host integration, Assets](../host-integration.md#assets)),
then as an image compiled into the host app, else nothing. So an app's own files
(a logo, a stripe) can be referenced by name as `localAsset` or `remoteAsset`.

Names and URLs are expressions like any text: in a collection cell,
`"name": "{{item.image}}"` resolves in the cell's scope before the lookup.

```json
{ "type": "image", "content": { "properties": { "url": "https://example.com/hero.jpg" } } }
```

An image with none of these draws nothing (its background and size still apply).

## Photo references

A `url` (or `name`) that is a photo reference, `photo://<id>` from
[`capturePhoto`](../photos.md#capturephoto), shows the photo stored on the device.
Every image style applies. A deleted or unknown photo draws nothing, like an empty
`url`.

```json
{ "type": "image", "content": { "properties": { "url": "{{entry.photo}}" }, "style": { "contentMode": "scaleAspectFill" } } }
```

## Focus

With `contentMode: scaleAspectFill` the image is scaled to cover the frame and the
part that overflows is cut off, by default equally on both sides. `focus` names the
point of the image that matters (a face, hands, a product), and the crop keeps it as
close to the frame's centre as the image's edges allow.

| Property | Type | Description |
|----------|------|-------------|
| `focus.x` | number/expression | 0 (left edge of the image) … 1 (right edge). Default `0.5` |
| `focus.y` | number/expression | 0 (top edge) … 1 (bottom edge). Default `0.5` |

Values outside 0…1 are clamped; `null`, a missing value or a value that is not a
number is `0.5`, so `focus` bound to a [`capturePhoto` subject](../photos.md#subject)
that was not found centres. In the overflowing direction the image is offset by
`clamp(focus × scaledSize − frameSize / 2, 0, scaledSize − frameSize)`; in the other
direction `focus` has no effect.

A 4:3 landscape photo with the subject near its top left corner, in a square frame:

```json
{
  "type": "image",
  "content": {
    "properties": { "url": "{{entry.photo}}", "focus": { "x": 0.15, "y": 0.2 } },
    "style": { "contentMode": "scaleAspectFill" },
    "layout": { "width": 160, "height": 160 }
  }
}
```

The photo is scaled to 213 × 160 and its width overflows by 53: the offset is
`clamp(0.15 × 213 − 80, 0, 53) = 0`, so the left edge of the photo stays in the
frame instead of 27 points of it being cut. Only the width overflows, so `y` has no
effect here; in a wide frame (or with a portrait photo) the height overflows and `y`
keeps the top in view. `focus` works for remote URLs, local assets and
[photo references](#photo-references). It changes nothing for other content modes,
and it moves with the image when the frame or the focus changes (no animation).

| Platform | Native |
|----------|--------|
| iOS | The image view draws the scaled image at the offset from the formula, clipped to its frame (corners and borders unchanged). An image with an EXIF rotation is drawn upright first |
| Android | `ContentScale.Crop` with an `Alignment` computed from the focus and the image's size |
| Web renderer | `object-fit: cover` with `object-position` computed from the focus and the image's natural size |

## Style: ImageStyle

| Property | Type | Description |
|----------|------|-------------|
| `contentMode` | ContentMode | How image fills bounds |
| `tintColor` | Color | Tint for template images |
| `renderingMode` | RenderingMode | Image rendering mode |
| `corner` | Corner | Corner radius |
| `material` | Material | Background material |
| `alpha` | number | Opacity |
| `blendMode` | BlendMode | How the view composites with content beneath it (`normal`, `multiply`, `screen`, `overlay`, `darken`, `lighten`, `colorDodge`, `colorBurn`, `softLight`, `hardLight`, `difference`, `exclusion`, `hue`, `saturation`, `color`, `luminosity`). Same as Figma / CSS `mix-blend-mode`. |

## ContentMode Values

| Value | Description |
|-------|-------------|
| `scaleToFill` | Stretch to fill |
| `scaleAspectFit` | Fit maintaining aspect ratio |
| `scaleAspectFill` | Fill maintaining aspect ratio |
| `center` | Center without scaling |

## RenderingMode Values

| Value | Description |
|-------|-------------|
| `automatic` | System decides |
| `alwaysTemplate` | Render as template (tintable) |
| `alwaysOriginal` | Render original colors |

## Example

<!-- @dsl-type: Component -->
```json
{
  "type": "image",
  "content": {
    "properties": {
      "url": "https://example.com/photo.jpg"
    },
    "style": {
      "contentMode": "scaleAspectFill",
      "corner": { "radius": 8 }
    },
    "layout": {
      "width": 100,
      "height": 100
    }
  }
}
```
