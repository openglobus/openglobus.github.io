---
title: PlanetCascadeShadowMap
kind: class
longname: PlanetCascadeShadowMap
description: "Sunlight shadows of the planet: shadow maps fitted every frame to what the camera sees, finer ones nearer."
---

# PlanetCascadeShadowMap

<SourceLink href="/source/control/planetcascadeshadowmap/planetcascadeshadowmap-ts/#L62" label="PlanetCascadeShadowMap.ts:62" />

Sunlight shadows of the planet: shadow maps fitted every frame to what the camera sees, finer ones nearer.

**Example**

```js
globus.planet.addControl(new control.PlanetCascadeShadowMap());
```

---

## Constructor

<Signature
  code="new PlanetCascadeShadowMap(
	params?: IPlanetCascadeShadowMapParams,
): PlanetCascadeShadowMap"
/>

**Parameters**

- `params` (IPlanetCascadeShadowMapParams, optional) — Control parameters:
  - `params.terrainCascadeCount` (number, optional, default: 4) — How many terrain shadow maps may be used, maxTerrainCascades changes it later.
  - `params.nearCascadeCount` (number, optional, default: 3) — How many shadow maps are added for near distance objects (see.nearDistance).
  - `params.nearDistance` (number, optional, default: 100) — Distance from the camera, in meters, covered by the near shadow maps.
  - `params.nearNormalBias` (number, optional, default: 0.03) — Offset of the shaded point along its normal, in meters, in the near shadow maps.
  - `params.terrainNormalBias` (number, optional, default: 0.03) — The same for the terrain shadow maps.
  - `params.size` (number, optional, default: 2048) — Side of a shadow map, in texels. All the shadow maps of the renderer have to be of one size.
  - `params.excludeLayers` (Array.\<[Vector](/vector)>, optional) — Vector layers that cast no shadow.
  - `params.debug` (boolean, optional, default: false) — Draws the slice borders and the map frames over the globe.
  - `params.showFrustums` (boolean, optional, default: false) — Shows the frustums of the shadow cameras.

---

## Instance Methods

<MemberHeading id="setsize" depth="3" name="setSize" sig="setSize(size: number)" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/planetcascadeshadowmap-ts/#L103" sourceLabel="PlanetCascadeShadowMap.ts:103" />

Sets the size of the shadow maps. All the shadow maps of the renderer get it.

**Parameters**

- `size` (number) — Side of a shadow map, in texels.

## Instance Fields

<MemberHeading id="maxterraincascades" depth="3" name="maxTerrainCascades" sig="maxTerrainCascades" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/planetcascadeshadowmap-ts/#L115" sourceLabel="PlanetCascadeShadowMap.ts:115" />

How many terrain shadow maps may be used.

<MemberHeading id="nearcascadecount" depth="3" name="nearCascadeCount" sig="nearCascadeCount" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/planetcascadeshadowmap-ts/#L128" sourceLabel="PlanetCascadeShadowMap.ts:128" />

How many shadow maps are for what is nearer than nearDistance.

<MemberHeading id="neardistance" depth="3" name="nearDistance" sig="nearDistance" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/planetcascadeshadowmap-ts/#L141" sourceLabel="PlanetCascadeShadowMap.ts:141" />

Distance from the camera, in meters, covered by the near shadow maps.
