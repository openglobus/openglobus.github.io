---
title: GeoTIFFLayer
kind: class
longname: GeoTIFFLayer
description: GeoTIFFLayer renders Cloud Optimized GeoTIFF (COG) and standard GeoTIFF rasters onto the OpenGlobus 3D globe using progressive overview pyramid tiles.
---

# GeoTIFFLayer

<SourceLink href="/source/layer/geotifflayer-ts/#L63" label="GeoTIFFLayer.ts:63" />

GeoTIFFLayer renders Cloud Optimized GeoTIFF (COG) and standard GeoTIFF rasters onto the OpenGlobus 3D globe using progressive overview pyramid tiles.

---

## Constructor

<Signature code="new GeoTIFFLayer(name, options): GeoTIFFLayer" />

---

## Instance Methods

<MemberHeading id="createreader" depth="3" name="_createReader" sig="_createReader()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L135" sourceLabel="GeoTIFFLayer.ts:135" />

Creates the reader of the layer source, a subclass may read another raster format.

<MemberHeading id="initreader" depth="3" name="_initReader" sig="_initReader()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L145" sourceLabel="GeoTIFFLayer.ts:145" />

Opens the layer source. Also used to reopen it when the layer returns to the planet.

<MemberHeading id="updatenativezoom" depth="3" name="_updateNativeZoom" sig="_updateNativeZoom()" />

<MemberMeta badges="protected" sourceHref="/source/layer/geotifflayer-ts/#L201" sourceLabel="GeoTIFFLayer.ts:201" />

Finds the native zoom of the sources for the tile size of the planet strategy, the sources open before or after the layer gets to the planet. Deeper tiles take the texture of the native zoom tile.

<MemberHeading id="setrenderoptions" depth="3" name="setRenderOptions" sig="setRenderOptions()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L266" sourceLabel="GeoTIFFLayer.ts:266" />

Updates rendering options and re-renders active textures in place.

<MemberHeading id="reloadtiles" depth="3" name="_reloadTiles" sig="_reloadTiles()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L324" sourceLabel="GeoTIFFLayer.ts:324" />

Reloads all tiles: cancels pending requests, clears caches, and clears quadtree materials.

<MemberHeading id="clearcache" depth="3" name="clearCache" sig="clearCache()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L347" sourceLabel="GeoTIFFLayer.ts:347" />

Clears decoded in-memory tile and raster caches.

<MemberHeading id="applytileimage" depth="3" name="_applyTileImage" sig="_applyTileImage()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L786" sourceLabel="GeoTIFFLayer.ts:786" />

Shows the image of a read tile and dispatches the load event. A subclass may hold the image, or drop a stale one and enqueue the tile again.

<MemberHeading id="ontilerequestend" depth="3" name="_onTileRequestEnd" sig="_onTileRequestEnd()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L798" sourceLabel="GeoTIFFLayer.ts:798" />

Called when a tile request is over, after it succeeded or failed.

<MemberHeading id="rendertileimage" depth="3" name="_renderTileImage" sig="_renderTileImage()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L804" sourceLabel="GeoTIFFLayer.ts:804" />

Renders the tile rasters into an image that goes straight into the tile texture. The previous image of the tile is reused, so restyling does not allocate.

<MemberHeading id="refreshcachedtile" depth="3" name="_refreshCachedTile" sig="_refreshCachedTile()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L816" sourceLabel="GeoTIFFLayer.ts:816" />

Renders the tile and puts it into the cache, reusing the image that is already there.
