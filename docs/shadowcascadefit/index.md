---
title: ShadowCascadeFit
kind: class
longname: ShadowCascadeFit
description: Splits the view into depth slices, one shadow map each, finer ones nearer. Keeps minTexelsPerPixel near the camera and lowers the quality with distance when the maps do not reach the end. The first nearCount maps are for what is nearer than nearDistance.
---

# ShadowCascadeFit

<SourceLink href="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L65" label="ShadowCascadeFit.ts:65" />

Splits the view into depth slices, one shadow map each, finer ones nearer. Keeps minTexelsPerPixel near the camera and lowers the quality with distance when the maps do not reach the end. The first nearCount maps are for what is nearer than nearDistance.

---

## Constructor

<Signature
  code="new ShadowCascadeFit(
	params?: IShadowCascadeFitParams,
): ShadowCascadeFit"
/>

**Parameters**

- `params` (IShadowCascadeFitParams, optional) — Fit parameters, the ShadowCameraFit ones are taken too:
  - `params.minTexelsPerPixel` (number, optional, default: 0.75) — Shadow texels per screen pixel, along one side, the nearest slice keeps at its nearest terrain.
  - `params.minTexelSize` (number, optional, default: 0.1) — Shadow texel size, in meters, fine enough at any distance.
  - `params.nearDistance` (number, optional, default: 100) — View depth, in meters, the near maps reach to.

---

## Instance Methods

<MemberHeading
  id="fit"
  depth="3"
  name="fit"
  sig="fit(
	shadowMaps: Array.<ShadowMap>,
	camera: PlanetCamera,
	sunPos: Vec3,
	nearCount?: number,
): number"
/>

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L131" sourceLabel="ShadowCascadeFit.ts:131" />

Fits the shadow maps, finest first, and enables as many of them as the view needs.

**Parameters**

- `shadowMaps` (Array.\<ShadowMap>) — Maps in the order the shadow manager holds them.
- `camera` ([PlanetCamera](/planetcamera)) — Main camera.
- `sunPos` ([Vec3](/vec3)) — Sun position.
- `nearCount` (number, optional, default: 0) — How many of the maps are near ones.

**Returns**

- `number`

<MemberHeading id="splitnear" depth="3" name="_splitNear" sig="_splitNear()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L147" sourceLabel="ShadowCascadeFit.ts:147" />

Adds the near slices, NEAR\_SLICE\_STEP apart, the last one takes the rest.

<MemberHeading id="split" depth="3" name="_split" sig="_split()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L155" sourceLabel="ShadowCascadeFit.ts:155" />

Picks the quality, slices the view with it and returns the lowest texels per pixel of the slices.

<MemberHeading id="splitwithquality" depth="3" name="_splitWithQuality" sig="_splitWithQuality()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L231" sourceLabel="ShadowCascadeFit.ts:231" />

Slices the view from the nearest terrain on into at most maxCount slices, slice i as deep as keeps minTexelsPerPixel times scale times falloff to the power of i, or most of the texels per pixel of its thinnest part when even that falls below, or minTexelSize.

Returns the lowest texels per pixel of the slices, or -1 when they do not reach the farthest terrain.

<MemberHeading id="takerest" depth="3" name="_takeRest" sig="_takeRest()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/shadowcascadefit-ts/#L217" sourceLabel="ShadowCascadeFit.ts:217" />

Stretches the last slice to the farthest terrain and returns its texels per pixel.
