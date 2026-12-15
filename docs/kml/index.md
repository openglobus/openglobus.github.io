---
title: KML
kind: class
longname: KML
description: Layer to render KML files.
---

# KML

**Extends:&#x20;**[`Vector`](/vector)

<SourceLink href="/source/layer/kml-ts/#L22" label="KML.ts:22" />

Layer to render KML files.

---

## Constructor

<Signature code="new KML(name: string, options?: IKMLParams): KML" />

**Parameters**

- `name` (string) — Layer name.
- `options` (IKMLParams, optional) — KML layer options.

---

## Instance Methods

<MemberHeading id="parsekmlcoordinates" depth="3" name="_parseKMLcoordinates" sig="_parseKMLcoordinates(): Array.<Array.<number>>" />

<MemberMeta badges="protected" sourceHref="/source/layer/kml-ts/#L67" sourceLabel="KML.ts:67" />

**Returns**

- `Array.<Array.<number>>` — Array of `[longitude, latitude, altitude?]`.

<MemberHeading
  id="convertcoordonatesintoentities"
  depth="3"
  name="_convertCoordonatesIntoEntities"
  sig="_convertCoordonatesIntoEntities(
	coordinates: Array.<Array.<Array.<Array.<number>>>>,
	color: string,
	billboard?: IBillboardParams,
): Object"
/>

<MemberMeta badges="protected" sourceHref="/source/layer/kml-ts/#L211" sourceLabel="KML.ts:211" />

Creates billboards or polylines from array of lonlat.

**Parameters**

- `coordinates` (Array.\<Array.\<Array.\<Array.\<number>>>>) — Coordinates grouped by files and paths.
- `color` (string) — Polyline color.
- `billboard` (IBillboardParams, optional) — Billboard options.

**Returns**

- `Object`

<MemberHeading id="getxmlcontent" depth="3" name="_getXmlContent" sig="_getXmlContent(): Promise.<XMLDocument>" />

<MemberMeta badges="protected" sourceHref="/source/layer/kml-ts/#L253" sourceLabel="KML.ts:253" />

**Returns**

- `Promise.<XMLDocument>`

<MemberHeading
  id="addkmlfromfiles"
  depth="3"
  name="addKmlFromFiles"
  sig="addKmlFromFiles(
	kmls: Array.<Blob>,
	color?: string,
	billboard?: IBillboardParams,
): Promise.<{entities: Array.<Entity>, extent: Extent}>"
/>

<MemberMeta badges="async" sourceHref="/source/layer/kml-ts/#L278" sourceLabel="KML.ts:278" />

**Parameters**

- `kmls` (Array.\<Blob>) — KML files.
- `color` (string, optional) — Polyline color.
- `billboard` (IBillboardParams, optional) — Billboard options.

**Returns**

- `Promise.<{entities: Array.<`[`Entity`](/entity)`>, extent: `[`Extent`](/extent)`}>`

<MemberHeading id="setcolor" depth="3" name="setColor" sig="setColor(color: string)" />

<MemberMeta sourceHref="/source/layer/kml-ts/#L296" sourceLabel="KML.ts:296" />

**Parameters**

- `color` (string) — Layer color.

<MemberHeading
  id="addkmlfromurl"
  depth="3"
  name="addKmlFromUrl"
  sig="addKmlFromUrl(
	url: string,
	color?: string,
	billboard?: Billboard | IBillboardParams,
): Promise.<{entities: Array.<Entity>, extent: Extent}>"
/>

<MemberMeta badges="async" sourceHref="/source/layer/kml-ts/#L325" sourceLabel="KML.ts:325" />

**Parameters**

- `url` (string) — URL of the KML to display. For example: './myFile.kml' or 'http\://mySite/myFile.kml'.
- `color` (string, optional) — Polyline color.
- `billboard` ([Billboard](/billboard) | IBillboardParams, optional) — Billboard options.

**Returns**

- `Promise.<{entities: Array.<`[`Entity`](/entity)`>, extent: `[`Extent`](/extent)`}>`

<MemberHeading id="addto" depth="3" name="addTo" sig="addTo(planet: Planet)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L400" sourceLabel="Vector.ts:400" />

_Inherited from `Vector#addTo`_

**Overrides:&#x20;**`Vector#addTo`

Adds layer to the planet.

**Parameters**

- `planet` ([Planet](/planet)) — Planet scene object.

<MemberHeading id="getentities" depth="3" name="getEntities" sig="getEntities(): Array.<Entity>" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L434" sourceLabel="Vector.ts:434" />

_Inherited from `Vector#getEntities`_

**Overrides:&#x20;**`Vector#getEntities`

Returns stored entities.

**Returns**

- `Array.<`[`Entity`](/entity)`>` — Stored entities.

<MemberHeading id="add" depth="3" name="add" sig="add(entity: Entity): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L444" sourceLabel="Vector.ts:444" />

_Inherited from `Vector#add`_

**Overrides:&#x20;**`Vector#add`

Adds entity to the layer.

**Parameters**

- `entity` ([Entity](/entity)) — Entity.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="insert" depth="3" name="insert" sig="insert(entity: Entity, index: Number): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L462" sourceLabel="Vector.ts:462" />

_Inherited from `Vector#insert`_

**Overrides:&#x20;**`Vector#insert`

Adds entity to the layer in the index position.

**Parameters**

- `entity` ([Entity](/entity)) — Entity.
- `index` (Number) — Index position.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="addentities" depth="3" name="addEntities" sig="addEntities(entities: Array.<Entity>): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L535" sourceLabel="Vector.ts:535" />

_Inherited from `Vector#addEntities`_

**Overrides:&#x20;**`Vector#addEntities`

Adds entity array to the layer.

**Parameters**

- `entities` (Array.\<[Entity](/entity)>) — Entities array.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="removeentity" depth="3" name="removeEntity" sig="removeEntity(entity: Entity): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L549" sourceLabel="Vector.ts:549" />

_Inherited from `Vector#removeEntity`_

**Overrides:&#x20;**`Vector#removeEntity`

Remove entity from layer. TODO: memory leaks.

**Parameters**

- `entity` ([Entity](/entity)) — Entity to remove.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="reindexentitiesarray" depth="3" name="_reindexEntitiesArray" sig="_reindexEntitiesArray(startIndex: number)" />

<MemberMeta badges="protected" sourceHref="/source/layer/vector-ts/#L622" sourceLabel="Vector.ts:622" />

_Inherited from `Vector#_reindexEntitiesArray`_

**Overrides:&#x20;**`Vector#_reindexEntitiesArray`

Refresh collected entities indexes from startIndex entities collection array position.

**Parameters**

- `startIndex` (number) — Entity array index.

<MemberHeading id="removeentities" depth="3" name="removeEntities" sig="removeEntities(entities: Array.<Entity>): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L635" sourceLabel="Vector.ts:635" />

_Inherited from `Vector#removeEntities`_

**Overrides:&#x20;**`Vector#removeEntities`

Removes entities from layer.

**Parameters**

- `entities` (Array.\<[Entity](/entity)>) — Entity array.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="clear" depth="3" name="clear" sig="clear()" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L659" sourceLabel="Vector.ts:659" />

_Inherited from `Vector#clear`_

**Overrides:&#x20;**`Vector#clear`

Clear the layer.

<MemberHeading id="each" depth="3" name="each" sig="each(callback: function)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L698" sourceLabel="Vector.ts:698" />

_Inherited from `Vector#each`_

**Overrides:&#x20;**`Vector#each`

Safety entities loop.

**Parameters**

- `callback` (function) — Entity callback.

<MemberHeading id="setentities" depth="3" name="setEntities" sig="setEntities(entities: Array.<Entity>): Vector" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L712" sourceLabel="Vector.ts:712" />

_Inherited from `Vector#setEntities`_

**Overrides:&#x20;**`Vector#setEntities`

Removes current entities from layer and adds new entities.

**Parameters**

- `entities` (Array.\<[Entity](/entity)>) — New entity array.

**Returns**

- [`Vector`](/vector)

<MemberHeading id="bindeventsdefault" depth="3" name="_bindEventsDefault" sig="_bindEventsDefault(entityCollection)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L773" sourceLabel="Vector.ts:773" />

_Inherited from `Vector#_bindEventsDefault`_

**Overrides:&#x20;**`Vector#_bindEventsDefault`

**Parameters**

- `entityCollection`

* **TODO:**
  - (refactoring) could be used in something like bindEntityCollectionQuad(...)

<MemberHeading id="settime" depth="3" name="setTime" sig="setTime(time: number)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L864" sourceLabel="Vector.ts:864" />

_Inherited from `Vector#setTime`_

**Overrides:&#x20;**`Vector#setTime`

Sets the current time of polylines and strips with path times.

**Parameters**

- `time` (number) — Time in the same units as the path times.

<MemberHeading id="settimeopacity" depth="3" name="setTimeOpacity" sig="setTimeOpacity(past: number, future: number)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L875" sourceLabel="Vector.ts:875" />

_Inherited from `Vector#setTimeOpacity`_

**Overrides:&#x20;**`Vector#setTimeOpacity`

Sets opacity multipliers of the path parts passed and ahead of the current time.

**Parameters**

- `past` (number) — Multiplier up to the current time.
- `future` (number) — Multiplier after the current time.

<MemberHeading id="loadmaterial" depth="3" name="loadMaterial" sig="loadMaterial(material: Material)" />

<MemberMeta badges="abstract" sourceHref="/source/layer/vector-ts/#L985" sourceLabel="Vector.ts:985" />

_Inherited from `Vector#loadMaterial`_

**Overrides:&#x20;**`Vector#loadMaterial`

Start to load tile material.

**Parameters**

- `material` ([Material](/material)) — Current material.

<MemberHeading id="abortmaterialloading" depth="3" name="abortMaterialLoading" sig="abortMaterialLoading(material: Material)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L1007" sourceLabel="Vector.ts:1007" />

_Inherited from `Vector#abortMaterialLoading`_

Abort exact material loading.

**Parameters**

- `material` ([Material](/material)) — Segment material.

<MemberHeading id="hasimagerytiles" depth="3" name="hasImageryTiles" sig="hasImageryTiles(): boolean" />

<MemberMeta badges="abstract" sourceHref="/source/layer/layer-ts/#L497" sourceLabel="Layer.ts:497" />

_Inherited from `Layer#hasImageryTiles`_

**Overrides:&#x20;**`Vector#hasImageryTiles`

Returns true if a layer has imagery tiles.

**Returns**

- `boolean` — Imagery tiles flag.

<MemberHeading id="getid" depth="3" name="getID" sig="getID(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L506" sourceLabel="Layer.ts:506" />

_Inherited from `Layer#getID`_

**Overrides:&#x20;**`Vector#getID`

Gets layer identifier.

**Returns**

- `number` — Layer object id.

<MemberHeading id="isequal" depth="3" name="isEqual" sig="isEqual(layer: Layer): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L527" sourceLabel="Layer.ts:527" />

_Inherited from `Layer#isEqual`_

**Overrides:&#x20;**`Vector#isEqual`

Compares layers instances.

**Parameters**

- `layer` ([Layer](/layer)) — Layer instance to compare.

**Returns**

- `boolean` — Returns true if the layer is the same instance as the input.

<MemberHeading id="assignplanet" depth="3" name="_assignPlanet" sig="_assignPlanet(planet: Planet)" />

<MemberMeta badges="abstract,protected" sourceHref="/source/layer/layer-ts/#L537" sourceLabel="Layer.ts:537" />

_Inherited from `Layer#_assignPlanet`_

**Overrides:&#x20;**`Vector#_assignPlanet`

Assign the planet.

**Parameters**

- `planet` ([Planet](/planet)) — Planet render node.

<MemberHeading id="bindpicking" depth="3" name="_bindPicking" sig="_bindPicking()" />

<MemberMeta badges="abstract,protected" sourceHref="/source/layer/layer-ts/#L577" sourceLabel="Layer.ts:577" />

_Inherited from `Layer#_bindPicking`_

**Overrides:&#x20;**`Vector#_bindPicking`

Assign picking color to the layer.

<MemberHeading id="remove" depth="3" name="remove" sig="remove(): Layer" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L597" sourceLabel="Layer.ts:597" />

_Inherited from `Layer#remove`_

**Overrides:&#x20;**`Vector#remove`

Removes from a planet.

**Returns**

- [`Layer`](/layer) — This layer.

<MemberHeading id="setattribution" depth="3" name="setAttribution" sig="setAttribution(html: string)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L642" sourceLabel="Layer.ts:642" />

_Inherited from `Layer#setAttribution`_

**Overrides:&#x20;**`Vector#setAttribution`

Sets layer attribution text.

**Parameters**

- `html` (string) — HTML string that represents layer attribution.

<MemberHeading id="getattribution" depth="3" name="getAttribution" sig="getAttribution(): string" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L654" sourceLabel="Layer.ts:654" />

_Inherited from `Layer#getAttribution`_

**Overrides:&#x20;**`Vector#getAttribution`

Gets layer attribution.

**Returns**

- `string` — Layer attribution.

<MemberHeading id="setheight" depth="3" name="setHeight" sig="setHeight(height: number)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L663" sourceLabel="Layer.ts:663" />

_Inherited from `Layer#setHeight`_

**Overrides:&#x20;**`Vector#setHeight`

Sets height over the ground.

**Parameters**

- `height` (number) — Layer height.

<MemberHeading id="getheight" depth="3" name="getHeight" sig="getHeight(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L673" sourceLabel="Layer.ts:673" />

_Inherited from `Layer#getHeight`_

**Overrides:&#x20;**`Vector#getHeight`

Gets layer height.

**Returns**

- `number`

<MemberHeading id="setzindex" depth="3" name="setZIndex" sig="setZIndex(zIndex: number)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L682" sourceLabel="Layer.ts:682" />

_Inherited from `Layer#setZIndex`_

**Overrides:&#x20;**`Vector#setZIndex`

Sets z-index.

**Parameters**

- `zIndex` (number) — Layer z-index.

<MemberHeading id="getzindex" depth="3" name="getZIndex" sig="getZIndex(): number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L692" sourceLabel="Layer.ts:692" />

_Inherited from `Layer#getZIndex`_

**Overrides:&#x20;**`Vector#getZIndex`

Gets z-index.

**Returns**

- `number`

<MemberHeading id="bringtofront" depth="3" name="bringToFront" sig="bringToFront()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L700" sourceLabel="Layer.ts:700" />

_Inherited from `Layer#bringToFront`_

**Overrides:&#x20;**`Vector#bringToFront`

Sets z-index to the maximum value relative to other layers on the planet.

<MemberHeading id="isbaselayer" depth="3" name="isBaseLayer" sig="isBaseLayer(): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L715" sourceLabel="Layer.ts:715" />

_Inherited from `Layer#isBaseLayer`_

**Overrides:&#x20;**`Vector#isBaseLayer`

Returns true if the layer is a base.

**Returns**

- `boolean` — Base layer flag.

<MemberHeading id="setbaselayer" depth="3" name="setBaseLayer" sig="setBaseLayer(isBaseLayer: boolean)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L724" sourceLabel="Layer.ts:724" />

_Inherited from `Layer#setBaseLayer`_

**Overrides:&#x20;**`Vector#setBaseLayer`

Sets base layer type flag.

**Parameters**

- `isBaseLayer` (boolean)

<MemberHeading id="setvisibility" depth="3" name="setVisibility" sig="setVisibility(visibility: boolean)" />

<MemberMeta badges="abstract" sourceHref="/source/layer/layer-ts/#L744" sourceLabel="Layer.ts:744" />

_Inherited from `Layer#setVisibility`_

**Overrides:&#x20;**`Vector#setVisibility`

Sets layer visibility.

**Parameters**

- `visibility` (boolean) — Layer visibility.

<MemberHeading id="getvisibility" depth="3" name="getVisibility" sig="getVisibility(): boolean" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L820" sourceLabel="Layer.ts:820" />

_Inherited from `Layer#getVisibility`_

**Overrides:&#x20;**`Vector#getVisibility`

Gets layer visibility.

**Returns**

- `boolean` — Layer visibility.

<MemberHeading id="setextent" depth="3" name="setExtent" sig="setExtent(extent: Extent)" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L829" sourceLabel="Layer.ts:829" />

_Inherited from `Layer#setExtent`_

**Overrides:&#x20;**`Vector#setExtent`

Sets visible geographical extent.

**Parameters**

- `extent` ([Extent](/extent)) — Layer visible geographical extent.

<MemberHeading id="getextent" depth="3" name="getExtent" sig="getExtent(): Extent" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L854" sourceLabel="Layer.ts:854" />

_Inherited from `Layer#getExtent`_

**Overrides:&#x20;**`Vector#getExtent`

Gets layer extent.

**Returns**

- [`Extent`](/extent) — Layer geodetic extent.

<MemberHeading id="getextentmerc" depth="3" name="getExtentMerc" sig="getExtentMerc(): Extent" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L863" sourceLabel="Layer.ts:863" />

_Inherited from `Layer#getExtentMerc`_

**Overrides:&#x20;**`Vector#getExtentMerc`

Gets layer web-mercator extent.

**Returns**

- [`Extent`](/extent) — Layer extent.

<MemberHeading id="flyextent" depth="3" name="flyExtent" sig="flyExtent()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L871" sourceLabel="Layer.ts:871" />

_Inherited from `Layer#flyExtent`_

**Overrides:&#x20;**`Vector#flyExtent`

Fly extent.

<MemberHeading id="viewextent" depth="3" name="viewExtent" sig="viewExtent()" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L879" sourceLabel="Layer.ts:879" />

_Inherited from `Layer#viewExtent`_

**Overrides:&#x20;**`Vector#viewExtent`

View extent.

<MemberHeading id="correctfullextent" depth="3" name="_correctFullExtent" sig="_correctFullExtent()" />

<MemberMeta badges="protected" sourceHref="/source/layer/layer-ts/#L887" sourceLabel="Layer.ts:887" />

_Inherited from `Layer#_correctFullExtent`_

**Overrides:&#x20;**`Vector#_correctFullExtent`

Special correction of the whole globe extent.

<MemberHeading id="abortmaterialloading" depth="3" name="abortMaterialLoading" sig="abortMaterialLoading(material: Material)" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L1007" sourceLabel="Vector.ts:1007" />

_Inherited from `Vector#abortMaterialLoading`_

Abort exact material loading.

**Parameters**

- `material` ([Material](/material)) — Segment material.

## Instance Fields

<MemberHeading id="receiveprojectors" depth="3" name="receiveProjectors" sig="receiveProjectors" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L321" sourceLabel="Vector.ts:321" />

_Inherited from `Vector#receiveProjectors`_

**Overrides:&#x20;**`Vector#receiveProjectors`

Gets projector effect reception state for this vector layer entities.

**Returns**

- `boolean`

<MemberHeading id="receiveframetransparency" depth="3" name="receiveFrameTransparency" sig="receiveFrameTransparency" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L343" sourceLabel="Vector.ts:343" />

_Inherited from `Vector#receiveFrameTransparency`_

**Overrides:&#x20;**`Vector#receiveFrameTransparency`

Gets frame transparency reception state for this vector layer entities.

**Returns**

- `boolean`

<MemberHeading id="receiveshadows" depth="3" name="receiveShadows" sig="receiveShadows" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L365" sourceLabel="Vector.ts:365" />

_Inherited from `Vector#receiveShadows`_

**Overrides:&#x20;**`Vector#receiveShadows`

Gets shadow map reception state for this vector layer entities.

**Returns**

- `boolean`

<MemberHeading id="pickingenabled" depth="3" name="pickingEnabled" sig="pickingEnabled" />

<MemberMeta sourceHref="/source/layer/vector-ts/#L609" sourceLabel="Vector.ts:609" />

_Inherited from `Vector#pickingEnabled`_

**Overrides:&#x20;**`Vector#pickingEnabled`

Sets layer picking events active.

**Parameters**

- `picking` (boolean) — Picking enable flag.

<MemberHeading id="pickingcolor" depth="3" name="_pickingColor" sig="_pickingColor: Vec3" />

<MemberMeta badges="protected" sourceHref="/source/layer/layer-ts/#L319" sourceLabel="Layer.ts:319" />

_Inherited from `Layer#_pickingColor`_

**Overrides:&#x20;**`Vector#_pickingColor`

Layer picking color. Assign when added to the planet.

<MemberHeading id="name" depth="3" name="name" sig="name: string" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L361" sourceLabel="Layer.ts:361" />

_Inherited from `Layer#name`_

**Overrides:&#x20;**`Vector#name`

Layer user name.

<MemberHeading id="nighttexturecoefficient" depth="3" name="nightTextureCoefficient" sig="nightTextureCoefficient: number" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L471" sourceLabel="Layer.ts:471" />

_Inherited from `Layer#nightTextureCoefficient`_

**Overrides:&#x20;**`Vector#nightTextureCoefficient`

Night texture blending coefficient.

<MemberHeading id="id" depth="3" name="_id" sig="_id" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L517" sourceLabel="Layer.ts:517" />

_Inherited from `Layer#_id`_

**Overrides:&#x20;**`Vector#_id`

<MemberHeading id="planet" depth="3" name="planet" sig="planet" />

<MemberMeta sourceHref="/source/layer/layer-ts/#L633" sourceLabel="Layer.ts:633" />

_Inherited from `Layer#planet`_

**Overrides:&#x20;**`Vector#planet`

Returns planet instance.
