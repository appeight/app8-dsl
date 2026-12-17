# Image

Image display component.

## Content Properties

| Property | Type | Description |
|----------|------|-------------|
| `properties.url` | string | Remote image URL. Without `type`, the image is a `remoteAsset` |
| `properties.asset` | string | Local asset name. Without `type`, the image is a `localAsset` |
| `properties.name` | string | Asset name (or URL) for an explicit `type`. Without `type`, the same as `asset` |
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

## Pixel scale

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines
> draw every file at one pixel per point.

A file from the bundle (or the host's asset map) whose name ends in `@2x` or
`@3x`, before its extension, holds that many pixels per point: `badge@3x.png`,
120 pixels wide, is 40 points wide. This sets its natural size, which
`contentMode` `center` (and the other modes that do not scale) and a size
from the content use. Other names, and remote URLs, are one pixel per point.
The same holds for an image fill (styles.md, Fill).

```json
{ "type": "image", "content": { "properties": { "type": "localAsset", "name": "badge@3x.png" }, "style": { "contentMode": "center" } } }
```

## Photo references

A `url` (or `name`) that is a photo reference, `photo://<id>` from
[`capturePhoto`](../photos.md#capturephoto), shows the photo stored on the device.
Every image style applies. A deleted or unknown photo draws nothing, like an empty
`url`.

```json
{ "type": "image", "content": { "properties": { "url": "{{entry.photo}}" }, "style": { "contentMode": "scaleAspectFill" } } }
```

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
