---
title: ShadowCameraFit
kind: class
longname: ShadowCameraFit
description: Places and sizes an orthographic depth camera over what a camera sees.
---

# ShadowCameraFit

<SourceLink href="/source/control/planetcascadeshadowmap/shadowcamerafit-ts/#L140" label="ShadowCameraFit.ts:140" />

Places and sizes an orthographic depth camera over what a camera sees.

---

## Constructor

<Signature code="new ShadowCameraFit(params?: Object): ShadowCameraFit" />

**Parameters**

- `params` (Object, optional) — Fit parameters:
  - `params.orthoMarginFactor` (number, optional, default: 0.01) — Padding of each side of the map, as a share of its size.
  - `params.casterHeight` (number, optional, default: 20000) — Height above the ground casters are taken up to, in meters.
  - `params.snapToTexelGrid` (boolean, optional, default: true) — Keeps the map on a world texel grid, so that the shadow edges do not crawl while the camera moves.
  - `params.depthBiasTexels` (number, optional, default: 1) — Depth bias in shadow texels.
  - `params.depthBiasOffset` (number, optional, default: 0) — Depth bias added to it, in meters.

---

## Instance Methods

<MemberHeading id="updatetiles" depth="3" name="updateTiles" sig="updateTiles(): boolean" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcamerafit-ts/#L174" sourceLabel="ShadowCameraFit.ts:174" />

Takes what the camera saw when the depths were last read, for fit() and getTexelSize().

**Returns**

- `boolean`

<MemberHeading
  id="fit"
  depth="3"
  name="fit"
  sig="fit(
	depthCamera: DepthCamera,
	camera: PlanetCamera,
	nearDepth: number,
	farDepth: number,
	tiles: ViewDepthTiles,
): boolean"
/>

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcamerafit-ts/#L193" sourceLabel="ShadowCameraFit.ts:193" />

Places the depth camera over what the view sees between two view depths, and sets its orthographic projection and depth biases.

**Parameters**

- `depthCamera` ([DepthCamera](/depthcamera)) — Orthographic depth camera to fit.
- `camera` ([PlanetCamera](/planetcamera)) — Main camera.
- `nearDepth` (number) — Nearest view depth to cover.
- `farDepth` (number) — Farthest view depth to cover.
- `tiles` ([ViewDepthTiles](/viewdepthtiles)) — What the view sees, taken with updateTiles().

**Returns**

- `boolean`

<MemberHeading id="gettexelsize" depth="3" name="getTexelSize" sig="getTexelSize()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcamerafit-ts/#L275" sourceLabel="ShadowCameraFit.ts:275" />

Shadow texel size, in world units, fit() would give what is seen between two view depths, before the texel grid rounding, and 0 when there is nothing. Changes nothing else.

<MemberHeading id="quantizeorthotexelsize" depth="3" name="_quantizeOrthoTexelSize" sig="_quantizeOrthoTexelSize()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcamerafit-ts/#L306" sourceLabel="ShadowCameraFit.ts:306" />

Returns the texel size to fit the extent onto, keeping the previous one while it is still large enough.
