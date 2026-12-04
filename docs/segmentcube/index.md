---
title: SegmentCube
kind: class
longname: SegmentCube
description: Planet segment of a cube face. Its extent is in the native coordinates of the cube, see proj/cube.
---

# SegmentCube

**Extends:&#x20;**[`Segment`](/segment)

<SourceLink href="/source/segment/segmentcube-ts/#L19" label="SegmentCube.ts:19" />

Planet segment of a cube face. Its extent is in the native coordinates of the cube, see proj/cube.

---

## Constructor

<Signature
  code="new SegmentCube(
	node,
	quadTreeStrategy,
	tileZoom,
	extent,
): SegmentCube"
/>

---

## Instance Methods

<MemberHeading id="getextremepoints" depth="3" name="_getExtremePoints" sig="_getExtremePoints()" />

<MemberMeta sourceHref="/source/segment/segmentcube-ts/#L54" sourceLabel="SegmentCube.ts:54" />

The points of the extent that reach the farthest in any direction: its corners and the ones that are the closest to the center of the face.

<MemberHeading id="setextentlonlat" depth="3" name="_setExtentLonLat" sig="_setExtentLonLat()" />

<MemberMeta sourceHref="/source/segment/segmentcube-ts/#L77" sourceLabel="SegmentCube.ts:77" />

**Overrides:&#x20;**`Segment#_setExtentLonLat`

The lon lat rectangle around the tile. An extent can't wrap, so the tile with a pole or on the antimeridian takes all the longitudes.

<MemberHeading id="getentityterrainpoint" depth="3" name="getEntityTerrainPoint" sig="getEntityTerrainPoint(entity: Entity, res: Vec3): Vec3" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L660" sourceLabel="Segment.ts:660" />

_Inherited from `Segment#getEntityTerrainPoint`_

**Overrides:&#x20;**`Segment#getEntityTerrainPoint`

Returns entity terrain point.

**Parameters**

- `entity` ([Entity](/entity)) — Entity.
- `res` ([Vec3](/vec3)) — Point coordinates.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="islonlatinside" depth="3" name="isLonLatInside" sig="isLonLatInside(lonLat: LonLat): boolean" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L678" sourceLabel="Segment.ts:678" />

_Inherited from `Segment#isLonLatInside`_

**Overrides:&#x20;**`Segment#isLonLatInside`

Returns true when the segment covers the point.

**Parameters**

- `lonLat` ([LonLat](/lonlat)) — Geodetic coordinates.

**Returns**

- `boolean`

<MemberHeading
  id="getterrainpoint"
  depth="3"
  name="getTerrainPoint"
  sig="getTerrainPoint(
	xyz: Vec3,
	insideSegmentPosition: LonLat,
	res?: Vec3,
): number"
/>

<MemberMeta sourceHref="/source/segment/segment-ts/#L691" sourceLabel="Segment.ts:691" />

_Inherited from `Segment#getTerrainPoint`_

**Overrides:&#x20;**`Segment#getTerrainPoint`

Returns distance from object to terrain coordinates and terrain point that calculates out in the res parameter.

**Parameters**

- `xyz` ([Vec3](/vec3)) — Cartesian object position.
- `insideSegmentPosition` ([LonLat](/lonlat)) — Geodetic object position.
- `res` ([Vec3](/vec3), optional) — Result cartesian coordinates on the terrain, on the ellipsoid when the segment has no vertices yet.

**Returns**

- `number`

<MemberHeading id="hitcelltriangle" depth="3" name="_hitCellTriangle" sig="_hitCellTriangle()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L796" sourceLabel="Segment.ts:796" />

_Inherited from `Segment#_hitCellTriangle`_

**Overrides:&#x20;**`Segment#_hitCellTriangle`

Ray test of the cell triangle at tri\[i]: 1 when the point is above it, -1 when below it, 0 when missed.

<MemberHeading id="projectnative" depth="3" name="projectNative" sig="projectNative(lonlat: LonLat): LonLat" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L837" sourceLabel="Segment.ts:837" />

_Inherited from `Segment#projectNative`_

**Overrides:&#x20;**`Segment#projectNative`

Project wgs86 to segment native projection.

**Parameters**

- `lonlat` ([LonLat](/lonlat)) — Coordinates to project.

**Returns**

- [`LonLat`](/lonlat)

<MemberHeading id="elevationsexists" depth="3" name="elevationsExists" sig="elevationsExists(elevations: Float32Array)" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L866" sourceLabel="Segment.ts:866" />

_Inherited from `Segment#elevationsExists`_

**Overrides:&#x20;**`Segment#elevationsExists`

Terrain obtained from server.

**Parameters**

- `elevations` (Float32Array) — Elevation data.

<MemberHeading id="elevationsnotexists" depth="3" name="elevationsNotExists" sig="elevationsNotExists()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L890" sourceLabel="Segment.ts:890" />

_Inherited from `Segment#elevationsNotExists`_

**Overrides:&#x20;**`Segment#elevationsNotExists`

Segment with no elevations keeps the mesh of the parent with elevations, whileTerrainLoading has applied it. With no such parent the segment is plain.

<MemberHeading id="plainnormalsworkercallback" depth="3" name="_plainNormalsWorkerCallback" sig="_plainNormalsWorkerCallback()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L967" sourceLabel="Segment.ts:967" />

_Inherited from `Segment#_plainNormalsWorkerCallback`_

**Overrides:&#x20;**`Segment#_plainNormalsWorkerCallback`

Normals of the plain surface in the elevation grid, made by the plain segment worker for a segment with no elevations.

<MemberHeading id="equalizecorner" depth="3" name="_equalizeCorner" sig="_equalizeCorner(corner: number)" />

<MemberMeta badges="protected" sourceHref="/source/segment/segment-ts/#L1086" sourceLabel="Segment.ts:1086" />

_Inherited from `Segment#_equalizeCorner`_

**Overrides:&#x20;**`Segment#_equalizeCorner`

Takes the corner vertex from the owner of the point: the segment of the lowest zoom among the ones that have a corner there. The owner keeps its vertex, so the result doesn't depend on the order the segments go, and the comparison makes the vertex follow the owner without any labels.

**Parameters**

- `corner` (number) — Corner index, NW, NE, SW or SE.

<MemberHeading id="equalizecorneronside" depth="3" name="_equalizeCornerOnSide" sig="_equalizeCornerOnSide()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L1161" sourceLabel="Segment.ts:1161" />

_Inherited from `Segment#_equalizeCornerOnSide`_

**Overrides:&#x20;**`Segment#_equalizeCornerOnSide`

Puts the corner on the side of a neighbor of a lower zoom, when the point lies inside that side.

<MemberHeading id="getnormalmapsource" depth="3" name="_getNormalMapSource" sig="_getNormalMapSource()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L1479" sourceLabel="Segment.ts:1479" />

_Inherited from `Segment#_getNormalMapSource`_

**Overrides:&#x20;**`Segment#_getNormalMapSource`

The segment the normal map of this one comes from: itself, or the parent whose normal map.

<MemberHeading id="normalmapdrawn" depth="3" name="_normalMapDrawn" sig="_normalMapDrawn()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L1621" sourceLabel="Segment.ts:1621" />

_Inherited from `Segment#_normalMapDrawn`_

**Overrides:&#x20;**`Segment#_normalMapDrawn`

Called when the normal map is drawn. New normals change all the sides for the finer normal maps that took them.

<MemberHeading id="getextentcorners" depth="3" name="_getExtentCorners" sig="_getExtentCorners()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L1818" sourceLabel="Segment.ts:1818" />

_Inherited from `Segment#_getExtentCorners`_

**Overrides:&#x20;**`Segment#_getExtentCorners`

Returns the SW, NW, NE and SE corners of the segment on the ellipsoid.

<MemberHeading id="setboundsbyradii" depth="3" name="setBoundsByRadii" sig="setBoundsByRadii(minRadius: number, maxRadius: number)" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L1916" sourceLabel="Segment.ts:1916" />

_Inherited from `Segment#setBoundsByRadii`_

**Overrides:&#x20;**`Segment#setBoundsByRadii`

Sets the tile bounding volume between the terrain radii.

**Parameters**

- `minRadius` (number) — Least terrain radius.
- `maxRadius` (number) — Greatest terrain radius.

<MemberHeading id="setterrainboundingvolume" depth="3" name="setTerrainBoundingVolume" sig="setTerrainBoundingVolume(bounds: NumberArray6)" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2014" sourceLabel="Segment.ts:2014" />

_Inherited from `Segment#setTerrainBoundingVolume`_

**Overrides:&#x20;**`Segment#setTerrainBoundingVolume`

Sets the bounding volume of the terrain vertices, the plain segment volume when there are no finite vertices.

**Parameters**

- `bounds` (NumberArray6) — \[xmin, ymin, zmin, xmax, ymax, zmax].

<MemberHeading id="createplainbounds" depth="3" name="_createPlainBounds" sig="_createPlainBounds()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2025" sourceLabel="Segment.ts:2025" />

_Inherited from `Segment#_createPlainBounds`_

**Overrides:&#x20;**`Segment#_createPlainBounds`

Creates the plain segment box center and half diagonal, the LOD volume without terrain.

<MemberHeading id="setlodradius" depth="3" name="setLodRadius" sig="setLodRadius(radius: number)" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2050" sourceLabel="Segment.ts:2050" />

_Inherited from `Segment#setLodRadius`_

**Overrides:&#x20;**`Segment#setLodRadius`

Raises the LOD center over the plain segment center by the height of the median vertex radius over the surface.

**Parameters**

- `radius` (number) — Median geocentric radius of the segment vertices.

<MemberHeading id="createnormalmaptexture" depth="3" name="_createNormalMapTexture" sig="_createNormalMapTexture()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2128" sourceLabel="Segment.ts:2128" />

_Inherited from `Segment#_createNormalMapTexture`_

**Overrides:&#x20;**`Segment#_createNormalMapTexture`

Makes the normal map texture of the NormalMapCreator size, the previous one is deleted.

<MemberHeading id="getlonlat" depth="3" name="getLonLat" sig="getLonLat(lon: number, lat: number): LonLat" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2206" sourceLabel="Segment.ts:2206" />

_Inherited from `Segment#getLonLat`_

**Overrides:&#x20;**`Segment#getLonLat`

Returns the geodetic coordinates of the native point.

**Parameters**

- `lon` (number) — Native longitude.
- `lat` (number) — Native latitude.

**Returns**

- [`LonLat`](/lonlat)

<MemberHeading id="getmaterialbylayer" depth="3" name="getMaterialByLayer" sig="getMaterialByLayer(layer: Layer): Material | undefined" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L2289" sourceLabel="Segment.ts:2289" />

_Inherited from `Segment#getMaterialByLayer`_

**Overrides:&#x20;**`Segment#getMaterialByLayer`

Gets specific layer material.

**Parameters**

- `layer` ([Layer](/layer)) — Layer object.

**Returns**

- [`Material`](/material)` | undefined`

<MemberHeading
  id="getcycliclonshift"
  depth="3"
  name="_getCyclicLonShift"
  sig="_getCyclicLonShift(
	sourceExtent: Extent,
	targetExtent: Extent,
	worldWidth: number,
): number"
/>

<MemberMeta badges="protected" sourceHref="/source/segment/segment-ts/#L2302" sourceLabel="Segment.ts:2302" />

_Inherited from `Segment#_getCyclicLonShift`_

**Overrides:&#x20;**`Segment#_getCyclicLonShift`

Computes cyclic longitude shift for `sourceExtent` to align it with `targetExtent` in wrapped horizontal coordinate space (for example, Web Mercator world copies).

**Parameters**

- `sourceExtent` ([Extent](/extent)) — Source extent to shift along longitude.
- `targetExtent` ([Extent](/extent)) — Target extent used as alignment reference.
- `worldWidth` (number) — Full world width in projection units.

**Returns**

- `number` — Longitude shift to apply to `sourceExtent`.

## Instance Fields

<MemberHeading id="materials" depth="3" name="materials" sig="materials" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L507" sourceLabel="Segment.ts:507" />

_Inherited from `Segment#materials`_

**Overrides:&#x20;**`Segment#materials`
