---
title: WMS
kind: class
longname: WMS
description: Used to display WMS services as tile layers on the globe.
---

# WMS

**Extends:&#x20;**[`XYZ`](/xyz)

<SourceLink href="/source/layer/wms-ts/#L48" label="WMS.ts:48" />

Used to display WMS services as tile layers on the globe.

---

## Constructor

<Signature code="new WMS(name: string, options: Object, extra: Object): WMS" />

**Parameters**

- `name` (string) — Layer name.
- `options` (Object) — Options:
  - `options.opacity` (number, optional, default: "1.0") — Layer opacity.
  - `options.minZoom` (number, optional, default: 0) — Minimal visibility zoom level.
  - `options.maxZoom` (number, optional, default: 0) — Maximal visibility zoom level.
  - `options.attribution` (string, optional) — Layer attribution shown in the attribution area.
  - `options.isBaseLayer` (boolean, optional, default: false) — Base layer flag.
  - `options.visibility` (boolean, optional, default: true) — Layer visibility.
  - `options.url` (string) — WMS url source.
  - `options.width` (number, optional, default: 256) — Tile width.
  - `options.height` (number, optional, default: 256) — Tile height.
  - `options.layers` (string) — WMS layers string.
  - `options.version` (string, optional, default: "\\"1.1.1\\"") — WMS version.
- `extra` (Object) — Extra parameters (by WMS reference or by WMS service vendors) to pass to WMS service.

---

## Instance Methods

<MemberHeading id="abortloading" depth="3" name="abortLoading" sig="abortLoading()" />

<MemberMeta sourceHref="/source/layer/xyz-ts/#L118" sourceLabel="XYZ.ts:118" />

_Inherited from `XYZ#abortLoading`_

**Overrides:&#x20;**`XYZ#abortLoading`

Abort loading tiles.

<MemberHeading id="setvisibility" depth="3" name="setVisibility" sig="setVisibility(visibility: boolean)" />

<MemberMeta sourceHref="/source/layer/xyz-ts/#L129" sourceLabel="XYZ.ts:129" />

_Inherited from `XYZ#setVisibility`_

**Overrides:&#x20;**`XYZ#setVisibility`

Sets layer visibility.

**Parameters**

- `visibility` (boolean) — Layer visibility.

<MemberHeading id="seturl" depth="3" name="setUrl" sig="setUrl(url: string)" />

<MemberMeta sourceHref="/source/layer/xyz-ts/#L152" sourceLabel="XYZ.ts:152" />

_Inherited from `XYZ#setUrl`_

**Overrides:&#x20;**`XYZ#setUrl`

Sets imagery tiles url source template.

**Parameters**

- `url` (string) — Url template.

**Example**

```js
http://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png
where {z}, {x} and {y} - replaces by current tile values, {s} - random domain.
```

<MemberHeading id="loadmaterial" depth="3" name="loadMaterial" sig="loadMaterial(material: Material, forceLoading?: boolean)" />

<MemberMeta badges="abstract" sourceHref="/source/layer/xyz-ts/#L167" sourceLabel="XYZ.ts:167" />

_Inherited from `XYZ#loadMaterial`_

**Overrides:&#x20;**`XYZ#loadMaterial`

Start to load tile material.

**Parameters**

- `material` ([Material](/material)) — Loads current material.
- `forceLoading` (boolean, optional, default: false)

<MemberHeading id="createurl" depth="3" name="_createUrl" sig="_createUrl(segment: Segment): string" />

<MemberMeta badges="abstract,protected" sourceHref="/source/layer/xyz-ts/#L226" sourceLabel="XYZ.ts:226" />

_Inherited from `XYZ#_createUrl`_

**Overrides:&#x20;**`XYZ#_createUrl`

Creates query url.

**Parameters**

- `segment` ([Segment](/segment)) — Creates specific url for current segment.

**Returns**

- `string` — URL string.

<MemberHeading id="gethttprequeststring" depth="3" name="_getHTTPRequestString" sig="_getHTTPRequestString(segment: Segment): string" />

<MemberMeta badges="protected" sourceHref="/source/layer/xyz-ts/#L251" sourceLabel="XYZ.ts:251" />

_Inherited from `XYZ#_getHTTPRequestString`_

**Overrides:&#x20;**`XYZ#_getHTTPRequestString`

Returns actual url query string.

**Parameters**

- `segment` ([Segment](/segment)) — Segment that loads image data.

**Returns**

- `string` — URL string.

<MemberHeading id="seturlrewritecallback" depth="3" name="setUrlRewriteCallback" sig="setUrlRewriteCallback(ur: function)" />

<MemberMeta sourceHref="/source/layer/xyz-ts/#L260" sourceLabel="XYZ.ts:260" />

_Inherited from `XYZ#setUrlRewriteCallback`_

**Overrides:&#x20;**`XYZ#setUrlRewriteCallback`

Sets url rewrite callback, used for custom url rewriting for every tile loading.

**Parameters**

- `ur` (function) — The callback that returns tile custom created url.

<MemberHeading id="correctfullextent" depth="3" name="_correctFullExtent" sig="_correctFullExtent()" />

<MemberMeta badges="protected" sourceHref="/source/layer/xyz-ts/#L413" sourceLabel="XYZ.ts:413" />

_Inherited from `XYZ#_correctFullExtent`_

**Overrides:&#x20;**`XYZ#_correctFullExtent`

<MemberHeading id="hasimagerytiles" depth="3" name="hasImageryTiles" sig="hasImageryTiles(): boolean" />

<MemberMeta badges="abstract" sourceHref="/source/layer/layer-ts/#L497" sourceLabel="Layer.ts:497" />

_Inherited from `Layer#hasImageryTiles`_

**Overrides:&#x20;**`XYZ#hasImageryTiles`

Returns true if a layer has imagery tiles.

**Returns**

- `boolean` — Imagery tiles flag.

<MemberHeading id="getid" depth="3" name="getID" sig="getID(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L506" sourceLabel="Layer.ts:506" />

_Inherited from `Layer#getID`_

**Overrides:&#x20;**`XYZ#getID`

Gets layer identifier.

**Returns**

- `number` — Layer object id.

<MemberHeading id="isequal" depth="3" name="isEqual" sig="isEqual(layer: Layer): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L527" sourceLabel="Layer.ts:527" />

_Inherited from `Layer#isEqual`_

**Overrides:&#x20;**`XYZ#isEqual`

Compares layers instances.

**Parameters**

- `layer` ([Layer](/layer)) — Layer instance to compare.

**Returns**

- `boolean` — Returns true if the layer is the same instance as the input.

<MemberHeading id="assignplanet" depth="3" name="_assignPlanet" sig="_assignPlanet(planet: Planet)" />

<MemberMeta badges="abstract,protected" sourceHref="/source/layer/layer-ts/#L537" sourceLabel="Layer.ts:537" />

_Inherited from `Layer#_assignPlanet`_

**Overrides:&#x20;**`XYZ#_assignPlanet`

Assign the planet.

**Parameters**

- `planet` ([Planet](/planet)) — Planet render node.

<MemberHeading id="bindpicking" depth="3" name="_bindPicking" sig="_bindPicking()" />

<MemberMeta badges="abstract,protected" sourceHref="/source/layer/layer-ts/#L577" sourceLabel="Layer.ts:577" />

_Inherited from `Layer#_bindPicking`_

**Overrides:&#x20;**`XYZ#_bindPicking`

Assign picking color to the layer.

<MemberHeading id="addto" depth="3" name="addTo" sig="addTo(planet: Planet)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L586" sourceLabel="Layer.ts:586" />

_Inherited from `Layer#addTo`_

**Overrides:&#x20;**`XYZ#addTo`

Adds layer to the planet.

**Parameters**

- `planet` ([Planet](/planet)) — Adds layer to the planet.

<MemberHeading id="remove" depth="3" name="remove" sig="remove(): Layer" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L597" sourceLabel="Layer.ts:597" />

_Inherited from `Layer#remove`_

**Overrides:&#x20;**`XYZ#remove`

Removes from a planet.

**Returns**

- [`Layer`](/layer) — This layer.

<MemberHeading id="clear" depth="3" name="clear" sig="clear()" />

<MemberMeta badges="abstract" sourceHref="/source/layer/layer-ts/#L623" sourceLabel="Layer.ts:623" />

_Inherited from `Layer#clear`_

**Overrides:&#x20;**`XYZ#clear`

Clears layer material.

<MemberHeading id="setattribution" depth="3" name="setAttribution" sig="setAttribution(html: string)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L642" sourceLabel="Layer.ts:642" />

_Inherited from `Layer#setAttribution`_

**Overrides:&#x20;**`XYZ#setAttribution`

Sets layer attribution text.

**Parameters**

- `html` (string) — HTML string that represents layer attribution.

<MemberHeading id="getattribution" depth="3" name="getAttribution" sig="getAttribution(): string" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L654" sourceLabel="Layer.ts:654" />

_Inherited from `Layer#getAttribution`_

**Overrides:&#x20;**`XYZ#getAttribution`

Gets layer attribution.

**Returns**

- `string` — Layer attribution.

<MemberHeading id="setheight" depth="3" name="setHeight" sig="setHeight(height: number)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L663" sourceLabel="Layer.ts:663" />

_Inherited from `Layer#setHeight`_

**Overrides:&#x20;**`XYZ#setHeight`

Sets height over the ground.

**Parameters**

- `height` (number) — Layer height.

<MemberHeading id="getheight" depth="3" name="getHeight" sig="getHeight(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L673" sourceLabel="Layer.ts:673" />

_Inherited from `Layer#getHeight`_

**Overrides:&#x20;**`XYZ#getHeight`

Gets layer height.

**Returns**

- `number`

<MemberHeading id="setzindex" depth="3" name="setZIndex" sig="setZIndex(zIndex: number)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L682" sourceLabel="Layer.ts:682" />

_Inherited from `Layer#setZIndex`_

**Overrides:&#x20;**`XYZ#setZIndex`

Sets z-index.

**Parameters**

- `zIndex` (number) — Layer z-index.

<MemberHeading id="getzindex" depth="3" name="getZIndex" sig="getZIndex(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L692" sourceLabel="Layer.ts:692" />

_Inherited from `Layer#getZIndex`_

**Overrides:&#x20;**`XYZ#getZIndex`

Gets z-index.

**Returns**

- `number`

<MemberHeading id="bringtofront" depth="3" name="bringToFront" sig="bringToFront()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L700" sourceLabel="Layer.ts:700" />

_Inherited from `Layer#bringToFront`_

**Overrides:&#x20;**`XYZ#bringToFront`

Sets z-index to the maximum value relative to other layers on the planet.

<MemberHeading id="isbaselayer" depth="3" name="isBaseLayer" sig="isBaseLayer(): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L715" sourceLabel="Layer.ts:715" />

_Inherited from `Layer#isBaseLayer`_

**Overrides:&#x20;**`XYZ#isBaseLayer`

Returns true if the layer is a base.

**Returns**

- `boolean` — Base layer flag.

<MemberHeading id="setbaselayer" depth="3" name="setBaseLayer" sig="setBaseLayer(isBaseLayer: boolean)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L724" sourceLabel="Layer.ts:724" />

_Inherited from `Layer#setBaseLayer`_

**Overrides:&#x20;**`XYZ#setBaseLayer`

Sets base layer type flag.

**Parameters**

- `isBaseLayer` (boolean)

<MemberHeading id="getvisibility" depth="3" name="getVisibility" sig="getVisibility(): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L820" sourceLabel="Layer.ts:820" />

_Inherited from `Layer#getVisibility`_

**Overrides:&#x20;**`XYZ#getVisibility`

Gets layer visibility.

**Returns**

- `boolean` — Layer visibility.

<MemberHeading id="setextent" depth="3" name="setExtent" sig="setExtent(extent: Extent)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L829" sourceLabel="Layer.ts:829" />

_Inherited from `Layer#setExtent`_

**Overrides:&#x20;**`XYZ#setExtent`

Sets visible geographical extent.

**Parameters**

- `extent` ([Extent](/extent)) — Layer visible geographical extent.

<MemberHeading id="getextent" depth="3" name="getExtent" sig="getExtent(): Extent" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L854" sourceLabel="Layer.ts:854" />

_Inherited from `Layer#getExtent`_

**Overrides:&#x20;**`XYZ#getExtent`

Gets layer extent.

**Returns**

- [`Extent`](/extent) — Layer geodetic extent.

<MemberHeading id="getextentmerc" depth="3" name="getExtentMerc" sig="getExtentMerc(): Extent" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L863" sourceLabel="Layer.ts:863" />

_Inherited from `Layer#getExtentMerc`_

**Overrides:&#x20;**`XYZ#getExtentMerc`

Gets layer web-mercator extent.

**Returns**

- [`Extent`](/extent) — Layer extent.

<MemberHeading id="flyextent" depth="3" name="flyExtent" sig="flyExtent()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L871" sourceLabel="Layer.ts:871" />

_Inherited from `Layer#flyExtent`_

**Overrides:&#x20;**`XYZ#flyExtent`

Fly extent.

<MemberHeading id="viewextent" depth="3" name="viewExtent" sig="viewExtent()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L879" sourceLabel="Layer.ts:879" />

_Inherited from `Layer#viewExtent`_

**Overrides:&#x20;**`XYZ#viewExtent`

View extent.

## Instance Fields

<MemberHeading id="imagewidth" depth="3" name="imageWidth" sig="imageWidth: number" />

<MemberMeta sourceHref="/source/layer/wms-ts/#L92" sourceLabel="WMS.ts:92" />

WMS tile width.

<MemberHeading id="imageheight" depth="3" name="imageHeight" sig="imageHeight: number" />

<MemberMeta sourceHref="/source/layer/wms-ts/#L99" sourceLabel="WMS.ts:99" />

WMS tile height.

<MemberHeading id="isidle" depth="3" name="isIdle" sig="isIdle" />

<MemberMeta sourceHref="/source/layer/xyz-ts/#L106" sourceLabel="XYZ.ts:106" />

_Inherited from `XYZ#isIdle`_

**Overrides:&#x20;**`XYZ#isIdle`

<MemberHeading id="pickingcolor" depth="3" name="_pickingColor" sig="_pickingColor: Vec3" />

<MemberMeta badges="protected" sourceHref="/source/layer/layer-ts/#L319" sourceLabel="Layer.ts:319" />

_Inherited from `Layer#_pickingColor`_

**Overrides:&#x20;**`XYZ#_pickingColor`

Layer picking color. Assign when added to the planet.

<MemberHeading id="name" depth="3" name="name" sig="name: string" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L361" sourceLabel="Layer.ts:361" />

_Inherited from `Layer#name`_

**Overrides:&#x20;**`XYZ#name`

Layer user name.

<MemberHeading id="nighttexturecoefficient" depth="3" name="nightTextureCoefficient" sig="nightTextureCoefficient: number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L471" sourceLabel="Layer.ts:471" />

_Inherited from `Layer#nightTextureCoefficient`_

**Overrides:&#x20;**`XYZ#nightTextureCoefficient`

Night texture blending coefficient.

<MemberHeading id="id" depth="3" name="_id" sig="_id" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L517" sourceLabel="Layer.ts:517" />

_Inherited from `Layer#_id`_

**Overrides:&#x20;**`XYZ#_id`

<MemberHeading id="planet" depth="3" name="planet" sig="planet" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L633" sourceLabel="Layer.ts:633" />

_Inherited from `Layer#planet`_

**Overrides:&#x20;**`XYZ#planet`

Returns planet instance.
