---
title: Globe
kind: class
longname: Globe
description: Creates a WebGL context with globe.
---

# Globe

<SourceLink href="/source/globe-ts/#L204" label="Globe.ts:204" />

Creates a WebGL context with globe.

**Example**

Basic initialization

```js
globus = new Globe({
    atmosphere: false,
    target: 'globus',
    name: 'Earth',
    controls: [
         new control.Navigation(),
         new control.KeyboardNavigation(),
         new control.EarthCoordinates(),
         new control.LayerSwitcher({),
         new control.TouchNavigation(),
         new control.Sun()
     ],
    terrain: new GlobusRGBTerrain(),
    layers: [new OpenStreetMap(), new Bing()],
    atmosphereEnabled: true
});
```

---

## Constructor

<Signature code="new Globe(options: IGlobeParams): Globe" />

**Parameters**

- `options` (IGlobeParams) — Options:
  - `options.target` (string | HTMLElement) — HTML element id where planet canvas have to be created.
  - `options.name` (string, optional) — Planet name. Default is uniq identifier.
  - `options.terrain` ([EmptyTerrain](/emptyterrain) | Array.\<[EmptyTerrain](/emptyterrain)>, optional) — Terrain provider or providers array, where the first one becomes active. Default no terrain - og.terrain.EmptyTerrain.
  - `options.controls` (Array.\<[Control](/control)>, optional) — Controls.
  - `options.sun` (Object, optional) — Sun control options.
    - `options.sun.dateTime` (Date | null, optional) — Fixed UTC time.
    - `options.sun.localDateTime` (Date | null, optional) — Local time. Overrides dateTime if provided; null resets fixed lighting.
  - `options.layers` (Array.\<[Layer](/layer)>, optional) — Planet layers.
  - `options.viewExtent` ([Extent](/extent) | [ExtentBoundingBox](/extentboundingbox), optional) — \[options.viewExtent] - Viewable starting extent.
  - `options.autoActivate` (boolean, optional, default: true) — Globe rendering auto activation flag. True is default.
  - `options.idleMode` (boolean, optional, default: false) — Skips a frame rendering when nothing has been changed. False is default.
  - `options.attributionContainer` (HTMLElement, optional) — Container for attribution list.
  - `options.uiContainer` (HTMLElement, optional) — Container for dialogs, the render container by default.
  - `options.maxGridSize` (number, optional, default: 128) — = Maximal segment grid size. 128 is default
  - `options.fontsSrc` (string, optional) — Fonts collection url.
  - `options.resourcesSrc` (string, optional) — Resources root src.
  - `options.nightTextureSrc` (string, optional) — Night-glowing image sources
  - `options.specularTextureSrc` (string, optional) — Specular water mask image sourcr
  - `options.specularMinCameraHeight` (number, optional, default: 160000) — Minimal camera height for the specular mask; it fades in up to three times this height. Use 0 for planets without a coarse sea mask.
  - `options.nightMinCameraHeight` (number, optional, default: 3000000) — Minimal camera height for night lights; they fade in up to three times this height.
  - `options.maxAltitude` (number, optional) — Maximal camera altitude above terrain
  - `options.minAltitude` (number, optional, default: "1.0") — Minimal camera altitude above terrain
  - `options.maxEqualZoomAltitude` (number, optional) — Maximal altitude since segments on the screen became the same zoom level
  - `options.minEqualZoomAltitude` (number, optional, default: "10000.0") — Minimal altitude since segments on the screen became the same zoom level
  - `options.minEqualZoomCameraSlope` (number, optional, default: 0.8) — Minimal camera slope above the globe where segments on the screen became the same zoom level
  - `options.loadingBatchSize` (number, optional, default: 12)
  - `options.quadTreeStrategyPrototype` (number, optional) — Prototype of quadTree. QuadTreeStrategy for Earth is default.
  - `options.msaa` (number, optional, default: 0) — MSAA antialiasing parameter: 2,4,8,16. Default is 0.
  - `options.hdrFormat` (string, optional, default: "\\"RGBA16F\\"") — Format of the forward and HDR render targets: "RGBA16F", "SRGB8\_ALPHA8" or "RGBA8". The 8-bit ones halve their memory traffic but clip colors above 1.0, so they suit scenes without the atmosphere.
  - `options.floatDepth` (boolean, optional, default: false) — Uses 32-bit float depth buffer, keeps very distant objects visible.
  - `options.deferredDisabled` (boolean, optional, default: false) — Disables deferred and WOIT pipelines and renders objects with forward shaders.
  - `options.pixelRatio` (number, optional) — Device pixel ratio. Default is current screen DPI.
  - `options.atmosphereEnabled` (boolean, optional) — Enables atmosphere effect.
  - `options.aerialPerspectiveEnabled` (boolean, optional, default: true) — Enables the atmosphere aerial perspective on the surface when the camera is low.
  - `options.transtitionOpacityEnabled` (boolean, optional) — Enables terrain smooth opacity transition effect.
  - `options.atmosphereParameters` (IAtmosphereParams, optional) — Atmosphere model parameters.
  - `options.gamma` (number, optional) — Gamma
  - `options.exposure` (number, optional) — Exposure
  - `options.transparentBackground` (boolean, optional, default: false) — Enables a transparent WebGL canvas background so HTML behind the globe container remains visible.
  - `options.frameOpacity` (number, optional, default: "1.0") — Frame opacity applied by renderer transparency flags.
  - `options.reverseDepth` (boolean, optional, default: true) — Enables reverse-Z depth for the planet camera perspective mode.
  - `options.disableDepthRangeNear` (boolean, optional, default: false) — Sets the near plane by the camera altitude only, not by the nearest drawn geometry.
  - `options.extensions` (Array.\<IExtension>, optional) — Extensions, they are activated when the globe starts.
  - `options.excludeExtensions` (Array.\<string> | boolean, optional) — Ids of the useExtension extensions not used by this globe, true for all of them.

---

## Instance Methods

<MemberHeading id="fadein" depth="3" name="fadeIn" sig="fadeIn()" />

<MemberMeta sourceHref="/source/globe-ts/#L526" sourceLabel="Globe.ts:526" />

Starts screen brightness fading in effect by the duration time.

<MemberHeading id="fadeout" depth="3" name="fadeOut" sig="fadeOut()" />

<MemberMeta sourceHref="/source/globe-ts/#L534" sourceLabel="Globe.ts:534" />

Starts screen brightness fading out effect by the duration time.

## Instance Fields

<MemberHeading id="inner" depth="3" name="$inner" sig="$inner: Element" />

<MemberMeta sourceHref="/source/globe-ts/#L257" sourceLabel="Globe.ts:257" />

Dom element where WebGL canvas creates

<MemberHeading id="extensions" depth="3" name="extensions" sig="extensions: ExtensionHost" />

<MemberMeta sourceHref="/source/globe-ts/#L513" sourceLabel="Globe.ts:513" />

Globe extensions, the renderer extensions host.
