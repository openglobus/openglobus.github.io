---
title: DepthRangeNearStrategy
kind: class
longname: DepthRangeNearStrategy
description: Sets the near plane by the nearest distance in the depth buffer. In the orthographic mode sets the far plane by the farthest one, the closer it is the finer are the depth steps.
---

# DepthRangeNearStrategy

<SourceLink href="/source/scene/depthrangenearstrategy-ts/#L58" label="DepthRangeNearStrategy.ts:58" />

Sets the near plane by the nearest distance in the depth buffer. In the orthographic mode sets the far plane by the farthest one, the closer it is the finer are the depth steps.

---

## Constructor

<Signature code="new DepthRangeNearStrategy(): DepthRangeNearStrategy" />

---

## Instance Methods

<MemberHeading id="applydepthfar" depth="3" name="applyDepthFar" sig="applyDepthFar(camera: PlanetCamera)" />

<MemberMeta sourceHref="/source/scene/depthrangenearstrategy-ts/#L129" sourceLabel="DepthRangeNearStrategy.ts:129" />

Keeps far objects of the orthographic view in the depth buffer.

**Parameters**

- `camera` ([PlanetCamera](/planetcamera)) — Planet camera.

<MemberHeading id="getorthographicnear" depth="3" name="_getOrthographicNear" sig="_getOrthographicNear(camera: PlanetCamera): number" />

<MemberMeta badges="protected" sourceHref="/source/scene/depthrangenearstrategy-ts/#L182" sourceLabel="DepthRangeNearStrategy.ts:182" />

Keeps the ground at the bottom of a tilted orthographic view from being cut, for this the near plane goes back behind the camera.

**Parameters**

- `camera` ([PlanetCamera](/planetcamera)) — Planet camera.

**Returns**

- `number`
