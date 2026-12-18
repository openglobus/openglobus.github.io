---
title: GeoTiffTerrain
kind: class
longname: GeoTiffTerrain
description: Terrain with the heights of a GeoTIFF or COG elevation band.
---

# GeoTiffTerrain

**Extends:&#x20;**[`ProceduralTerrain`](/proceduralterrain)

<SourceLink href="/source/terrain/geotiffterrain-ts/#L54" label="GeoTiffTerrain.ts:54" />

Terrain with the heights of a GeoTIFF or COG elevation band.

---

## Constructor

<Signature
  code="new GeoTiffTerrain(
	name?: string,
	options: IGeoTiffTerrainParams,
): GeoTiffTerrain"
/>

**Parameters**

- `name` (string, optional, default: "\\"GeoTiffTerrain\\"") — Terrain provider name.
- `options` (IGeoTiffTerrainParams) — Provider options:
  - `options.src` (string | Blob | File | ArrayBuffer, optional) — GeoTIFF url or binary.
  - `options.sources` (Array.\<IGeoTIFFSourceItem>, optional) — GeoTIFF sources of one mosaic instead of src. Where they overlap the heights of the first one are taken, so the more detailed ones go first.
  - `options.sampleSize` (number, optional, default: 256) — Pixels by the segment side read from the GeoTIFF, power of two, not less than plainGridSize. The GeoTIFF overview is taken by them.
  - `options.band` (number, optional, default: 1) — Elevation band.
  - `options.attribution` (string, optional, default: "\\"\\"") — Elevation source attribution shown in the attribution area.
  - `options.plainGridSize` (number, optional, default: 128) — Elevation grid size.
  - `options.maxZoom` (number, optional, default: 21) — Last zoom of the segment heights, the last zoom of the default grid sizes.
  - `options.maxNativeZoom` (number, optional) — Last zoom of the GeoTIFF reads, by default, the first zoom which sampleSize pixels are not larger than the GeoTIFF ones, of the most detailed source in a mosaic. The tile size is the one of the planet quad tree strategy. Deeper segments are its subdivision levels.
  - `options.geoidSrc` (string | null, optional, default: "\\"https\://openglobus.org/geoid/egm84-30.pgm\\"") — Geoid model URL, null for no geoid. Undefined is the same as not given.
  - `options.noDataValues` (Array.\<number>, optional, default: "\[-10000]") — Heights of no data, GeoTIFF nodata pixels become the first one.
  - `options.nodata` (number | null, optional) — GeoTIFF nodata value, from the GeoTIFF by default.
  - `options.crs` (number | string, optional) — GeoTIFF CRS, when the GeoTIFF has another one or none: 2193, "EPSG:2193", "+proj=..." or WKT.
  - `options.projFunc` (ProjFunc, optional) — Returns { project, unproject } functions of a CRS code, for a projection that crs can not define.
  - `options.workerPoolSize` (number, optional) — Number of decompression workers of the terrain own pool, by default, the pool is shared with other GeoTIFF terrains and layers.
  - `options.geotiffWorkerPool` (Pool, optional) — geotiff.js worker pool to use, the terrain does not destroy it.

---

## Instance Methods

<MemberHeading id="openreader" depth="3" name="_openReader" sig="_openReader()" />

<MemberMeta sourceHref="/source/terrain/geotiffterrain-ts/#L96" sourceLabel="GeoTiffTerrain.ts:96" />

Opens the sources. Also used to open them again when the terrain is active again.

<MemberHeading id="whenready" depth="3" name="whenReady" sig="whenReady()" />

<MemberMeta sourceHref="/source/terrain/geotiffterrain-ts/#L145" sourceLabel="GeoTiffTerrain.ts:145" />

Resolves when the sources are open, rejects with the error when they do not open.

<MemberHeading id="flyextent" depth="3" name="flyExtent" sig="flyExtent()" />

<MemberMeta sourceHref="/source/terrain/geotiffterrain-ts/#L182" sourceLabel="GeoTiffTerrain.ts:182" />

**Overrides:&#x20;**`ProceduralTerrain#flyExtent`

Flies over the highest point of the GeoTIFF: the heights of the extent center may be not loaded or no data.

<MemberHeading id="getheightasync" depth="3" name="getHeightAsync" sig="getHeightAsync()" />

<MemberMeta sourceHref="/source/terrain/proceduralterrain-ts/#L183" sourceLabel="ProceduralTerrain.ts:183" />

_Inherited from `ProceduralTerrain#getHeightAsync`_

**Overrides:&#x20;**`ProceduralTerrain#getHeightAsync`

Returns the height under the point from the zoom tile heights, they are made for the request if there are none. Calls back right away and returns true when the heights are ready.

<MemberHeading id="getsegmentheights" depth="3" name="_getSegmentHeights" sig="_getSegmentHeights()" />

<MemberMeta sourceHref="/source/terrain/proceduralterrain-ts/#L268" sourceLabel="ProceduralTerrain.ts:268" />

_Inherited from `ProceduralTerrain#_getSegmentHeights`_

**Overrides:&#x20;**`ProceduralTerrain#_getSegmentHeights`

Returns the segment heights, or the promise of them while they are made. Every tile heights are requested once, failed requests are made again next time.

<MemberHeading id="getlevelheights" depth="3" name="_getLevelHeights" sig="_getLevelHeights()" />

<MemberMeta sourceHref="/source/terrain/proceduralterrain-ts/#L313" sourceLabel="ProceduralTerrain.ts:313" />

_Inherited from `ProceduralTerrain#_getLevelHeights`_

**Overrides:&#x20;**`ProceduralTerrain#_getLevelHeights`

Returns the subdivision level heights of the maxNativeZoom segment, made of its pixels when they are needed. Levels end at the vertex grid, deeper segments have no heights and take the terrain of the level above.

<MemberHeading id="getnativesegment" depth="3" name="_getNativeSegment" sig="_getNativeSegment()" />

<MemberMeta sourceHref="/source/terrain/proceduralterrain-ts/#L349" sourceLabel="ProceduralTerrain.ts:349" />

_Inherited from `ProceduralTerrain#_getNativeSegment`_

**Overrides:&#x20;**`ProceduralTerrain#_getNativeSegment`

Returns the maxNativeZoom segment of the deeper segment, out of the quad tree for the height requests.

<MemberHeading id="togridheights" depth="3" name="_toGridHeights" sig="_toGridHeights()" />

<MemberMeta sourceHref="/source/terrain/proceduralterrain-ts/#L389" sourceLabel="ProceduralTerrain.ts:389" />

_Inherited from `ProceduralTerrain#_toGridHeights`_

**Overrides:&#x20;**`ProceduralTerrain#_toGridHeights`

Returns the grid heights of the segment, or the promise of them the worker makes. The maxNativeZoom segment with subdivision levels keeps its pixels to make them.

<MemberHeading id="seturlrewritecallback" depth="3" name="setUrlRewriteCallback" sig="setUrlRewriteCallback(ur: UrlRewriteFunc)" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L269" sourceLabel="EmptyTerrain.ts:269" />

_Inherited from `EmptyTerrain#setUrlRewriteCallback`_

**Overrides:&#x20;**`ProceduralTerrain#setUrlRewriteCallback`

Sets url rewrite callback, used for custom url rewriting for every tile loading.

**Parameters**

- `ur` (UrlRewriteFunc) — The callback that returns tile custom created url.

<MemberHeading id="setattribution" depth="3" name="setAttribution" sig="setAttribution(html: string)" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L284" sourceLabel="EmptyTerrain.ts:284" />

_Inherited from `EmptyTerrain#setAttribution`_

**Overrides:&#x20;**`ProceduralTerrain#setAttribution`

Sets terrain provider attribution text.

**Parameters**

- `html` (string) — HTML string that represents terrain provider attribution.

<MemberHeading id="getattribution" depth="3" name="getAttribution" sig="getAttribution(): string" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L296" sourceLabel="EmptyTerrain.ts:296" />

_Inherited from `EmptyTerrain#getAttribution`_

**Overrides:&#x20;**`ProceduralTerrain#getAttribution`

Gets terrain provider attribution.

**Returns**

- `string` — Terrain provider attribution.

<MemberHeading id="handlesegmentterrain" depth="3" name="handleSegmentTerrain" sig="handleSegmentTerrain(segment: Segment)" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L354" sourceLabel="EmptyTerrain.ts:354" />

_Inherited from `EmptyTerrain#handleSegmentTerrain`_

**Overrides:&#x20;**`ProceduralTerrain#handleSegmentTerrain`

Loads or creates segment elevation data.

**Parameters**

- `segment` ([Segment](/segment)) — Segment to create elevation data.

<MemberHeading id="getextent" depth="3" name="getExtent" sig="getExtent(): Extent" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L369" sourceLabel="EmptyTerrain.ts:369" />

_Inherited from `EmptyTerrain#getExtent`_

**Overrides:&#x20;**`ProceduralTerrain#getExtent`

Returns the terrain extent, the whole globe by default.

**Returns**

- [`Extent`](/extent)

<MemberHeading id="getmaxheight" depth="3" name="getMaxHeight" sig="getMaxHeight(): number" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L386" sourceLabel="EmptyTerrain.ts:386" />

_Inherited from `EmptyTerrain#getMaxHeight`_

**Overrides:&#x20;**`ProceduralTerrain#getMaxHeight`

Returns the highest terrain point over the ellipsoid with the terrain height factor, in meters.

**Returns**

- `number`

<MemberHeading id="getcacheinfo" depth="3" name="getCacheInfo" sig="getCacheInfo(): ITerrainCacheInfo | null" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L409" sourceLabel="EmptyTerrain.ts:409" />

_Inherited from `EmptyTerrain#getCacheInfo`_

**Overrides:&#x20;**`ProceduralTerrain#getCacheInfo`

Returns the cache state, null when the terrain has no cache.

**Returns**

- `ITerrainCacheInfo | null`

## Instance Fields

<MemberHeading id="name" depth="3" name="name" sig="name: string" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L253" sourceLabel="EmptyTerrain.ts:253" />

_Inherited from `EmptyTerrain#name`_

**Overrides:&#x20;**`ProceduralTerrain#name`

Provider name.

<MemberHeading id="iconsrc" depth="3" name="iconSrc" sig="iconSrc" />

<MemberMeta sourceHref="/source/terrain/emptyterrain-ts/#L305" sourceLabel="EmptyTerrain.ts:305" />

_Inherited from `EmptyTerrain#iconSrc`_

**Overrides:&#x20;**`ProceduralTerrain#iconSrc`

Gets terrain provider icon.

**Returns**

- `string | null` — Icon source.
