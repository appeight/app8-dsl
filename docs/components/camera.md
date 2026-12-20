# Camera

> Since 0.7.27 on iOS and the web renderer; Android is planned. Earlier engines skip
> the component (its box and children are not drawn).

The live camera inside a screen: a scanner frame, a selfie screen with its own
buttons, a recording screen. [`capturePhoto`](../photos.md#capturephoto) and
[`captureVideo`](../photos.md#capturevideo) open the system's camera instead; use
those when the system's screen is enough.

The picture fills the component's box (aspect fill, cut at the edges). Like
[`map`](map.md), the component's `children` lie over the picture: a frame, a hint, a
shutter button. Nothing about the look is built in.

## Example

<!-- @dsl-type: Component -->
```json
{
  "type": "camera",
  "id": "scanner",
  "content": {
    "properties": {
      "position": "{{useFront ? 'front' : 'back'}}",
      "mode": "photo",
      "isActive": "{{scanning}}",
      "pinchToZoom": true,
      "outputVariables": { "state": "cameraState", "zoom": "cameraZoom" }
    },
    "style": { "material": [ { "id": "camBg", "type": "fill", "content": { "solid": "#000000" } } ] },
    "layout": { "top": 0, "leading": 0, "trailing": 0, "bottom": 0 },
    "children": [
      {
        "type": "button",
        "id": "shutter",
        "content": {
          "properties": { "text": "Take photo" },
          "actions": {
            "tap": {
              "type": "takePhoto",
              "component": "scanner",
              "maxDimension": 1600,
              "resultVariable": "shot",
              "onError": { "type": "updateVariable", "variableName": "shotError", "value": "{{error.code}}" }
            }
          },
          "layout": { "centerX": 0, "bottom": -40 }
        }
      }
    ]
  }
}
```

## Content Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `properties.position` | string/expression | `"back"` | `back` or `front`: the camera shown. A change switches cameras while the component stays |
| `properties.mode` | string | `"photo"` | `photo` or `video`. `video` prepares recording (and, on iOS, the microphone, see [Sound](#sound)) |
| `properties.isActive` | [boolean](../variables.md#boolean-coercion)/expression | `true` | `false` stops the camera (the box shows its background). The camera is also off while the screen is not shown (another screen pushed over it, the app in the background) and starts again when it comes back |
| `properties.zoom` | number/expression | `1` | The zoom factor of the camera shown, `1` its normal view. Clamped to what the camera can do. Followed while it changes |
| `properties.pinchToZoom` | boolean | `false` | A pinch on the picture changes the zoom; `outputVariables.zoom` follows it. The next change of `zoom` itself wins again |
| `properties.mirrorFront` | boolean | `true` | The front camera's picture is shown mirrored, as in a mirror. Photos and videos are stored as the camera sees them (not mirrored), as the system camera does |
| `properties.maxDuration` | number/expression | | Seconds: a recording stops there by itself (as `stopRecording`) |
| `properties.codes` | array of strings | | The kinds of code to read, see [Reading codes](#reading-codes): `qr`, `ean8`, `ean13`, `upce`, `code128`, `code39`, `pdf417`, `aztec`, `dataMatrix`. Without it nothing is read, at no cost. Works in both modes, beside `takePhoto` and recordings |
| `properties.outputVariables` | object | | Names of variables the camera writes, see below |

### `outputVariables`

| Key | Value written | Type |
|-----|---------------|------|
| `state` | `starting` (asking for permission or opening the camera), `running`, `denied` (no permission), `unavailable` (no camera, or the host is not set up for it) | string |
| `isRecording` | `true` from `startRecording` until the recording is stored or fails | boolean |
| `recorded` | Seconds recorded so far, written about ten times a second while recording; `0` after it | number |
| `zoom` | The zoom in use (after clamping, and after a pinch) | number |

`state` is `unavailable` where there is no camera, for example on the iOS simulator;
the box then stays its background colour. While `isActive` is `false` or the screen is
hidden, `state` keeps its last value. Each key is optional; the variables must exist
(declare them on the screen or the app, as for any variable an action writes).

## Reading codes

With `properties.codes` the camera looks for those kinds of code in its picture and runs
the component action `codeDetected` (in `content.actions`, as a button's `tap`) for each
one it reads. Its actions see `code`:

| Field | Meaning |
|-------|---------|
| `code.value` | The text the code holds |
| `code.type` | Its kind, one of the names in `codes` |

<!-- @dsl-type: Component -->
```json
{
  "type": "camera",
  "id": "reader",
  "content": {
    "properties": { "codes": ["qr", "ean13"], "isActive": "{{lastCode == ''}}" },
    "actions": {
      "codeDetected": { "type": "updateVariable", "variableName": "lastCode", "value": "{{code.value}}" }
    },
    "layout": { "top": 0, "leading": 0, "trailing": 0, "height": 400 }
  }
}
```

- **Once per code.** A code runs `codeDetected` once. The same value (and kind) does not
  run again while it stays in the picture; it runs again only after it was out of sight
  for 1 second.
- **Several codes at once** run once each, the largest in the picture first.
- **Nothing runs while `isActive` is `false`** (or the screen is hidden). A screen that has
  what it needs sets `isActive` to `false`, as the example does.
- **The value is untrusted text from outside the app.** Anyone can print a code. Check it
  before it is used: a screen opens a URL from a code only after checking its host
  (for example `{{startsWith(code.value, 'https://example.com/')}}` in an `if`), and never
  sends it on as if it were the app's own data.
- `codes` is read once when the camera starts; names outside the list are ignored (the
  linter warns).

## Actions

All three name the camera with `component` (its `id`; an expression is resolved). A
`component` that is not a camera on the screen makes the action run `onError` with
`unavailable`.

### `takePhoto`

```json
{ "type": "takePhoto", "component": "scanner", "aspectRatio": 1, "maxDimension": 1024, "quality": 0.8,
  "resultVariable": "shot", "onSuccess": [], "onError": [] }
```

Takes a photo with the camera as it is now. `aspectRatio`, `maxDimension`, `quality`,
`resultVariable`, `onSuccess` (with `photo`) and `onError` (with `error`) are exactly
those of [`capturePhoto`](../photos.md#capturephoto): the photo is stored the same way
and its reference works everywhere a `capturePhoto` reference does. `photo.source` is
`camera`. Error codes: `permissionDenied` (`state` is `denied`), `unavailable` (no
camera, or the camera is not running), `failed` (see the table below).

### `startRecording`

```json
{ "type": "startRecording", "component": "scanner", "maxDuration": 15, "resultVariable": "clip",
  "onSuccess": { "type": "updateVariable", "variableName": "clipPoster", "value": "{{video.poster}}" },
  "onError": { "type": "updateVariable", "variableName": "clipError", "value": "{{error.code}}" } }
```

`startRecording` begins a recording on a camera whose `mode` is `video`; `stopRecording`
ends it, and the video is then stored and `startRecording`'s `onSuccess` runs with the
`video` object of [`captureVideo`](../photos.md#capturevideo) (`video.source` is
`camera`). `maxDuration` (seconds, expression) overrides the property for this
recording. A recording also ends when `maxDuration` is reached, when `isActive` turns
`false`, when the screen goes away, or when `position` changes; it is stored in each
case, and the callbacks follow the `request` lifetime rule. `resultVariable` and the
error codes are as for `captureVideo`. A `startRecording` while one runs, and a
`stopRecording` with none running, do nothing.

### `stopRecording`

```json
{ "type": "stopRecording", "component": "scanner" }
```

Ends the recording of that camera; `startRecording`'s callbacks run when the video is stored.

### What the actions answer

| Situation | `takePhoto` | `startRecording` |
|-----------|-------------|------------------|
| `state` is `denied` | `onError` `permissionDenied` | `onError` `permissionDenied` |
| `state` is `unavailable` or `starting`, `isActive` is `false` | `onError` `unavailable` | `onError` `unavailable` |
| `mode` is `video` / `photo` | iOS takes a still from the running camera; web a frame | `mode` `photo`: `onError` `unavailable` |
| The file cannot be written | `onError` `failed` | `onError` `failed` |

## Permission

As for [`capturePhoto`](../photos.md#rules): the camera asks for permission the first
time it starts (`state` is `starting` meanwhile). After a refusal it does not ask
again: `state` is `denied` at once, and the screen draws its own look for it (a text, a
button with [`openSettings`](../actions.md#open-settings)). `system.permissions.camera`
follows the answer too.

## Sound

A recording asks for the `microphone` permission through the host's
[permission hook](../host-integration.md#permissions-from-the-host) when it starts (the
first time only; after that the answer stands). With `authorized` the video has sound.
Without the hook, or with any other answer, the video is recorded without sound; nothing
else changes (no `onError`, the same `video` object). The web renderer asks the browser
for the microphone together with the camera when `mode` is `video`, and records without
sound when it is refused.

## Host setup

| Platform | What the host does |
|----------|--------------------|
| iOS | `NSCameraUsageDescription` in `Info.plist`; without it `state` is `unavailable` (diagnostic `camera.usageDescriptionMissing`). For sound, `NSMicrophoneUsageDescription` and the `microphone` permission in its `App8PermissionSource` |
| Web renderer | A secure context (HTTPS or localhost). `getUserMedia` for the picture, `MediaRecorder` for videos (WebM or MP4, as the browser records) |
| Android | Planned: CameraX `PreviewView`, `ImageCapture`, `VideoCapture`; codes with ML Kit barcode scanning |

## Platform notes

- **iOS.** `AVCaptureSession` with the wide-angle camera of the chosen side, an
  `AVCaptureVideoPreviewLayer` (aspect fill), `AVCapturePhotoOutput` for photos and
  `AVCaptureMovieFileOutput` for videos. The session runs on its own queue; starting it
  takes about half a second, during which `state` is `starting`.
- **Web renderer.** A `<video>` element with the `getUserMedia` stream (`object-fit:
  cover`, mirrored for the front camera when `mirrorFront`), a photo is drawn from it
  into a canvas and stored as JPEG; `zoom` uses the track's `zoom` constraint where the
  browser offers it (Chrome on Android), else it scales the picture.
- **Codes.** iOS reads them with `AVCaptureMetadataOutput`. The web renderer uses the
  browser's `BarcodeDetector` about ten times a second where the browser has it (Chrome
  on Android and macOS); where it does not, nothing is read and the diagnostic
  `camera.codesUnsupported` is logged once. No library is added for it.
