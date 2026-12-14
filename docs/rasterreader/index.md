---
title: RasterReader
kind: class
longname: RasterReader
description: Reads a georeferenced raster pyramid into map tiles. The base class projects the tile into the raster, selects the pyramid level and the source window, and resamples the window into the tile. A subclass opens the source and reads the window of a level.
---

# RasterReader

<SourceLink href="/source/layer/geotiff/rasterreader-ts/#L110" label="RasterReader.ts:110" />

Reads a georeferenced raster pyramid into map tiles.

The base class projects the tile into the raster, selects the pyramid level and the source window, and resamples the window into the tile. A subclass opens the source and reads the window of a level.

---

## Constructor

<Signature code="new RasterReader(options): RasterReader" />

---

## Instance Methods

<MemberHeading id="release" depth="3" name="_release" sig="_release()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L179" sourceLabel="RasterReader.ts:179" />

Releases the decoding resources once the reader is destroyed and the last read is over.

<MemberHeading id="setrenderoptions" depth="3" name="setRenderOptions" sig="setRenderOptions()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L184" sourceLabel="RasterReader.ts:184" />

Applies rendering options that affect decoding: nodata masking and the resampling method.

<MemberHeading id="readtilerasters" depth="3" name="readTileRasters" sig="readTileRasters(segment, tileSize, readSamples)" />

<MemberMeta badges="async" sourceHref="/source/layer/geotiff/rasterreader-ts/#L209" sourceLabel="RasterReader.ts:209" />

Reads raster data for a tile and warps it into the tile grid.

Source pixel coordinates are calculated in the nodes of a coarse grid and interpolated in between, so rotated grids (UTM and other projected systems) land on the tile without seams.

**Parameters**

- `segment` — The segment of the tile, its extent, projection and points.
- `tileSize` (default: 256) — Output tile size in pixels.
- `readSamples` — Band indexes to read.

**Returns**

- Tile rasters, null for a tile out of the raster. A failed read rejects.

<MemberHeading id="setgeoreference" depth="3" name="_setGeoreference" sig="_setGeoreference(bbox, crsCode, helper)" />

<MemberMeta badges="async" sourceHref="/source/layer/geotiff/rasterreader-ts/#L360" sourceLabel="RasterReader.ts:360" />

Sets the native bounding box and the CRS, and calculates the WGS84 extent of the raster.

**Parameters**

- `bbox` — Bounding box in the native coordinates \[minX, minY, maxX, maxY].
- `crsCode` — EPSG code of the native coordinates, 0 when they are given by a definition.
- `helper` — Projection helper of a proj4 or WKT definition, it takes the place of the code.

<MemberHeading id="resolveprojection" depth="3" name="_resolveProjection" sig="_resolveProjection()" />

<MemberMeta badges="async" sourceHref="/source/layer/geotiff/rasterreader-ts/#L406" sourceLabel="RasterReader.ts:406" />

Returns the projection helper of the CRS, null if there is none. A projection that proj4 does not know is taken from the EPSG registry first, so the source is read once. Lon/lat and Web Mercator need no helper.

<MemberHeading id="projecttoraster" depth="3" name="_projectToRaster" sig="_projectToRaster()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L420" sourceLabel="RasterReader.ts:420" />

Projects a lon/lat point into the raster coordinates, normalized to 0..1.

<MemberHeading id="griderror" depth="3" name="_gridError" sig="_gridError()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L481" sourceLabel="RasterReader.ts:481" />

Interpolation error of the grid, measured in tile pixels. In every cell the interpolated center is compared with the exact projection of that center.

<MemberHeading id="createtilegrid" depth="3" name="_createTileGrid" sig="_createTileGrid()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L520" sourceLabel="RasterReader.ts:520" />

Builds the sampling grid, refining it until the interpolation error becomes small enough. Almost affine cases, such as a UTM raster on a zoomed in tile, stay on the coarsest grid.

<MemberHeading id="createsegmentpointfunc" depth="3" name="_createSegmentPointFunc" sig="_createSegmentPointFunc()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L543" sourceLabel="RasterReader.ts:543" />

Tile points from the segment itself, so any segment projection goes, a cube tile is not a lon/lat rectangle. The longitudes stay next to the one of the tile center, so a tile on the antimeridian doesn't jump across the raster. A point on a pole takes the longitude of the point next to it down its tile column: a column of a lon/lat tile keeps its own, a cube tile corner takes the one of its side. Then the whole tile is moved by \_tileLonShift.

<MemberHeading id="tilelonshift" depth="3" name="_tileLonShift" sig="_tileLonShift()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L580" sourceLabel="RasterReader.ts:580" />

Degrees added to the longitudes of the whole tile before they are projected into the raster, so a raster of 0..360 longitudes takes a western tile without a cut at its edges.

<MemberHeading id="getalignedorigin" depth="3" name="_getAlignedOrigin" sig="_getAlignedOrigin()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L644" sourceLabel="RasterReader.ts:644" />

Returns the image column and row of the tile when tile pixels match the source grid, so its rows are copied without resampling; otherwise null.

<MemberHeading id="copyrasters" depth="3" name="_copyRasters" sig="_copyRasters()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L675" sourceLabel="RasterReader.ts:675" />

Returns the tile rasters copied from the window rows starting at the origin, the same as the nearest resampling gives; tile pixels out of the image stay NaN.

<MemberHeading id="getusernodata" depth="3" name="_getUserNoData" sig="_getUserNoData()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L721" sourceLabel="RasterReader.ts:721" />

NoData value set in the options, null when masking is turned off, undefined when it is not set.

<MemberHeading id="geteffectivenodata" depth="3" name="_getEffectiveNoData" sig="_getEffectiveNoData()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L738" sourceLabel="RasterReader.ts:738" />

NoData value that masks pixels, or null when masking is turned off. Layer options take precedence over the file metadata.

<MemberHeading id="destroy" depth="3" name="destroy" sig="destroy()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L756" sourceLabel="RasterReader.ts:756" />

Stops reading, the decoding resources are released once the last read is over.
