---
title: ViewDepthTiles
kind: class
longname: ViewDepthTiles
description: What the camera sees, terrain and objects alike, as screen tiles with the nearest and farthest view depth in each, read by the renderer a few frames ago. Boxes the part of it between two view depths along the light axes.
---

# ViewDepthTiles

<SourceLink href="/source/control/planetcascadeshadowmap/viewdepthtiles-ts/#L38" label="ViewDepthTiles.ts:38" />

What the camera sees, terrain and objects alike, as screen tiles with the nearest and farthest view depth in each, read by the renderer a few frames ago. Boxes the part of it between two view depths along the light axes.

---

## Constructor

<Signature code="new ViewDepthTiles(): ViewDepthTiles" />

---

## Instance Methods

<MemberHeading id="update" depth="3" name="update" sig="update(camera: PlanetCamera, forward: Vec3, up: Vec3): boolean" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/viewdepthtiles-ts/#L88" sourceLabel="ViewDepthTiles.ts:88" />

Takes the last read tiles for the view of the camera.

**Parameters**

- `camera` ([PlanetCamera](/planetcamera)) — Main camera.
- `forward` ([Vec3](/vec3)) — Light direction.
- `up` ([Vec3](/vec3)) — Light space up axis.

**Returns**

- `boolean`

<MemberHeading id="getbounds" depth="3" name="getBounds" sig="getBounds()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/viewdepthtiles-ts/#L124" sourceLabel="ViewDepthTiles.ts:124" />

Boxes what is seen between two view depths into bounds. False when nothing is.

<MemberHeading id="updatedepths" depth="3" name="_updateDepths" sig="_updateDepths()" />

<MemberMeta sourceHref="/source/control/planetcascadeshadowmap/viewdepthtiles-ts/#L183" sourceLabel="ViewDepthTiles.ts:183" />

Each corner takes in as many tiles around as the view turned by since the depths were read, and one more.
