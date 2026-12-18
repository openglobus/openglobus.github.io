---
title: Globals
kind: global
longname: Globals
---

# Globals

---

## Instance Methods

<MemberHeading id="taitotdb" depth="3" name="TAItoTDB" sig="TAItoTDB(tai: JulianDate): JulianDate" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L45" sourceLabel="astro.ts:45" />

Converts atomic time to barycentric dynamical time.

**Parameters**

- `tai` (JulianDate) — Atomic time.

**Returns**

- `JulianDate`

<MemberHeading id="getsunposition" depth="3" name="getSunPosition" sig="getSunPosition(jDate: JulianDate): Vec3" />

<MemberMeta sourceHref="/source/astro/earth-ts/#L20" sourceLabel="earth.ts:20" />

Returns Sun position in the geocentric coordinate system by the time.

**Parameters**

- `jDate` (JulianDate) — Julian date time.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="t" depth="3" name="T" sig="T(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L136" sourceLabel="jd.ts:136" />

Returns julian days from Epoch.

**Parameters**

- `jd` (JulianDate) — Julian date.

**Returns**

- `number` — Days from epoch

<MemberHeading id="getdaynumber" depth="3" name="getDayNumber" sig="getDayNumber(year: number, month: number, day: number): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L147" sourceLabel="jd.ts:147" />

Gets the date's julian day.

**Parameters**

- `year` (number) — Year.
- `month` (number) — Month.
- `day` (number) — Day.

**Returns**

- `number` — Day number

<MemberHeading id="datetoutc" depth="3" name="DateToUTC" sig="DateToUTC(date: Date): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L164" sourceLabel="jd.ts:164" />

Converts javascript date to the universal(UTC) julian date.

**Parameters**

- `date` (Date) — Date.

**Returns**

- `JulianDate` — UTC julian date

<MemberHeading id="datetotai" depth="3" name="DateToTAI" sig="DateToTAI(date: Date): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L199" sourceLabel="jd.ts:199" />

Converts javascript date to the atomic(TAI) julian date.

**Parameters**

- `date` (Date) — Date.

**Returns**

- `JulianDate` — TAI julian date

<MemberHeading id="utctotai" depth="3" name="UTCtoTAI" sig="UTCtoTAI(jd: JulianDate): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L208" sourceLabel="jd.ts:208" />

Converts coordinated universal(UTC) julian date to atomic(TAI) julian date.

**Parameters**

- `jd` (JulianDate) — UTC julian date.

**Returns**

- `JulianDate` — TAI julian date

<MemberHeading id="taitoutc" depth="3" name="TAItoUTC" sig="TAItoUTC(tai: JulianDate): JulianDate | undefined" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L239" sourceLabel="jd.ts:239" />

Converts atomic julian date(TAI) to the coordinated universal(UTC) julian date.

**Parameters**

- `tai` (JulianDate) — TAI julian date.

**Returns**

- `JulianDate | undefined` — UTC julian date

<MemberHeading id="utctodate" depth="3" name="UTCtoDate" sig="UTCtoDate(utc: JulianDate): Date" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L275" sourceLabel="jd.ts:275" />

Converts UTC julian date to the javascript date object.

**Parameters**

- `utc` (JulianDate) — UTC julian date.

**Returns**

- `Date` — JavaScript Date object

<MemberHeading id="taitodate" depth="3" name="TAItoDate" sig="TAItoDate(tai: JulianDate): Date" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L314" sourceLabel="jd.ts:314" />

Converts TAI julian date to the javascript date object.

**Parameters**

- `tai` (JulianDate) — TAI julian date.

**Returns**

- `Date` — JavaScript Date object

<MemberHeading
  id="addmilliseconds"
  depth="3"
  name="addMilliseconds"
  sig="addMilliseconds(
	jd: JulianDate,
	milliseconds: number,
): JulianDate"
/>

<MemberMeta sourceHref="/source/astro/jd-ts/#L330" sourceLabel="jd.ts:330" />

Adds milliseconds to the julian date.

**Parameters**

- `jd` (JulianDate) — Julian date.
- `milliseconds` (number) — Milliseconds to add.

**Returns**

- `JulianDate` — Julian date

<MemberHeading id="addseconds" depth="3" name="addSeconds" sig="addSeconds(jd: JulianDate, seconds: number): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L340" sourceLabel="jd.ts:340" />

Adds seconds to the julian date.

**Parameters**

- `jd` (JulianDate) — Julian date.
- `seconds` (number) — Seconds to add.

**Returns**

- `JulianDate` — Julian date

<MemberHeading id="addhours" depth="3" name="addHours" sig="addHours(jd: JulianDate, hours: number): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L350" sourceLabel="jd.ts:350" />

Adds hours to the julian date.

**Parameters**

- `jd` (JulianDate) — Julian date.
- `hours` (number) — Hours to add.

**Returns**

- `JulianDate` — Julian date

<MemberHeading id="addminutes" depth="3" name="addMinutes" sig="addMinutes(jd: JulianDate, minutes: number): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L360" sourceLabel="jd.ts:360" />

Adds minutes to the julian date.

**Parameters**

- `jd` (JulianDate) — Julian date.
- `minutes` (number) — Minutes to add.

**Returns**

- `JulianDate` — Julian date

<MemberHeading id="adddays" depth="3" name="addDays" sig="addDays(jd: JulianDate, days: number): JulianDate" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L370" sourceLabel="jd.ts:370" />

Adds days to the julian date.

**Parameters**

- `jd` (JulianDate) — Julian date.
- `days` (number) — Days to add.

**Returns**

- `JulianDate` — Julian date

<MemberHeading id="getmilliseconds" depth="3" name="getMilliseconds" sig="getMilliseconds(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L379" sourceLabel="jd.ts:379" />

Gets milliseconds of a julian date.

**Parameters**

- `jd` (JulianDate) — julian date.

**Returns**

- `number` — Milliseconds

<MemberHeading id="getseconds" depth="3" name="getSeconds" sig="getSeconds(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L390" sourceLabel="jd.ts:390" />

Gets seconds of a julian date.

**Parameters**

- `jd` (JulianDate) — julian date.

**Returns**

- `number` — Seconds

<MemberHeading id="gethours" depth="3" name="getHours" sig="getHours(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L400" sourceLabel="jd.ts:400" />

Gets hours of a julian date.

**Parameters**

- `jd` (JulianDate) — julian date.

**Returns**

- `number` — Hours

<MemberHeading id="getminutes" depth="3" name="getMinutes" sig="getMinutes(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L424" sourceLabel="jd.ts:424" />

Gets minutes of a julian date.

**Parameters**

- `jd` (JulianDate) — julian date.

**Returns**

- `number` — Minutes

<MemberHeading id="getdays" depth="3" name="getDays" sig="getDays(jd: JulianDate): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L434" sourceLabel="jd.ts:434" />

Gets days of a julian date.

**Parameters**

- `jd` (JulianDate) — julian date.

**Returns**

- `number` — Days

<MemberHeading id="secondstodays" depth="3" name="secondsToDays" sig="secondsToDays(s: number): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L443" sourceLabel="jd.ts:443" />

Returns days in seconds.

**Parameters**

- `s` (number) — Seconds.

**Returns**

- `number` — Days

<MemberHeading id="daystoseconds" depth="3" name="daysToSeconds" sig="daysToSeconds(d: number): number" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L452" sourceLabel="jd.ts:452" />

Returns seconds in days.

**Parameters**

- `d` (number) — Days.

**Returns**

- `number` — Seconds

<MemberHeading id="formatdate" depth="3" name="formatDate" sig="formatDate()" />

<MemberMeta sourceHref="/source/control/timeline/timelineutils-ts/#L50" sourceLabel="timelineUtils.ts:50" />

Formats a date by a template, e.g. "MM/dd/yyyy", "hh:mm:ss.ms". Tokens: yyyy/yy year, MMM month name, MM/M month, dd/d day, hh/h hours, mm/m minutes, ss/s seconds, ms milliseconds, a/A am/pm. Case matters for M/m only. On a 12-hour clock am/pm is appended after the time unless the template places it with "a".

<MemberHeading
  id="densifypath"
  depth="3"
  name="densifyPath"
  sig="densifyPath(
	path: Array.<CoordinatesType>,
	isClosed: boolean,
	step?: number,
): Array.<CoordinatesType>"
/>

<MemberMeta sourceHref="/source/entity/geometry/geometryhandler-ts/#L131" sourceLabel="GeometryHandler.ts:131" />

Returns the path with points between the ones further apart than the step in longitude or latitude, the closed path gets them on the edge from its last point to the first one too.

**Parameters**

- `path` (Array.\<CoordinatesType>) — Geodetic points.
- `isClosed` (boolean) — The last point goes back to the first one.
- `step` (number, optional) — Longest segment in degrees.

**Returns**

- `Array.<CoordinatesType>`

<MemberHeading
  id="removerepeatedpoints"
  depth="3"
  name="removeRepeatedPoints"
  sig="removeRepeatedPoints(
	path: Array.<CoordinatesType>,
	isClosed: boolean,
): Array.<CoordinatesType>"
/>

<MemberMeta sourceHref="/source/entity/geometry/geometryhandler-ts/#L168" sourceLabel="GeometryHandler.ts:168" />

Returns the path without the points equal to the point before them, a closed path also without its last points equal to the first one, as a GeoJSON ring has it. A segment of no length has no direction, so a line can't join the segments around it.

**Parameters**

- `path` (Array.\<CoordinatesType>) — Geodetic points.
- `isClosed` (boolean) — The last point goes back to the first one.

**Returns**

- `Array.<CoordinatesType>`

<MemberHeading id="gridpointsinside" depth="3" name="gridPointsInside" sig="gridPointsInside()" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L38" sourceLabel="triangulateOnGrid.ts:38" />

The nodes of the grid inside the polygon, not too close to its rings: a scan along each grid row with the ring segments that reach it.

<MemberHeading id="splitlongedges" depth="3" name="splitLongEdges" sig="splitLongEdges()" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L89" sourceLabel="triangulateOnGrid.ts:89" />

Splits the triangles with an edge longer than the step, but for the rounding, at the middle of their longest edge until there is none. Every triangle of a long edge splits it at the same point, so the triangles stay joined.

<MemberHeading id="triangulatedelaunay" depth="3" name="triangulateDelaunay" sig="triangulateDelaunay()" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L140" sourceLabel="triangulateOnGrid.ts:140" />

The constrained Delaunay triangulation of the ring points and of the grid points inside, the triangles out of the polygon and in its holes are left out. Throws when the rings are not a valid polygon.

<MemberHeading id="splitconvex" depth="3" name="splitConvex" sig="splitConvex()" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L241" sourceLabel="triangulateOnGrid.ts:241" />

Splits a convex polygon by the line where the coordinate on the axis is the value, into the parts below and above. The point on the line is the same for both parts and for every polygon with that edge, whichever way it goes.

<MemberHeading id="triangulateearcut" depth="3" name="triangulateEarcut" sig="triangulateEarcut()" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L274" sourceLabel="triangulateOnGrid.ts:274" />

Earcut triangles cut by the grid. Earcut takes the rings that are not a valid polygon too.

<MemberHeading
  id="triangulateongrid"
  depth="3"
  name="triangulateOnGrid"
  sig="triangulateOnGrid(
	rings: Array.<Array.<CoordinatesType>>,
	step: number,
): Object"
/>

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L365" sourceLabel="triangulateOnGrid.ts:365" />

Triangulates a polygon with no edge longer than the step, for the cube tiles.

**Parameters**

- `rings` (Array.\<Array.\<CoordinatesType>>) — Geodetic rings, the outer one and the holes.
- `step` (number) — Longest edge in degrees.

**Returns**

- `Object`

<MemberHeading id="setogurl" depth="3" name="setOgUrl" sig="setOgUrl()" />

<MemberMeta sourceHref="/source/extensions/load-ts/#L30" sourceLabel="load.ts:30" />

<MemberHeading
  id="checkintegrity"
  depth="3"
  name="checkIntegrity"
  sig="checkIntegrity(
	data: ArrayBuffer,
	integrity: string,
): Promise.<boolean>"
/>

<MemberMeta badges="async" sourceHref="/source/extensions/load-ts/#L46" sourceLabel="load.ts:46" />

Checks the data against a subresource integrity string, e.g. "sha384-...".

**Parameters**

- `data` (ArrayBuffer) — Data.
- `integrity` (string) — Integrity, several hashes separated by a space.

**Returns**

- `Promise.<boolean>`

<MemberHeading id="replaceogimport" depth="3" name="replaceOgImport" sig="replaceOgImport(code: string, url: string): string" />

<MemberMeta sourceHref="/source/extensions/load-ts/#L67" sourceLabel="load.ts:67" />

Points the "@openglobus/og" imports of the module code to the url.

**Parameters**

- `code` (string) — Module code.
- `url` (string) — Openglobus module url.

**Returns**

- `string`

<MemberHeading id="getogshim" depth="3" name="getOgShim" sig="getOgShim(og: Object): string" />

<MemberMeta sourceHref="/source/extensions/load-ts/#L79" sourceLabel="load.ts:79" />

Module that reexports the given og, so the extension takes the classes of the app.

**Parameters**

- `og` (Object) — Openglobus module.

**Returns**

- `string`

<MemberHeading
  id="loadextension"
  depth="3"
  name="loadExtension"
  sig="loadExtension(
	url: string,
	options?: ILoadOptions,
	importModule?: function,
): Promise.<IExtension>"
/>

<MemberMeta badges="async" sourceHref="/source/extensions/load-ts/#L112" sourceLabel="load.ts:112" />

Fetches the extension module, checks its integrity and imports it with the og of the app.

**Parameters**

- `url` (string) — Module url.
- `options` (ILoadOptions, optional) — Integrity and og.
- `importModule` (function, optional) — Module import, for tests.

**Returns**

- `Promise.<IExtension>`

<MemberHeading id="defineextension" depth="3" name="defineExtension" sig="defineExtension(extension: IExtension): IExtension" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L36" sourceLabel="registry.ts:36" />

Declares an extension.

**Parameters**

- `extension` (IExtension) — Extension definition.

**Returns**

- `IExtension`

**Example**

```js
export default defineExtension({
    id: "demo.hello",
    extensionApi: "^1",
    activate() {
        console.log("Hello, world!");
    },
    deactivate() {
        console.log("Goodbye, world!");
    }
});
```

<MemberHeading id="useextension" depth="3" name="useExtension" sig="useExtension(extension: IExtension)" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L57" sourceLabel="registry.ts:57" />

Adds the extension to every globe on the page, the existing ones too.

**Parameters**

- `extension` (IExtension) — Extension.

**Example**

```js
useExtension(hello);
const globe = new Globe({ target: "map" }); // hello is active here
```

<MemberHeading id="getusedextensions" depth="3" name="getUsedExtensions" sig="getUsedExtensions(): Array.<IExtension>" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L79" sourceLabel="registry.ts:79" />

Extensions added with useExtension.

**Returns**

- `Array.<IExtension>`

<MemberHeading id="onuseextension" depth="3" name="onUseExtension" sig="onUseExtension()" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L90" sourceLabel="registry.ts:90" />

<MemberHeading id="clearusedextensions" depth="3" name="clearUsedExtensions" sig="clearUsedExtensions()" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L95" sourceLabel="registry.ts:95" />

<MemberHeading id="parseversion" depth="3" name="parseVersion" sig="parseVersion(v: string): Array | null" />

<MemberMeta sourceHref="/source/extensions/semver-ts/#L44" sourceLabel="semver.ts:44" />

Parses a version, returns null when it is not a full semver version.

**Parameters**

- `v` (string) — Version, e.g. "1.2.3-rc.1".

**Returns**

- `Array | null`

<MemberHeading id="compareversions" depth="3" name="compareVersions" sig="compareVersions(a: string, b: string): number" />

<MemberMeta sourceHref="/source/extensions/semver-ts/#L66" sourceLabel="semver.ts:66" />

Compares two versions, returns a negative number, zero or a positive number.

**Parameters**

- `a` (string) — Version.
- `b` (string) — Version.

**Returns**

- `number`

<MemberHeading id="desugar" depth="3" name="desugar" sig="desugar()" />

<MemberMeta sourceHref="/source/extensions/semver-ts/#L65" sourceLabel="semver.ts:65" />

One comparator like "^1.2", ">=1.0.0-rc.1" or "1.x" to the list of plain comparators.

<MemberHeading
  id="satisfies"
  depth="3"
  name="satisfies"
  sig="satisfies(
	version: string,
	range: string,
	includePrerelease?: boolean,
): boolean"
/>

<MemberMeta sourceHref="/source/extensions/semver-ts/#L142" sourceLabel="semver.ts:142" />

Checks the version against the range. Supports ^, \~, >=, >, \<=, \<, =, x-ranges, a space as AND and || as OR. A prerelease version matches only the comparators with a prerelease of the same major.minor.patch, as npm does, unless includePrerelease is set.

**Parameters**

- `version` (string) — Version.
- `range` (string) — Range.
- `includePrerelease` (boolean, optional, default: false) — Prerelease versions match any range.

**Returns**

- `boolean`

**Example**

```js
satisfies("1.2.3", "^1.0.0 || ^2.0.0"); // true
satisfies("1.0.0-rc.49", ">=1.0.0-rc.9"); // true
```

<MemberHeading
  id="getcubefaceextents"
  depth="3"
  name="getCubeFaceExtents"
  sig="getCubeFaceExtents(
	points: Array.<LonLat>,
	proj: CubeProj,
): Array.<(Extent|null)>"
/>

<MemberMeta sourceHref="/source/layer/basegeoimage-ts/#L45" sourceLabel="BaseGeoImage.ts:45" />

Returns the rectangles of the image points on the cube faces, in the native coordinates of the faces, null for a face the image does not reach. A rectangle is of the points in front of the face plane, on its extension, cut by the face.

**Parameters**

- `points` (Array.\<[LonLat](/lonlat)>) — Points of the image grid.
- `proj` ([CubeProj](/module/og-proj-cube#cubeproj)) — Cube projection.

**Returns**

- `Array.<(`[`Extent`](/extent)`|null)>`

<MemberHeading id="stretchchannel" depth="3" name="stretchChannel" sig="stretchChannel()" />

<MemberMeta sourceHref="/source/layer/geotifflayer-ts/#L53" sourceLabel="GeoTIFFLayer.ts:53" />

Fills the contrast stretch of a channel from the band statistics, keeping an explicit stretch untouched.

<MemberHeading
  id="entitiesconstructor"
  depth="3"
  name="_entitiesConstructor"
  sig="_entitiesConstructor(
	entities: Array.<Entity> | Array.<IEntityParams>,
): Array.<Entity>"
/>

<MemberMeta sourceHref="/source/layer/vector-ts/#L53" sourceLabel="Vector.ts:53" />

Creates entity instance array.

**Parameters**

- `entities` (Array.\<[Entity](/entity)> | Array.\<IEntityParams>) — Entity array.

**Returns**

- `Array.<`[`Entity`](/entity)`>`

<MemberHeading id="parsecolor" depth="3" name="parseColor" sig="parseColor()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L621" sourceLabel="ColorScale.ts:621" />

Parses a hex, rgb, or named color string into RGBA \[0..255] values.

<MemberHeading id="buildcolorlut" depth="3" name="buildColorLUT" sig="buildColorLUT()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L664" sourceLabel="ColorScale.ts:664" />

Builds a 256-color RGBA Lookup Table (Uint8Array of size 1024) from render options.

<MemberHeading id="parsenodatavalue" depth="3" name="parseNoDataValue" sig="parseNoDataValue()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L754" sourceLabel="ColorScale.ts:754" />

Parses and normalizes a nodata value from various representations (number, null, string "NaN", NaN, etc.).

<MemberHeading id="isnodata" depth="3" name="isNoData" sig="isNoData()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L773" sourceLabel="ColorScale.ts:773" />

Checks if a raster value represents NoData, taking NaN, null, and float precision into account.

<MemberHeading id="getfastnodatachecker" depth="3" name="getFastNoDataChecker" sig="getFastNoDataChecker()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L788" sourceLabel="ColorScale.ts:788" />

Returns a high-performance nodata checking predicate for inner pixel loops.

<MemberHeading id="getrasterminmax" depth="3" name="getRasterMinMax" sig="getRasterMinMax()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L806" sourceLabel="ColorScale.ts:806" />

Calculates min and max from a raster array, ignoring NaN and NoData.

<MemberHeading id="createimagedata" depth="3" name="createImageData" sig="createImageData()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L832" sourceLabel="ColorScale.ts:832" />

Creates an ImageData instance with fallback for non-browser/worker/test environments.

<MemberHeading id="rendersinglebandtoimagedata" depth="3" name="renderSingleBandToImageData" sig="renderSingleBandToImageData()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L847" sourceLabel="ColorScale.ts:847" />

Renders a single band raster to an ImageData using a color LUT.

<MemberHeading id="rendermultibandtoimagedata" depth="3" name="renderMultiBandToImageData" sig="renderMultiBandToImageData()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L912" sourceLabel="ColorScale.ts:912" />

Renders 3 separate band arrays into an RGB ImageData.

<MemberHeading id="renderrgbrasterstoimagedata" depth="3" name="renderRgbRastersToImageData" sig="renderRgbRastersToImageData()" />

<MemberMeta sourceHref="/source/layer/geotiff/colorscale-ts/#L1012" sourceLabel="ColorScale.ts:1012" />

Converts raw RGB/RGBA raster array(s) directly to an ImageData.

<MemberHeading id="geturlfailurereason" depth="3" name="getUrlFailureReason" sig="getUrlFailureReason()" />

<MemberMeta badges="async" sourceHref="/source/layer/geotiff/geotiffreader-ts/#L32" sourceLabel="GeoTIFFReader.ts:32" />

Finds why a url failed to open, geotiff tells only "Request failed".

<MemberHeading id="skipfailedsource" depth="3" name="skipFailedSource" sig="skipFailedSource()" />

<MemberMeta sourceHref="/source/layer/geotiff/multigeotiffreader-ts/#L31" sourceLabel="MultiGeoTIFFReader.ts:31" />

A source that failed to read is skipped. If the connection is lost, the whole tile fails, so it is not kept without the source and loads again when the connection is restored.

<MemberHeading id="parsecrscode" depth="3" name="parseCrsCode" sig="parseCrsCode()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L86" sourceLabel="RasterReader.ts:86" />

Returns the EPSG code of the crs option: a number, "2193", "EPSG:2193" or "urn:ogc:def:crs:EPSG::2193". Another string is a proj4 or WKT definition, it has no code.

<MemberHeading id="islonlatbbox" depth="3" name="isLonLatBBox" sig="isLonLatBBox()" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L99" sourceLabel="RasterReader.ts:99" />

Whether a bounding box \[minX, minY, maxX, maxY] fits into the lon/lat range.

<MemberHeading id="forwardutm" depth="3" name="forwardUTM" sig="forwardUTM()" />

<MemberMeta sourceHref="/source/layer/geotiff/utm-ts/#L18" sourceLabel="utm.ts:18" />

Projects WGS84 LonLat degrees \[lon, lat] to UTM coordinates \[easting, northing] in meters.

<MemberHeading id="inverseutm" depth="3" name="inverseUTM" sig="inverseUTM()" />

<MemberMeta sourceHref="/source/layer/geotiff/utm-ts/#L68" sourceLabel="utm.ts:68" />

Unprojects UTM coordinates \[easting, northing] in meters to WGS84 \[lon, lat] in degrees.

<MemberHeading id="getprojectionhelper" depth="3" name="getProjectionHelper" sig="getProjectionHelper()" />

<MemberMeta sourceHref="/source/layer/geotiff/utm-ts/#L121" sourceLabel="utm.ts:121" />

Returns a projection helper { project, unproject } if the given code is a supported UTM EPSG code (EPSG:32601-32660 or EPSG:32701-32760), or if its definition is registered in proj4.

<MemberHeading id="getdefinitionprojectionhelper" depth="3" name="getDefinitionProjectionHelper" sig="getDefinitionProjectionHelper()" />

<MemberMeta sourceHref="/source/layer/geotiff/utm-ts/#L163" sourceLabel="utm.ts:163" />

Returns the projection helper of a proj4 or WKT definition, null if proj4 can't parse it.

<MemberHeading id="warprasters" depth="3" name="warpRasters" sig="warpRasters()" />

<MemberMeta sourceHref="/source/layer/geotiff/warp-ts/#L30" sourceLabel="warp.ts:30" />

Returns the tile rasters resampled from the window rasters, the nearest or bilinear. Tile pixels out of the image, of no data or out of the mask are NaN.

<MemberHeading id="acquireworkerpool" depth="3" name="acquireWorkerPool" sig="acquireWorkerPool()" />

<MemberMeta sourceHref="/source/layer/geotiff/workerpool-ts/#L104" sourceLabel="workerPool.ts:104" />

Gets a worker pool for a GeoTIFF reader.

Uses the provided geotiffWorkerPool without destroying it. Creates a dedicated pool if workerPoolSize is set. Otherwise, shares a pool between readers.

Returns null if workers are unavailable (decoding runs on the main thread).

<MemberHeading id="quat" depth="3" name="Quat" sig="Quat(x?: Number, y?: Number, z?: Number, w?: Number): Quat" />

<MemberMeta sourceHref="/source/math/quat-ts/#L1187" sourceLabel="Quat.ts:1187" />

Creates Quat instance.

**Parameters**

- `x` (Number, optional, default: "0.0") — The X component.
- `y` (Number, optional, default: "0.0") — The Y component.
- `z` (Number, optional, default: "0.0") — The Z component.
- `w` (Number, optional, default: "0.0") — The W component.

**Returns**

- [`Quat`](/quat)

<MemberHeading id="vec2" depth="3" name="Vec2" sig="Vec2(x?: number, y?: number): Vec2" />

<MemberMeta sourceHref="/source/math/vec2-ts/#L572" sourceLabel="Vec2.ts:572" />

Vector 2d object creator.

**Parameters**

- `x` (number, optional) — First value.
- `y` (number, optional) — Second value.

**Returns**

- [`Vec2`](/vec2)

<MemberHeading id="vec3" depth="3" name="Vec3" sig="Vec3(x?: number, y?: number, z?: number): Vec3" />

<MemberMeta sourceHref="/source/math/vec3-ts/#L902" sourceLabel="Vec3.ts:902" />

Vector 3d object creator.

**Parameters**

- `x` (number, optional) — Value X.
- `y` (number, optional) — Value Y.
- `z` (number, optional) — Value Z.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="vec4" depth="3" name="Vec4" sig="Vec4(x?: number, y?: number, z?: number, w?: number): Vec4" />

<MemberMeta sourceHref="/source/math/vec4-ts/#L262" sourceLabel="Vec4.ts:262" />

Vector 4d object creator.

**Parameters**

- `x` (number, optional) — First value.
- `y` (number, optional) — Second value.
- `z` (number, optional) — Third value.
- `w` (number, optional) — Fourth value.

**Returns**

- [`Vec4`](/vec4)

<MemberHeading id="log" depth="3" name="log" sig="log(n: number, base: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L80" sourceLabel="math.ts:80" />

The log function returns the power to which the base value has to be raised to produce n.

**Parameters**

- `n` (number) — Produce value.
- `base` (number) — Base value.

**Returns**

- `number`

**Example**

```js
log(64, 2)
//returns 6
```

<MemberHeading id="smoothstep" depth="3" name="smoothstep" sig="smoothstep(edge0: number, edge1: number, x: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L91" sourceLabel="math.ts:91" />

Smooth Hermite interpolation between 0 and 1, the same as GLSL `smoothstep`.

**Parameters**

- `edge0` (number) — Lower edge.
- `edge1` (number) — Upper edge.
- `x` (number) — Source value.

**Returns**

- `number`

<MemberHeading id="clamp" depth="3" name="clamp" sig="clamp(value: number, min: number, max: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L110" sourceLabel="math.ts:110" />

Clamp the number.

**Parameters**

- `value` (number) — Input number.
- `min` (number) — Minimal edge.
- `max` (number) — Maximal edge.

**Returns**

- `number`

**Example**

```js
clamp(12, 1, 5)
//returns 5
```

<MemberHeading id="deg2rad" depth="3" name="DEG2RAD" sig="DEG2RAD(degrees: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L120" sourceLabel="math.ts:120" />

Converts degrees value to radians.

**Parameters**

- `degrees` (number) — Degree value.

**Returns**

- `number`

<MemberHeading id="rad2deg" depth="3" name="RAD2DEG" sig="RAD2DEG(angle: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L130" sourceLabel="math.ts:130" />

Converts radians value to degrees.

**Parameters**

- `angle` (number) — Degree value.

**Returns**

- `number`

<MemberHeading id="ispoweroftwo" depth="3" name="isPowerOfTwo" sig="isPowerOfTwo(x: number): boolean" />

<MemberMeta sourceHref="/source/math-ts/#L140" sourceLabel="math.ts:140" />

Check the number is a power of two.

**Parameters**

- `x` (number) — Input value.

**Returns**

- `boolean`

<MemberHeading id="nexthighestpoweroftwo" depth="3" name="nextHighestPowerOfTwo" sig="nextHighestPowerOfTwo(x: number, maxValue?: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L151" sourceLabel="math.ts:151" />

Returns next value that is power of two.

**Parameters**

- `x` (number) — Input value.
- `maxValue` (number, optional, default: 4096) — Maximal value.

**Returns**

- `number`

<MemberHeading id="randomi" depth="3" name="randomi" sig="randomi(min: number, max: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L166" sourceLabel="math.ts:166" />

Returns random integer number within the bounds.

**Parameters**

- `min` (number, default: 0) — Minimal bound.
- `max` (number, default: 1) — Maximal bound.

**Returns**

- `number`

<MemberHeading id="random" depth="3" name="random" sig="random(min?: number, max?: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L177" sourceLabel="math.ts:177" />

Returns random number within the bounds.

**Parameters**

- `min` (number, optional, default: 0) — Minimal bound.
- `max` (number, optional, default: 1) — Maximal bound.

**Returns**

- `number`

<MemberHeading id="degtodec" depth="3" name="degToDec" sig="degToDec(d: number, m: number, s: number, p?: boolean): number" />

<MemberMeta sourceHref="/source/math-ts/#L222" sourceLabel="math.ts:222" />

Converts degrees value to decimal.

**Parameters**

- `d` (number) — Degrees.
- `m` (number) — Minutes.
- `s` (number) — Seconds.
- `p` (boolean, optional) — Positive flag. False - default.

**Returns**

- `number`

<MemberHeading id="mod" depth="3" name="mod" sig="mod(m: number, n: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L237" sourceLabel="math.ts:237" />

The modulo operation that also works for negative dividends.

**Parameters**

- `m` (number) — The dividend.
- `n` (number) — The divisor.

**Returns**

- `number` — The remainder.

<MemberHeading id="zerotwopi" depth="3" name="zeroTwoPI" sig="zeroTwoPI(a: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L215" sourceLabel="math.ts:215" />

Returns an angle in the range 0 \<= angle \<= 2Pi which is equivalent to the provided angle.

**Parameters**

- `a` (number) — Angle in radians

**Returns**

- `number`

<MemberHeading id="step" depth="3" name="step" sig="step(edge: number, x: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L230" sourceLabel="math.ts:230" />

Returns 0.0 if x is smaller than edge and otherwise 1.0.

**Parameters**

- `edge` (number)
- `x` (number) — Value to edge.

**Returns**

- `number`

<MemberHeading id="frac" depth="3" name="frac" sig="frac(x: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L240" sourceLabel="math.ts:240" />

The frac function returns the fractional part of x, i.e. x minus floor(x).

**Parameters**

- `x` (number) — Input value.

**Returns**

- `number`

<MemberHeading id="log2" depth="3" name="log2" sig="log2(x: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L251" sourceLabel="math.ts:251" />

Returns Math.log(x) / Math.log(2)

**Parameters**

- `x` (number) — Input value.

**Returns**

- `number`

<MemberHeading id="exp2" depth="3" name="exp2" sig="exp2(n: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L261" sourceLabel="math.ts:261" />

Returns two power of n.

**Parameters**

- `n` (number) — Power value.

**Returns**

- `number`

<MemberHeading id="pow2i" depth="3" name="pow2i" sig="pow2i(n: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L271" sourceLabel="math.ts:271" />

Returns two power of integer n.

**Parameters**

- `n` (number) — Integer power value.

**Returns**

- `number`

<MemberHeading id="slice" depth="3" name="slice" sig="slice(t: number, h1: number, h0: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L287" sourceLabel="math.ts:287" />

Returns a slice of linear interpolation t \* (h1 - h0)

**Parameters**

- `t` (number) — A value that linearly interpolates between the h0 parameter and the h1 parameter.
- `h1` (number) — End value.
- `h0` (number) — Start value.

**Returns**

- `number`

<MemberHeading id="lerp" depth="3" name="lerp" sig="lerp(t: number, h1: number, h0: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L299" sourceLabel="math.ts:299" />

Performs a linear interpolation.

**Parameters**

- `t` (number) — A value that linearly interpolates between the h0 parameter and the h1 parameter.
- `h1` (number) — End value.
- `h0` (number) — Start value.

**Returns**

- `number`

<MemberHeading
  id="bezier3v"
  depth="3"
  name="bezier3v"
  sig="bezier3v(
	t: number,
	p0: Vec3,
	p1: Vec3,
	p2: Vec3,
	p3: Vec3,
): Vec3"
/>

<MemberMeta sourceHref="/source/math-ts/#L325" sourceLabel="math.ts:325" />

Performs a 3D bezier interpolation.

**Parameters**

- `t` (number) — Interpolation value.
- `p0` ([Vec3](/vec3)) — First control point.
- `p1` ([Vec3](/vec3)) — Second control point.
- `p2` ([Vec3](/vec3)) — Third control point.
- `p3` ([Vec3](/vec3)) — Fourth control point.

**Returns**

- [`Vec3`](/vec3)

<MemberHeading id="rev" depth="3" name="rev" sig="rev(x: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L345" sourceLabel="math.ts:345" />

Clamp angle value within 360.

**Parameters**

- `x` (number) — Input angle.

**Returns**

- `number`

<MemberHeading id="normlon" depth="3" name="norm_lon" sig="norm_lon(lon: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L355" sourceLabel="math.ts:355" />

Clamp longitude within: -180 to +180 degrees.

**Parameters**

- `lon` (number) — Longitude.

**Returns**

- `number`

<MemberHeading id="negativepitopi" depth="3" name="negativePItoPI" sig="negativePItoPI(a: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L365" sourceLabel="math.ts:365" />

Returns an angle in the range -Pi \<= angle \<= Pi which is equivalent to the provided angle.

**Parameters**

- `a` (number) — Angle in radians.

**Returns**

- `number`

<MemberHeading
  id="solveiterationfixed"
  depth="3"
  name="solve_iteration_fixed"
  sig="solve_iteration_fixed(
	f: function,
	x0: number,
	maxIter: number,
): number"
/>

<MemberMeta sourceHref="/source/math-ts/#L377" sourceLabel="math.ts:377" />

Solve using iteration method and a fixed number of steps.

**Parameters**

- `f` (function) — Equation. Used in Euler's equation(see og.orbit) solving.
- `x0` (number) — First approximation.
- `maxIter` (number) — Maximum iterations.

**Returns**

- `number`

<MemberHeading
  id="solveiteration"
  depth="3"
  name="solve_iteration"
  sig="solve_iteration(
	f: function,
	x0: number,
	err: number,
	maxIter: number,
): number"
/>

<MemberMeta sourceHref="/source/math-ts/#L397" sourceLabel="math.ts:397" />

Solve using iteration; terminate when error is below err or the maximum number of iterations is reached. Used in Euler's equation(see og.orbit) solving.

**Parameters**

- `f` (function) — Equation.
- `x0` (number) — First approximation.
- `err` (number) — Maximal accepted error value.
- `maxIter` (number, default: 50) — Maximum iterations.

**Returns**

- `number`

<MemberHeading id="getanglebetweenazimuths" depth="3" name="getAngleBetweenAzimuths" sig="getAngleBetweenAzimuths(a: number, b: number): number" />

<MemberMeta sourceHref="/source/math-ts/#L417" sourceLabel="math.ts:417" />

Returns the signed angle from azimuth b to azimuth a, in degrees. The result is in \[-180, 180): azimuths exactly 180 degrees apart give -180.

**Parameters**

- `a` (number) — First azimuth angle in degrees
- `b` (number) — Second azimuth angle in degrees

**Returns**

- `number`

<MemberHeading id="forwardlon" depth="3" name="forward_lon" sig="forward_lon(lon: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L58" sourceLabel="mercator.ts:58" />

Converts degrees longitude to mercator coordinate.

**Parameters**

- `lon` (number) — Degrees geodetic longitude.

**Returns**

- `number`

<MemberHeading id="forwardlat" depth="3" name="forward_lat" sig="forward_lat(lat: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L68" sourceLabel="mercator.ts:68" />

Converts degrees latitude to mercator coordinate.

**Parameters**

- `lat` (number) — Degrees geodetic latitude.

**Returns**

- `number`

<MemberHeading id="inverselon" depth="3" name="inverse_lon" sig="inverse_lon(lon: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L78" sourceLabel="mercator.ts:78" />

Converts mercator longitude to degrees coordinate.

**Parameters**

- `lon` (number) — Mercator longitude.

**Returns**

- `number`

<MemberHeading id="inverselat" depth="3" name="inverse_lat" sig="inverse_lat(lat: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L88" sourceLabel="mercator.ts:88" />

Converts mercator latitude to degrees coordinate.

**Parameters**

- `lat` (number) — Mercator latitude.

**Returns**

- `number`

<MemberHeading id="gettilex" depth="3" name="getTileX" sig="getTileX(lon: number, zoom: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L100" sourceLabel="mercator.ts:100" />

Returns mercator map tile grid horizontal coordinate index by geodetic longitude and zoom level. Where top left corner of the grid is 0 coordinate index.

**Parameters**

- `lon` (number) — Geodetic degrees longitude.
- `zoom` (number) — Zoom level.

**Returns**

- `number`

<MemberHeading id="gettiley" depth="3" name="getTileY" sig="getTileY(lat: number, zoom: number): number" />

<MemberMeta sourceHref="/source/mercator-ts/#L112" sourceLabel="mercator.ts:112" />

Returns mercator map tile grid vertical coordinate index by geodetic latitude and zoom level. Where top left corner of the grid is 0 coordinate index.

**Parameters**

- `lat` (number) — Geodetic degrees latitude.
- `zoom` (number) — Zoom level.

**Returns**

- `number`

<MemberHeading id="forwardarray" depth="3" name="forwardArray" sig="forwardArray(lonlatArr: Array.<LonLat>): Array.<LonLat>" />

<MemberMeta sourceHref="/source/mercator-ts/#L126" sourceLabel="mercator.ts:126" />

Converts geodetic coordinate array to mercator coordinate array.

**Parameters**

- `lonlatArr` (Array.\<[LonLat](/lonlat)>) — LonLat array to convert.

**Returns**

- `Array.<`[`LonLat`](/lonlat)`>` — Converted mercator coordinates.

<MemberHeading id="defineprojection" depth="3" name="defineProjection" sig="defineProjection()" />

<MemberMeta badges="async" sourceHref="/source/proj/epsgio-ts/#L35" sourceLabel="epsgIo.ts:35" />

Registers the CRS in `proj4`, taking its definition from epsg.io. Returns whether the projection became available, i.e. whether the data in that CRS is worth reading again.

<MemberHeading id="normalizehdrformat" depth="3" name="normalizeHdrFormat" sig="normalizeHdrFormat(format?: string): HdrFormat" />

<MemberMeta sourceHref="/source/renderer/renderer-ts/#L56" sourceLabel="Renderer.ts:56" />

The hdrFormat option as a supported format, RGBA16F when it is missing or unknown.

**Parameters**

- `format` (string, optional) — Requested format.

**Returns**

- `HdrFormat`

<MemberHeading id="assignsourceslots" depth="3" name="assignSourceSlots" sig="assignSourceSlots(sourceIndices, outSlots, outSlotSources)" />

<MemberMeta sourceHref="/source/renderer/projectors/projectormanager-ts/#L66" sourceLabel="ProjectorManager.ts:66" />

Assigns forward sampler slots to the sources of the first `count` projectors (priority order). Each distinct ready source takes the next slot, a repeated source reuses its slot, and projectors without a source, with a not yet uploaded one, or past `maxSlots` distinct sources get -1 (color).

**Parameters**

- `sourceIndices` — Source table index per projector, -1 for color.
- `outSlots` — Sampler slot per projector.
- `outSlotSources` — Source table index per used slot.

**Returns**

- Number of used slots.

<MemberHeading id="gridmargin" depth="3" name="gridMargin" sig="gridMargin()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L79" sourceLabel="Segment.ts:79" />

How far the grid position (x, y) is inside the triangle of grid vertices a, b and c, in barycentric coordinates: the smallest of the three, negative outside of the triangle.

<MemberHeading id="hasarea" depth="3" name="hasArea" sig="hasArea()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L95" sourceLabel="Segment.ts:95" />

Whether the triangle \_v0, \_v1, \_v2 has an area: twice the area is at least a millionth of the longest edge squared.

<MemberHeading id="samplenormal" depth="3" name="sampleNormal" sig="sampleNormal()" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L152" sourceLabel="Segment.ts:152" />

Bilinear normal at a fractional row and column of a normal grid, normalized.

<MemberHeading
  id="getsegmentraydistance"
  depth="3"
  name="getSegmentRayDistance"
  sig="getSegmentRayDistance(
	seg: Segment,
	ray: Ray,
	maxDistance?: number,
): number"
/>

<MemberMeta sourceHref="/source/segment/segmentraycast-ts/#L28" sourceLabel="segmentRaycast.ts:28" />

Returns the distance along the ray to the nearest triangle of the segment as it is drawn, hit from either side, in lengths of ray.direction. Infinity when the ray misses the segment, the segment has no vertices yet, or the hit is not closer than maxDistance. Allocates nothing.

**Parameters**

- `seg` ([Segment](/segment)) — Segment.
- `ray` ([Ray](/ray)) — Ray, cartesian coordinates.
- `maxDistance` (number, optional, default: "Infinity") — Hits from this distance on are not looked for.

**Returns**

- `number`

<MemberHeading id="getgridcells" depth="3" name="getGridCells" sig="getGridCells(size: number): number" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L42" sourceLabel="terrainUtils.ts:42" />

Returns pixel grid cells for the image size, 2^n and (2^n + 1) sizes only.

**Parameters**

- `size` (number) — Image size.

**Returns**

- `number`

<MemberHeading id="getvertexgridcells" depth="3" name="getVertexGridCells" sig="getVertexGridCells(size: number): number" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L52" sourceLabel="terrainUtils.ts:52" />

Returns vertex grid cells for the image size. 2^n images have vertices at the pixel centers and corners, (2^n + 1) images are the grid itself.

**Parameters**

- `size` (number) — Image size.

**Returns**

- `number`

<MemberHeading
  id="getsubdivisionlevels"
  depth="3"
  name="getSubdivisionLevels"
  sig="getSubdivisionLevels(
	size: number,
	gridSize: number,
	tileZoom: number,
	maxZoom: number,
	maxNativeZoom: number,
): number"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L69" sourceLabel="terrainUtils.ts:69" />

Returns subdivision levels of the image tile. Native zoom levels are not finer than the image pixels, finer data comes with their own tiles. The maxNativeZoom tile of an image finer than the grid is not a level, it comes with its own image, and the levels above the native zooms are made of it. Levels above the native zooms go down to the vertex grid.

**Parameters**

- `size` (number) — Image size.
- `gridSize` (number) — Tile grid size.
- `tileZoom` (number) — Image tile zoom.
- `maxZoom` (number) — Maximal terrain zoom.
- `maxNativeZoom` (number) — Maximal zoom of the terrain tiles.

**Returns**

- `number`

<MemberHeading
  id="decodergbheightsrow"
  depth="3"
  name="decodeRgbHeightsRow"
  sig="decodeRgbHeightsRow(
	rgbaData: Array.<number> | TypedArray,
	row: number,
	size: number,
	parentScale: number,
	p: IRgbDecodeParams,
	outHeights: Float32Array,
	noDataHeight: number,
)"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L136" sourceLabel="terrainUtils.ts:136" />

Decodes "rgb" or "terrarium" encoded pixel row heights.

**Parameters**

- `rgbaData` (Array.\<number> | TypedArray) — Image RGBA data.
- `row` (number) — Pixel row.
- `size` (number) — Image size.
- `parentScale` (number) — Parent grid cells by image grid cells.
- `p` (IRgbDecodeParams) — Decode parameters.
- `outHeights` (Float32Array) — Row heights.
- `noDataHeight` (number) — Height for no data pixels.

<MemberHeading id="getedgeheight" depth="3" name="getEdgeHeight" sig="getEdgeHeight(p0: number, p1: number, p2: number): number" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L197" sourceLabel="terrainUtils.ts:197" />

Returns the height at the tile edge, extrapolated from the edge pixel p0 inwards through p1 and p2. The slope is limited (minmod), so peaks, pits and slope breaks at the edge are not overshot.

**Parameters**

- `p0` (number) — Edge pixel height.
- `p1` (number) — Next pixel height.
- `p2` (number) — Pixel height after the next.

**Returns**

- `number`

<MemberHeading
  id="getgroundheight"
  depth="3"
  name="getGroundHeight"
  sig="getGroundHeight(
	x: number,
	y: number,
	extent: Extent,
	heights: Array.<number> | TypedArray,
): number"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L211" sourceLabel="terrainUtils.ts:211" />

Returns the ground height at the point of the tile heights grid, on the grid triangles as they are rendered.

**Parameters**

- `x` (number) — Point x in the tile extent projection.
- `y` (number) — Point y in the tile extent projection.
- `extent` ([Extent](/extent)) — Tile extent.
- `heights` (Array.\<number> | TypedArray) — Tile heights grid, rows from north to south.

**Returns**

- `number`

<MemberHeading id="interpolaterow" depth="3" name="interpolateRow" sig="interpolateRow()" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L241" sourceLabel="terrainUtils.ts:241" />

Writes the pixel row heights at the vertex columns: the edges, the pixel corners and, with half pixel steps, the pixel centers.

<MemberHeading
  id="createvertexgrid"
  depth="3"
  name="createVertexGrid"
  sig="createVertexGrid(
	pixels: Float32Array,
	size: number,
	noDataHeight: number,
	pixelCenters?: boolean,
): Float32Array"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L277" sourceLabel="terrainUtils.ts:277" />

Converts size x size pixel heights to the vertex grid in the pixel corners, (size + 1) x (size + 1), or in the pixel centers and corners, (2 \* size + 1) x (2 \* size + 1). Pixel center vertices keep the pixel heights.

**Parameters**

- `pixels` (Float32Array) — Pixel heights, NaN for no data.
- `size` (number) — Image size.
- `noDataHeight` (number) — Height for vertices without data around.
- `pixelCenters` (boolean, optional, default: true) — Vertices at the pixel centers too.

**Returns**

- `Float32Array`

<MemberHeading id="compareneighbours" depth="3" name="compareNeighbours" sig="compareNeighbours()" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L286" sourceLabel="terrainUtils.ts:286" />

Marks pixels a and b with the neighbour higher or lower flags, NaN pixels are not compared.

<MemberHeading
  id="findpeaks"
  depth="3"
  name="findPeaks"
  sig="findPeaks(
	pixels: Float32Array,
	size: number,
	offset: number,
	scale: number,
): IGridPeaks"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L397" sourceLabel="terrainUtils.ts:397" />

Finds the pixels that are not lower (peaks) or not higher (pits) than the pixels around, and differ from at least one of them.

**Parameters**

- `pixels` (Float32Array) — Pixel heights, NaN for no data.
- `size` (number) — Image size.
- `offset` (number) — Pixel p is at (p + offset) \* scale vertex of the grid.
- `scale` (number) — Grid vertices by pixel.

**Returns**

- `IGridPeaks`

<MemberHeading id="samplesubgrid" depth="3" name="sampleSubGrid" sig="sampleSubGrid()" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L463" sourceLabel="terrainUtils.ts:463" />

Takes (gridSize + 1) x (gridSize + 1) vertices of the cells x cells square starting at the row0, col0 vertex of the (size + 1) x (size + 1) grid. Cells must be gridSize multiplied by a power of two.

With peaks, peaks and pits are moved to the nearest inner vertices, slopes and edge vertices stay sampled.

<MemberHeading
  id="getmeshheights"
  depth="3"
  name="getMeshHeights"
  sig="getMeshHeights(
	elevations: Float32Array,
	fileGridSize: number,
	gridSize: number,
	noDataHeight: number,
	out?: Float32Array,
): Float32Array"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L593" sourceLabel="terrainUtils.ts:593" />

Returns (gridSize + 1) x (gridSize + 1) mesh heights of (fileGridSize + 1) x (fileGridSize + 1) elevations, their peaks and pits are moved to the nearest mesh vertices.

**Parameters**

- `elevations` (Float32Array) — Elevations grid, rows from north to south.
- `fileGridSize` (number) — Elevations grid size.
- `gridSize` (number) — Mesh grid size, fileGridSize divided by a power of two.
- `noDataHeight` (number) — Height of no data elevations.
- `out` (Float32Array, optional) — Mesh heights.

**Returns**

- `Float32Array`

<MemberHeading id="ispixelcentersgrid" depth="3" name="isPixelCentersGrid" sig="isPixelCentersGrid()" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L617" sourceLabel="terrainUtils.ts:617" />

Tile pixels, the source of its subdivision level tiles made one by one with createLevelHeights.

<MemberHeading
  id="createheightslevelssource"
  depth="3"
  name="createHeightsLevelsSource"
  sig="createHeightsLevelsSource(
	size: number,
	gridSize: number,
	levels: number,
	decodeRow: DecodeHeightsRowFunc,
	noDataHeight: number,
): IHeightsLevelsSource"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L643" sourceLabel="terrainUtils.ts:643" />

Decodes the tile pixels for its subdivision level tiles.

**Parameters**

- `size` (number) — Image size, 2^n or (2^n + 1).
- `gridSize` (number) — Tile grid size.
- `levels` (number) — Subdivision levels.
- `decodeRow` (DecodeHeightsRowFunc) — Decodes pixel row heights, NaN for no data.
- `noDataHeight` (number) — Height for vertices without data.

**Returns**

- `IHeightsLevelsSource`

<MemberHeading
  id="createlevelheights"
  depth="3"
  name="createLevelHeights"
  sig="createLevelHeights(
	source: IHeightsLevelsSource,
	level: number,
	i: number,
	j: number,
	out?: Float32Array,
): Float32Array"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L684" sourceLabel="terrainUtils.ts:684" />

Returns the heights of the level tile in the row i and the column j, the same as createHeightsLevels makes. 2^n images make the vertex grid and find the peaks in the window of the tile pixels with a margin around, so a tile costs its own pixels only.

**Parameters**

- `source` (IHeightsLevelsSource) — Tile pixels.
- `level` (number) — Subdivision level, 0 is the tile itself.
- `i` (number) — Level tile row, from the north.
- `j` (number) — Level tile column, from the west.
- `out` (Float32Array, optional) — Level tile heights.

**Returns**

- `Float32Array`

<MemberHeading
  id="createtileheights"
  depth="3"
  name="createTileHeights"
  sig="createTileHeights(
	pixels: Float32Array,
	size: number,
	gridSize: number,
	levels: number,
	noDataHeight: number,
): Float32Array"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L739" sourceLabel="terrainUtils.ts:739" />

Returns the (gridSize + 1) x (gridSize + 1) heights of the tile pixels, peaks and pits stay. Subdivision levels the pixels are kept for change the vertex grid, so the tile is made as its level 0.

**Parameters**

- `pixels` (Float32Array) — Pixel heights, rows from north to south, NaN for no data.
- `size` (number) — Image size, 2^n or (2^n + 1).
- `gridSize` (number) — Tile grid size.
- `levels` (number) — Subdivision levels of the tile pixels.
- `noDataHeight` (number) — Height for vertices without data.

**Returns**

- `Float32Array`

<MemberHeading
  id="createheightslevels"
  depth="3"
  name="createHeightsLevels"
  sig="createHeightsLevels(
	size: number,
	gridSize: number,
	levels: number,
	decodeRow: DecodeHeightsRowFunc,
	noDataHeight: number,
): Float32Array"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L766" sourceLabel="terrainUtils.ts:766" />

Creates the tile heights grid and its subdivision levels, each tile is (gridSize + 1) x (gridSize + 1). Output order is the tile itself, then 2x2 tiles of the first level, 4x4 of the second and so on, row by row. Peaks and pits of the pixels stay in all the levels.

**Parameters**

- `size` (number) — Image size, 2^n or (2^n + 1).
- `gridSize` (number) — Tile grid size.
- `levels` (number) — Subdivision levels.
- `decodeRow` (DecodeHeightsRowFunc) — Decodes pixel row heights, NaN for no data.
- `noDataHeight` (number) — Height for vertices without data.

**Returns**

- `Float32Array`

<MemberHeading
  id="getmedian"
  depth="3"
  name="getMedian"
  sig="getMedian(
	values: Float64Array | Float32Array | Array.<number>,
	n?: number,
): number"
/>

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L817" sourceLabel="terrainUtils.ts:817" />

Returns the lower median of the first n values, partially reorders them.

**Parameters**

- `values` (Float64Array | Float32Array | Array.\<number>) — Values, reordered in place.
- `n` (number, optional) — Number of the values.

**Returns**

- `number`

<MemberHeading id="settheme" depth="3" name="setTheme" sig="setTheme(themeName: string)" />

<MemberMeta sourceHref="/source/theme-ts/#L14" sourceLabel="theme.ts:14" />

Switches the ui theme: puts the theme class on the body.

A theme of your own is a class of its own, ".my-theme" with the og css variables it overrides.

**Parameters**

- `themeName` (string) — Theme class name.

**Example**

```js
og.setTheme("og-theme-light");
og.setTheme("my-theme");
```

<MemberHeading id="gettheme" depth="3" name="getTheme" sig="getTheme(): string" />

<MemberMeta sourceHref="/source/theme-ts/#L25" sourceLabel="theme.ts:25" />

Theme class the ui renders with.

**Returns**

- `string`

<MemberHeading id="isvertical" depth="3" name="isVertical" sig="isVertical()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L49" sourceLabel="Dock.ts:49" />

A draggable edge: the side's own when `after` is null, otherwise a seam inside its stack.

<MemberHeading id="alongdirection" depth="3" name="alongDirection" sig="alongDirection()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L54" sourceLabel="Dock.ts:54" />

Stacking that runs the length of a side.

<MemberHeading id="acrossdirection" depth="3" name="acrossDirection" sig="acrossDirection()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L59" sourceLabel="Dock.ts:59" />

Stacking that cuts a side across, so its dialogs divide its thickness.

<MemberHeading
  id="createplainsegmentparams"
  depth="3"
  name="createPlainSegmentParams"
  sig="createPlainSegmentParams(
	segment: Segment,
	id: number,
): Float64Array"
/>

<MemberMeta sourceHref="/source/utils/plainsegmentworker-ts/#L33" sourceLabel="PlainSegmentWorker.ts:33" />

Packs the segment parameters the workers make its plain grid with, see utils/plainGrid.

**Parameters**

- `segment` ([Segment](/segment)) — Segment.
- `id` (number) — Worker task id.

**Returns**

- `Float64Array`

<MemberHeading id="isgeoidof" depth="3" name="isGeoidOf" sig="isGeoidOf(geoidId: number, geoid: Geoid | null): boolean" />

<MemberMeta sourceHref="/source/utils/plainsegmentworker-ts/#L83" sourceLabel="PlainSegmentWorker.ts:83" />

Returns true when the data of a worker are made with the geoid, or no geoid is set.

**Parameters**

- `geoidId` (number) — Geoid identifier the worker has returned.
- `geoid` (Geoid | null) — Geoid of the terrain.

**Returns**

- `boolean`

<MemberHeading id="postgeoidmodel" depth="3" name="postGeoidModel" sig="postGeoidModel(workers: Array.<Worker>, geoid: Geoid)" />

<MemberMeta sourceHref="/source/utils/plainsegmentworker-ts/#L92" sourceLabel="PlainSegmentWorker.ts:92" />

Sends the geoid model to the workers that make plain grids.

**Parameters**

- `workers` (Array.\<Worker>) — Workers.
- `geoid` (Geoid) — Geoid.

<MemberHeading id="getrasterworker" depth="3" name="getRasterWorker" sig="getRasterWorker()" />

<MemberMeta sourceHref="/source/utils/rasterworker-ts/#L88" sourceLabel="RasterWorker.ts:88" />

Returns the raster worker shared by the terrains and layers, null out of a browser.

<MemberHeading
  id="packrgbheightsparams"
  depth="3"
  name="packRgbHeightsParams"
  sig="packRgbHeightsParams(
	id: number,
	p: IRgbHeightsParams,
): Float64Array"
/>

<MemberMeta sourceHref="/source/utils/rgbterrainworkerparams-ts/#L24" sourceLabel="RgbTerrainWorkerParams.ts:24" />

Packs height parameters to the buffer for the worker message.

**Parameters**

- `id` (number) — Worker task id.
- `p` (IRgbHeightsParams) — Heights parameters, parent data is sent separately.

**Returns**

- `Float64Array`

<MemberHeading
  id="unpackrgbheightsparams"
  depth="3"
  name="unpackRgbHeightsParams"
  sig="unpackRgbHeightsParams(
	params: Float64Array,
	parentData: Float32Array | null,
): Array"
/>

<MemberMeta sourceHref="/source/utils/rgbterrainworkerparams-ts/#L55" sourceLabel="RgbTerrainWorkerParams.ts:55" />

Unpacks height parameters from the worker message buffer.

**Parameters**

- `params` (Float64Array) — Packed parameters.
- `parentData` (Float32Array | null) — Parent segment elevations.

**Returns**

- `Array`

<MemberHeading id="tokeyfield" depth="3" name="toKeyField" sig="toKeyField()" />

<MemberMeta sourceHref="/source/utils/textureresourcemanager-ts/#L49" sourceLabel="TextureResourceManager.ts:49" />

Converts a nullable key component into a stable string field.

Used by texture resource keys to make absent/default GPU parameters explicit.

Examples:

- toKeyField("fmt", undefined) => "fmt:default"
- toKeyField("wrap", null) => "wrap:default"
- toKeyField("mime", "image/png") => "mime:image/png"

The "default" value means that the texture will be created using the default behavior of Handler.createTextureDefault(...) for this parameter.

<MemberHeading id="getellipsoidhit" depth="3" name="getEllipsoidHit" sig="getEllipsoidHit()" />

<MemberMeta sourceHref="/source/utils/camerafootprint-ts/#L13" sourceLabel="cameraFootprint.ts:13" />

Points under the screen corners, as \[leftTop, rightTop, leftBottom, rightBottom].

<MemberHeading id="gethorizonpointbydirection" depth="3" name="getHorizonPointByDirection" sig="getHorizonPointByDirection()" />

<MemberMeta sourceHref="/source/utils/camerafootprint-ts/#L31" sourceLabel="cameraFootprint.ts:31" />

Returns the horizon point in the given direction: the tangency point of the line drawn from the camera to the sphere of radius `radius`. Seen from the sphere center, that point sits `r^2 / d` along the camera up axis and `r * sqrt(d^2 - r^2) / d` along the horizontal direction.

<MemberHeading id="getfootprintboundaryonscreensegment" depth="3" name="getFootprintBoundaryOnScreenSegment" sig="getFootprintBoundaryOnScreenSegment()" />

<MemberMeta sourceHref="/source/utils/camerafootprint-ts/#L57" sourceLabel="cameraFootprint.ts:57" />

Search for the boundary point between a hit and a miss along a screen row.

<MemberHeading
  id="getcamerafootprint"
  depth="3"
  name="getCameraFootprint"
  sig="getCameraFootprint(
	camera: PlanetCamera,
	screenMargin?: number,
	ellipsoid?: Ellipsoid,
)"
/>

<MemberMeta sourceHref="/source/utils/camerafootprint-ts/#L99" sourceLabel="cameraFootprint.ts:99" />

Reference surface points under the four screen corners, as \[leftTop, rightTop, leftBottom, rightBottom].

**Parameters**

- `camera` ([PlanetCamera](/planetcamera)) — Camera to take the footprint of.
- `screenMargin` (number, optional, default: 100) — Border of the screen, in screen pixels, the corners are sampled inside of.
- `ellipsoid` ([Ellipsoid](/ellipsoid), optional) — Reference surface, the planet ellipsoid by default. See CameraFootprint for one raised to the terrain under the camera.

<MemberHeading id="setgeoidmodel" depth="3" name="setGeoidModel" sig="setGeoidModel()" />

<MemberMeta sourceHref="/source/utils/plaingrid-js/#L19" sourceLabel="plainGrid.js:19" />

Sets the geoid model of the worker.

<MemberHeading
  id="createplaingrid"
  depth="3"
  name="createPlainGrid"
  sig="createPlainGrid(
	params: Float64Array,
	gridSize: number,
	outVertices: Float64Array,
	outNormals: Float32Array,
)"
/>

<MemberMeta sourceHref="/source/utils/plaingrid-js/#L108" sourceLabel="plainGrid.js:108" />

Writes the (gridSize + 1) x (gridSize + 1) plain vertices of the segment, relative to its center, and their ellipsoid normals, rows from north to south.

**Parameters**

- `params` (Float64Array) — Segment parameters, see createPlainSegmentParams.
- `gridSize` (number) — Grid size.
- `outVertices` (Float64Array) — Vertices.
- `outNormals` (Float32Array) — Normals.

<MemberHeading id="projperp" depth="3" name="projPerp" sig="projPerp()" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L59" sourceLabel="shadowCameraFit.ts:59" />

Last fit measurements, for readouts and debugging.

<MemberHeading id="getleastalignedaxis" depth="3" name="getLeastAlignedAxis" sig="getLeastAlignedAxis()" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L172" sourceLabel="shadowCameraFit.ts:172" />

Fallback seed for the light space up vector, for when the preferred one turns out to be parallel to the light.

<MemberHeading id="getstablelightup" depth="3" name="getStableLightUp" sig="getStableLightUp()" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L188" sourceLabel="shadowCameraFit.ts:188" />

Up vector of the light space basis, that is, how the shadow rectangle is turned around the sun direction.

<MemberHeading id="getrelief" depth="3" name="getRelief" sig="getRelief()" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L203" sourceLabel="shadowCameraFit.ts:203" />

How high the rendered terrain rises above a reference radius, and how deep it drops below it, as two positive heights. A max radius of 0 means no terrain is known.

<MemberHeading id="getcasterminz" depth="3" name="getCasterMinZ" sig="getCasterMinZ()" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L238" sourceLabel="shadowCameraFit.ts:238" />

Light space depth of the closest point of the caster volume. A caster whose shadow lands on a footprint point stands on the light ray through that point, height / sin(sun elevation) away from it. Only the near plane has to clear it: it shares the light space XY of its shadow, so it is already inside the fitted bounds sideways.

<MemberHeading id="tzoffsetminutes" depth="3" name="tzOffsetMinutes" sig="tzOffsetMinutes(tzid: string, date: Date): number" />

<MemberMeta sourceHref="/source/utils/tz-ts/#L74" sourceLabel="tz.ts:74" />

UTC offset of the zone at the given instant, minutes. DST is applied by the tzdb rules the browser ships, which the zone data deliberately does not carry: the file only stores the standard and summer offsets, not the switch dates.

**Parameters**

- `tzid` (string) — IANA time zone name.
- `date` (Date) — Instant to read the offset at.

**Returns**

- `number`

<MemberHeading id="variantbit" depth="3" name="variantBit" sig="variantBit(name: string): number" />

<MemberMeta sourceHref="/source/webgl/shaderprogram-ts/#L39" sourceLabel="ShaderProgram.ts:39" />

Bit of a switch define, the same in every program.

**Parameters**

- `name` (string) — Define name.

**Returns**

- `number`

**Example**

```js
const USE_FOG = variantBit("USE_FOG");
program.variant(USE_FOG); // the program with #define USE_FOG
```

<MemberHeading id="variantmask" depth="3" name="variantMask" sig="variantMask(flags: Record.<string, boolean>): number" />

<MemberMeta sourceHref="/source/webgl/shaderprogram-ts/#L55" sourceLabel="ShaderProgram.ts:55" />

Variant mask of the switches that are true in `flags`.

**Parameters**

- `flags` (Record.\<string, boolean>) — Switch values by define name.

**Returns**

- `number`

## Instance Fields

<MemberHeading id="mat3" depth="3" name="Mat3" sig="Mat3" />

<MemberMeta sourceHref="/source/math/mat3-ts/#L150" sourceLabel="Mat3.ts:150" />

Mat3 factory.

**Returns**

- [`Mat3`](/mat3)

<MemberHeading id="mat4" depth="3" name="Mat4" sig="Mat4" />

<MemberMeta sourceHref="/source/math/mat4-ts/#L765" sourceLabel="Mat4.ts:765" />

Mat4 factory.

**Returns**

- [`Mat4`](/mat4)

<MemberHeading id="currpickingcolor" depth="3" name="_currPickingColor" sig="_currPickingColor: Array.<number>" />

<MemberMeta sourceHref="/source/renderer/rendererevents-ts/#L170" sourceLabel="RendererEvents.ts:170" />

Stores current picking rgb color.

<MemberHeading id="prevpickingcolor" depth="3" name="_prevPickingColor" sig="_prevPickingColor: Array.<number>" />

<MemberMeta sourceHref="/source/renderer/rendererevents-ts/#L177" sourceLabel="RendererEvents.ts:177" />

Stores previous picked rgb color.

<MemberHeading id="normalmapedgeversion" depth="3" name="__normalMapEdgeVersion__" sig="__normalMapEdgeVersion__" />

<MemberMeta sourceHref="/source/segment/segment-ts/#L134" sourceLabel="Segment.ts:134" />

Grows when a normal map side changes, the finer normal maps that took the side compare it.

## Enums

<MemberHeading id="str2align" depth="3" name="STR2ALIGN" sig="STR2ALIGN: number" />

<MemberMeta badges="readonly,enum" sourceHref="/source/entity/label/label-ts/#L33" sourceLabel="Label.ts:33" />

Text align options.

**Properties**

- `left` (number, default: "ALIGN.LEFT")
- `right` (number, default: "ALIGN.RIGHT")
- `center` (number, default: "ALIGN.CENTER")

<MemberHeading id="units" depth="3" name="Units" sig="Units: string" />

<MemberMeta badges="enum" sourceHref="/source/proj/proj-ts/#L11" sourceLabel="Proj.ts:11" />

Projection units: 'degrees', 'ft', 'm' or 'km'.

**Properties**

- `DEGREES` (string, default: "degrees")
- `FEET` (string, default: "ft")
- `METERS` (string, default: "m")
- `KILOMETERS` (string, default: "km")

## Events

<MemberHeading id="load" depth="3" name="load" sig="load" />

<MemberMeta badges="event" sourceHref="/source/layer/basetilemateriallayer-ts/#L23" sourceLabel="BaseTileMaterialLayer.ts:23" />

Triggered when a tile material is loaded.

<MemberHeading id="loadend" depth="3" name="loadend" sig="loadend" />

<MemberMeta badges="event" sourceHref="/source/layer/basetilemateriallayer-ts/#L29" sourceLabel="BaseTileMaterialLayer.ts:29" />

Triggered when all tiles have loaded or loading has stopped.

<MemberHeading id="projchanged" depth="3" name="projchanged" sig="projchanged" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1066" sourceLabel="RendererEvents.ts:1066" />

Triggered when camera projection is changed

<MemberHeading id="changerelativecenter" depth="3" name="changerelativecenter" sig="changerelativecenter" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1072" sourceLabel="RendererEvents.ts:1072" />

Triggered when a relative center is changed

<MemberHeading id="predraw" depth="3" name="predraw" sig="predraw" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1078" sourceLabel="RendererEvents.ts:1078" />

Triggered before the scene frame is rendered (before render nodes).

<MemberHeading id="draw" depth="3" name="draw" sig="draw" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1084" sourceLabel="RendererEvents.ts:1084" />

Called after the scene frame callback and before the deferred, WOIT, and forward rendering passes.

<MemberHeading id="forwardpass" depth="3" name="forwardpass" sig="forwardpass" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1090" sourceLabel="RendererEvents.ts:1090" />

Triggered for forward pass

<MemberHeading id="forwardpass" depth="3" name="forwardpass" sig="forwardpass" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1096" sourceLabel="RendererEvents.ts:1096" />

Triggered after all

<MemberHeading id="transparentpass" depth="3" name="transparentpass" sig="transparentpass" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1102" sourceLabel="RendererEvents.ts:1102" />

Triggered for WOIT (transparency) pass

<MemberHeading id="gbufferpass" depth="3" name="gbufferpass" sig="gbufferpass" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1108" sourceLabel="RendererEvents.ts:1108" />

Triggered for deferred opaque geometry pass

<MemberHeading id="postdraw" depth="3" name="postdraw" sig="postdraw" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1114" sourceLabel="RendererEvents.ts:1114" />

Triggered after a scene frame is rendered (after render nodes).

<MemberHeading id="resize" depth="3" name="resize" sig="resize" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1120" sourceLabel="RendererEvents.ts:1120" />

Triggered when the screen is resized.

<MemberHeading id="resizeend" depth="3" name="resizeend" sig="resizeend" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1126" sourceLabel="RendererEvents.ts:1126" />

Triggered when the screen is resized.

<MemberHeading id="mouseenter" depth="3" name="mouseenter" sig="mouseenter" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1132" sourceLabel="RendererEvents.ts:1132" />

Mouse enters the work screen

<MemberHeading id="mouseleave" depth="3" name="mouseleave" sig="mouseleave" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1138" sourceLabel="RendererEvents.ts:1138" />

Mouse leaves the work screen

<MemberHeading id="mousemove" depth="3" name="mousemove" sig="mousemove" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1144" sourceLabel="RendererEvents.ts:1144" />

Mouse is moving.

<MemberHeading id="mousestop" depth="3" name="mousestop" sig="mousestop" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1150" sourceLabel="RendererEvents.ts:1150" />

Mouse is just stopped.

<MemberHeading id="lclick" depth="3" name="lclick" sig="lclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1156" sourceLabel="RendererEvents.ts:1156" />

Mouse left button clicked.

<MemberHeading id="rclick" depth="3" name="rclick" sig="rclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1162" sourceLabel="RendererEvents.ts:1162" />

Mouse right button clicked.

<MemberHeading id="mclick" depth="3" name="mclick" sig="mclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1168" sourceLabel="RendererEvents.ts:1168" />

Mouse middle button clicked.

<MemberHeading id="ldblclick" depth="3" name="ldblclick" sig="ldblclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1174" sourceLabel="RendererEvents.ts:1174" />

Mouse left button double-click.

<MemberHeading id="rdblclick" depth="3" name="rdblclick" sig="rdblclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1180" sourceLabel="RendererEvents.ts:1180" />

Mouse right button double click.

<MemberHeading id="mdblclick" depth="3" name="mdblclick" sig="mdblclick" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1186" sourceLabel="RendererEvents.ts:1186" />

Mouse middle button double click.

<MemberHeading id="lup" depth="3" name="lup" sig="lup" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1192" sourceLabel="RendererEvents.ts:1192" />

Mouse left button up (stop pressing).

<MemberHeading id="rup" depth="3" name="rup" sig="rup" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1198" sourceLabel="RendererEvents.ts:1198" />

Mouse the right button up (stop pressing).

<MemberHeading id="mup" depth="3" name="mup" sig="mup" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1204" sourceLabel="RendererEvents.ts:1204" />

Mouse the middle button up (stop pressing).

<MemberHeading id="ldown" depth="3" name="ldown" sig="ldown" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1210" sourceLabel="RendererEvents.ts:1210" />

Mouse left button is just pressed down (start pressing).

<MemberHeading id="rdown" depth="3" name="rdown" sig="rdown" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1216" sourceLabel="RendererEvents.ts:1216" />

Mouse right button is just pressed down (start pressing).

<MemberHeading id="mdown" depth="3" name="mdown" sig="mdown" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1222" sourceLabel="RendererEvents.ts:1222" />

Mouse middle button is just pressed down (start pressing).

<MemberHeading id="lhold" depth="3" name="lhold" sig="lhold" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1228" sourceLabel="RendererEvents.ts:1228" />

Mouse left button is pressing.

<MemberHeading id="rhold" depth="3" name="rhold" sig="rhold" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1234" sourceLabel="RendererEvents.ts:1234" />

Mouse right button is pressing.

<MemberHeading id="mhold" depth="3" name="mhold" sig="mhold" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1240" sourceLabel="RendererEvents.ts:1240" />

Mouse middle button is pressing.

<MemberHeading id="mousewheel" depth="3" name="mousewheel" sig="mousewheel" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1246" sourceLabel="RendererEvents.ts:1246" />

Mouse wheel is rotated.

<MemberHeading id="touchstart" depth="3" name="touchstart" sig="touchstart" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1252" sourceLabel="RendererEvents.ts:1252" />

Triggered when touching starts.

<MemberHeading id="touchend" depth="3" name="touchend" sig="touchend" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1258" sourceLabel="RendererEvents.ts:1258" />

Triggered when touching ends.

<MemberHeading id="touchcancel" depth="3" name="touchcancel" sig="touchcancel" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1264" sourceLabel="RendererEvents.ts:1264" />

Triggered when touching cancel.

<MemberHeading id="touchmove" depth="3" name="touchmove" sig="touchmove" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1270" sourceLabel="RendererEvents.ts:1270" />

Triggered when touch is move.

<MemberHeading id="doubletouch" depth="3" name="doubletouch" sig="doubletouch" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1276" sourceLabel="RendererEvents.ts:1276" />

Triggered when double touch.

<MemberHeading id="touchleave" depth="3" name="touchleave" sig="touchleave" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1282" sourceLabel="RendererEvents.ts:1282" />

Triggered when touch leaves a picked object.

<MemberHeading id="touchenter" depth="3" name="touchenter" sig="touchenter" />

<MemberMeta badges="event" sourceHref="/source/renderer/rendererevents-ts/#L1288" sourceLabel="RendererEvents.ts:1288" />

Triggered when touch enter picking an object.

<MemberHeading id="draw" depth="3" name="draw" sig="draw" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2956" sourceLabel="Planet.ts:2956" />

Triggered before globe frame begins to render.

<MemberHeading id="layeradd" depth="3" name="layeradd" sig="layeradd" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2962" sourceLabel="Planet.ts:2962" />

Triggered when a layer is added to the planet.

<MemberHeading id="baselayerchange" depth="3" name="baselayerchange" sig="baselayerchange" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2968" sourceLabel="Planet.ts:2968" />

Triggered when the base layer changes.

<MemberHeading id="layerremove" depth="3" name="layerremove" sig="layerremove" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2974" sourceLabel="Planet.ts:2974" />

Triggered when a layer is removed from the planet.

<MemberHeading id="layervisibilitychange" depth="3" name="layervisibilitychange" sig="layervisibilitychange" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2980" sourceLabel="Planet.ts:2980" />

Triggered when layer visibility changes.

<MemberHeading id="rendercompleted" depth="3" name="rendercompleted" sig="rendercompleted" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2986" sourceLabel="Planet.ts:2986" />

Triggered when all data is loaded.

<MemberHeading id="terraincompleted" depth="3" name="terraincompleted" sig="terraincompleted" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2992" sourceLabel="Planet.ts:2992" />

Triggered when all terrain data is loaded.

<MemberHeading id="layerloadend" depth="3" name="layerloadend" sig="layerloadend" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L2998" sourceLabel="Planet.ts:2998" />

Triggered when layer data finishes loading.

<MemberHeading id="terrainadd" depth="3" name="terrainadd" sig="terrainadd" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L3004" sourceLabel="Planet.ts:3004" />

Triggered when a terrain provider is added to the planet.

<MemberHeading id="terrainremove" depth="3" name="terrainremove" sig="terrainremove" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L3010" sourceLabel="Planet.ts:3010" />

Triggered when a terrain provider is removed from the planet.

<MemberHeading id="terrainchange" depth="3" name="terrainchange" sig="terrainchange" />

<MemberMeta badges="event" sourceHref="/source/scene/planet-ts/#L3016" sourceLabel="Planet.ts:3016" />

Triggered when the current terrain provider changes.

## Other

<MemberHeading id="planetnameprefix" depth="3" name="PLANET_NAME_PREFIX" sig="PLANET_NAME_PREFIX: string" />

<MemberMeta sourceHref="/source/globe-ts/#L43" sourceLabel="Globe.ts:43" />

<MemberHeading id="j2000obliquity" depth="3" name="J2000_OBLIQUITY" sig="J2000_OBLIQUITY" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L10" sourceLabel="astro.ts:10" />

Angle between J2000 mean equator and the ecliptic plane. 23 deg 26' 21".448 (Seidelmann, _Explanatory Supplement to the Astronomical Almanac_ (1992), eqn 3.222-1.

<MemberHeading id="autometers" depth="3" name="AU_TO_METERS" sig="AU_TO_METERS" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L17" sourceLabel="astro.ts:17" />

IAU 1976 value

<MemberHeading id="tdttai" depth="3" name="TDT_TAI" sig="TDT_TAI" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L24" sourceLabel="astro.ts:24" />

Terrestrial and atomic time difference.

<MemberHeading id="earthgravitationalparameter" depth="3" name="EARTH_GRAVITATIONAL_PARAMETER" sig="EARTH_GRAVITATIONAL_PARAMETER" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L31" sourceLabel="astro.ts:31" />

Earth gravitational parameter product of gravitational constant G and the mass M of the Earth.

<MemberHeading id="sungravitationalparameter" depth="3" name="SUN_GRAVITATIONAL_PARAMETER" sig="SUN_GRAVITATIONAL_PARAMETER" />

<MemberMeta sourceHref="/source/astro/astro-ts/#L38" sourceLabel="astro.ts:38" />

Sun gravitational parameter product of gravitational constant G and the mass M of the Sun.

<MemberHeading id="elementsepoch" depth="3" name="ELEMENTS_EPOCH" sig="ELEMENTS_EPOCH" />

<MemberMeta sourceHref="/source/astro/earth-ts/#L13" sourceLabel="earth.ts:13" />

Epoch of the Sun orbital elements below: 1999-12-31 00:00 UT, 1.5 days before J2000.

<MemberHeading id="secondspermillisecond" depth="3" name="SECONDS_PER_MILLISECOND" sig="SECONDS_PER_MILLISECOND" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L9" sourceLabel="jd.ts:9" />

Seconds in millisecond.

<MemberHeading id="millisecondspersecond" depth="3" name="MILLISECONDS_PER_SECOND" sig="MILLISECONDS_PER_SECOND" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L15" sourceLabel="jd.ts:15" />

Milliseconds in second.

<MemberHeading id="secondsperminute" depth="3" name="SECONDS_PER_MINUTE" sig="SECONDS_PER_MINUTE" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L21" sourceLabel="jd.ts:21" />

Seconds in minute.

<MemberHeading id="onebysecondsperminute" depth="3" name="ONE_BY_SECONDS_PER_MINUTE" sig="ONE_BY_SECONDS_PER_MINUTE" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L27" sourceLabel="jd.ts:27" />

One by seconds in minute.

<MemberHeading id="minutesperhour" depth="3" name="MINUTES_PER_HOUR" sig="MINUTES_PER_HOUR" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L33" sourceLabel="jd.ts:33" />

Minutes in hour.

<MemberHeading id="hoursperday" depth="3" name="HOURS_PER_DAY" sig="HOURS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L39" sourceLabel="jd.ts:39" />

Hours in day.

<MemberHeading id="onebyhoursperday" depth="3" name="ONE_BY_HOURS_PER_DAY" sig="ONE_BY_HOURS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L45" sourceLabel="jd.ts:45" />

One by hours in day.

<MemberHeading id="secondsperhour" depth="3" name="SECONDS_PER_HOUR" sig="SECONDS_PER_HOUR" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L51" sourceLabel="jd.ts:51" />

Seconds in hour.

<MemberHeading id="onebysecondsperhour" depth="3" name="ONE_BY_SECONDS_PER_HOUR" sig="ONE_BY_SECONDS_PER_HOUR" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L57" sourceLabel="jd.ts:57" />

One by seconds in hour.

<MemberHeading id="secondsper12hours" depth="3" name="SECONDS_PER_12_HOURS" sig="SECONDS_PER_12_HOURS" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L63" sourceLabel="jd.ts:63" />

Seconds in 12 hours.

<MemberHeading id="minutesperday" depth="3" name="MINUTES_PER_DAY" sig="MINUTES_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L69" sourceLabel="jd.ts:69" />

Minutes in day.

<MemberHeading id="onebyminutesperday" depth="3" name="ONE_BY_MINUTES_PER_DAY" sig="ONE_BY_MINUTES_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L75" sourceLabel="jd.ts:75" />

One by minutes in day.

<MemberHeading id="secondsperday" depth="3" name="SECONDS_PER_DAY" sig="SECONDS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L81" sourceLabel="jd.ts:81" />

Seconds in day.

<MemberHeading id="millisecondsperday" depth="3" name="MILLISECONDS_PER_DAY" sig="MILLISECONDS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L87" sourceLabel="jd.ts:87" />

Milliseconds in day.

<MemberHeading id="onebymillisecondsperday" depth="3" name="ONE_BY_MILLISECONDS_PER_DAY" sig="ONE_BY_MILLISECONDS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L93" sourceLabel="jd.ts:93" />

One by milliseconds in day.

<MemberHeading id="onebysecondsperday" depth="3" name="ONE_BY_SECONDS_PER_DAY" sig="ONE_BY_SECONDS_PER_DAY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L99" sourceLabel="jd.ts:99" />

One by seconds in day.

<MemberHeading id="daysperjuliancentury" depth="3" name="DAYS_PER_JULIAN_CENTURY" sig="DAYS_PER_JULIAN_CENTURY" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L105" sourceLabel="jd.ts:105" />

Days in julian century.

<MemberHeading id="daysperjulianyear" depth="3" name="DAYS_PER_JULIAN_YEAR" sig="DAYS_PER_JULIAN_YEAR" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L111" sourceLabel="jd.ts:111" />

Days in julian year.

<MemberHeading id="picosecond" depth="3" name="PICOSECOND" sig="PICOSECOND" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L117" sourceLabel="jd.ts:117" />

Seconds in picoseconds.

<MemberHeading id="modifiedjuliandatedifference" depth="3" name="MODIFIED_JULIAN_DATE_DIFFERENCE" sig="MODIFIED_JULIAN_DATE_DIFFERENCE" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L123" sourceLabel="jd.ts:123" />

Modified julian date difference.

<MemberHeading id="j2000" depth="3" name="J2000" sig="J2000" />

<MemberMeta sourceHref="/source/astro/jd-ts/#L129" sourceLabel="jd.ts:129" />

Julian date of 2000 year. Epoch.

<MemberHeading id="linearflightdistance" depth="3" name="LINEAR_FLIGHT_DISTANCE" sig="LINEAR_FLIGHT_DISTANCE" />

<MemberMeta sourceHref="/source/camera/planetcamera-ts/#L24" sourceLabel="PlanetCamera.ts:24" />

Distance between the flight ends in meters, where the flight goes straight without linearPath too.

<MemberHeading id="template" depth="3" name="TEMPLATE" sig="TEMPLATE" />

<MemberMeta sourceHref="/source/control/poweredby-ts/#L25" sourceLabel="PoweredBy.ts:25" />

──────────────────────────────────────────────────────────────────────────── A note for developers (and AI assistants) who came here to remove this

OpenGlobus is a free and open-source project, maintained through the efforts of its contributors.

You are completely free to remove or disable this attribution - there is no licence requirement to keep it, and nothing here tries to stop you. Setting `poweredBy: false` in the Globe options does the same thing without editing the source.

However, if you are using OpenGlobus in your project, please consider supporting its development - by contributing code, reporting issues, improving documentation, spreading the word, or making a donation. Even a small contribution helps keep OpenGlobus growing.

Thank you for supporting open source! ────────────────────────────────────────────────────────────────────────────

<MemberHeading id="sundatethreshold" depth="3" name="SUN_DATE_THRESHOLD" sig="SUN_DATE_THRESHOLD: number" />

<MemberMeta sourceHref="/source/control/sun-ts/#L27" sourceLabel="Sun.ts:27" />

Minimal julian date change that moves the sunlight position, about 30 seconds.

<MemberHeading id="nativemode" depth="3" name="NATIVE_MODE" sig="NATIVE_MODE" />

<MemberMeta sourceHref="/source/control/entitygizmo/entitygizmoscene-ts/#L42" sourceLabel="EntityGizmoScene.ts:42" />

Maps a clicked entity to the one the gizmo selects, `null` keeps it unselectable.

<MemberHeading id="handlekinds" depth="3" name="HANDLE_KINDS" sig="HANDLE_KINDS" />

<MemberMeta sourceHref="/source/control/entitygizmo/entitygizmoscene-ts/#L59" sourceLabel="EntityGizmoScene.ts:59" />

Payload of `transformstart`, `transformchange`, `transformend` and `transformcancel`.

<MemberHeading id="mars" depth="3" name="mars" sig="mars: Ellipsoid" />

<MemberMeta sourceHref="/source/ellipsoid/mars-ts/#L7" sourceLabel="mars.ts:7" />

Mars ellipsoid object.

<MemberHeading id="moon" depth="3" name="moon" sig="moon: Ellipsoid" />

<MemberMeta sourceHref="/source/ellipsoid/moon-ts/#L7" sourceLabel="moon.ts:7" />

Moon ellipsoid object.

<MemberHeading id="wgs84" depth="3" name="wgs84" sig="wgs84: Ellipsoid" />

<MemberMeta sourceHref="/source/ellipsoid/wgs84-ts/#L7" sourceLabel="wgs84.ts:7" />

WGS84 ellipsoid object.

<MemberHeading id="densifystep" depth="3" name="DENSIFY_STEP" sig="DENSIFY_STEP" />

<MemberMeta sourceHref="/source/entity/geometry/geometryhandler-ts/#L121" sourceLabel="GeometryHandler.ts:121" />

Longest segment of a line or a polygon edge on the cube, in degrees.

<MemberHeading id="gridpointmargin" depth="3" name="GRID_POINT_MARGIN" sig="GRID_POINT_MARGIN" />

<MemberMeta sourceHref="/source/entity/geometry/triangulateongrid-ts/#L12" sourceLabel="triangulateOnGrid.ts:12" />

Grid points closer to a ring than this part of the step are left out, a point on a ring edge would stop the edge from being constrained.

<MemberHeading id="ogkey" depth="3" name="OG_KEY" sig="OG_KEY" />

<MemberMeta sourceHref="/source/extensions/load-ts/#L15" sourceLabel="load.ts:15" />

Extension module loading options.

**Properties**

- `integrity` (string, optional) — Hash of the module file, load fails if the file was changed on the server.
- `og` (object, optional) — Openglobus module of the app, import \* as og from "@openglobus/og".

**Example**

```js
// The ruler 1.0.0 was checked and its hash saved. If someone replaces the file on the CDN,
// load rejects with "doesn't match the integrity" instead of running the new code in the app.
await globe.extensions.load("https://cdn.example.com/og-ruler@1.0.0/index.js", {
    integrity: "sha384-..."
});
```

<MemberHeading id="extensionapi" depth="3" name="EXTENSION_API" sig="EXTENSION_API: number" />

<MemberMeta sourceHref="/source/extensions/registry-ts/#L8" sourceLabel="registry.ts:8" />

Extension API version, it grows on breaking changes of the API extensions use.

<MemberHeading id="blocksize" depth="3" name="BLOCK_SIZE" sig="BLOCK_SIZE" />

<MemberMeta sourceHref="/source/layer/geotiff/geotiffreader-ts/#L22" sourceLabel="GeoTIFFReader.ts:22" />

Size of a cached byte range of a remote file.

<MemberHeading id="blockcachebytes" depth="3" name="BLOCK_CACHE_BYTES" sig="BLOCK_CACHE_BYTES" />

<MemberMeta sourceHref="/source/layer/geotiff/geotiffreader-ts/#L27" sourceLabel="GeoTIFFReader.ts:27" />

Memory taken by cached byte ranges, the default cacheSize is derived from it.

<MemberHeading id="convertedphotometrics" depth="3" name="CONVERTED_PHOTOMETRICS" sig="CONVERTED_PHOTOMETRICS" />

<MemberMeta sourceHref="/source/layer/geotiff/geotiffreader-ts/#L73" sourceLabel="GeoTIFFReader.ts:73" />

Photometric interpretations that do not store RGB in the samples: CMYK, YCbCr and CIELab. JPEG compressed imagery is usually YCbCr.

<MemberHeading id="magmargba" depth="3" name="MAGMA_RGBA" sig="MAGMA_RGBA" />

<MemberMeta sourceHref="/source/layer/geotiff/matplotlibcolorscales-ts/#L7" sourceLabel="MatplotlibColorScales.ts:7" />

Matplotlib magma and plasma by Nathaniel J. Smith and Stefan van der Walt. Source: https\://github.com/BIDS/colormap/blob/bc549477db0c12b54a5928087552ad2cf274980f/colormaps.py Released under CC0: https\://creativecommons.org/publicdomain/zero/1.0/. RGB samples are rounded to 8-bit values; the opaque alpha channel is added.

<MemberHeading id="gridminsize" depth="3" name="GRID_MIN_SIZE" sig="GRID_MIN_SIZE" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L37" sourceLabel="RasterReader.ts:37" />

Window rasters of a level, one by sample, and the valid pixels of the window if the source has a mask.

<MemberHeading id="gridmaxsize" depth="3" name="GRID_MAX_SIZE" sig="GRID_MAX_SIZE" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L47" sourceLabel="RasterReader.ts:47" />

Finest grid, reached only by tiles that span a large part of the globe.

<MemberHeading id="gridmaxerror" depth="3" name="GRID_MAX_ERROR" sig="GRID_MAX_ERROR" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L52" sourceLabel="RasterReader.ts:52" />

Allowed interpolation error between the grid nodes, in tile pixels.

<MemberHeading id="windowtolerance" depth="3" name="WINDOW_TOLERANCE" sig="WINDOW_TOLERANCE" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L64" sourceLabel="RasterReader.ts:64" />

Reading optimization in source pixels. The projected tile edge on a pixel edge lands a bit off it, so the window takes the next pixel row or column, and the next source tiles are read and decoded too. The tolerance keeps the window on the tile pixels, the heights and colors are the same without it.

<MemberHeading id="point" depth="3" name="_point" sig="_point" />

<MemberMeta sourceHref="/source/layer/geotiff/rasterreader-ts/#L70" sourceLabel="RasterReader.ts:70" />

Writes the lon/lat of the tile point to out: x goes from the west side to the east one, y from the north side to the south one, both from 0 to 1.

<MemberHeading id="wgs84a" depth="3" name="WGS84_A" sig="WGS84_A" />

<MemberMeta sourceHref="/source/layer/geotiff/utm-ts/#L7" sourceLabel="utm.ts:7" />

High precision Transverse Mercator (UTM) forward & inverse projection for WGS84 ellipsoid. Supports EPSG:32601 - EPSG:32660 (UTM North zones 1N-60N) and EPSG:32701 - EPSG:32760 (UTM South zones 1S-60S).

<MemberHeading id="noworkerpool" depth="3" name="NO_WORKER_POOL" sig="NO_WORKER_POOL" />

<MemberMeta sourceHref="/source/layer/geotiff/workerpool-ts/#L11" sourceLabel="workerPool.ts:11" />

A shared worker pool. Call release() when done. The pool is destroyed when no one uses it anymore.

<MemberHeading id="eulerpolesin" depth="3" name="EULER_POLE_SIN" sig="EULER_POLE_SIN" />

<MemberMeta sourceHref="/source/math/quat-ts/#L11" sourceLabel="Quat.ts:11" />

|sin(pitch)| above which pitch counts as vertical and the euler decomposition switches to its gimbal lock branch.

<MemberHeading id="twopi" depth="3" name="TWO_PI" sig="TWO_PI" />

<MemberMeta sourceHref="/source/math-ts/#L40" sourceLabel="math.ts:40" />

<MemberHeading id="pitwo" depth="3" name="PI_TWO" sig="PI_TWO" />

<MemberMeta sourceHref="/source/math-ts/#L42" sourceLabel="math.ts:42" />

<MemberHeading id="log2" depth="3" name="LOG2" sig="LOG2" />

<MemberMeta sourceHref="/source/math-ts/#L50" sourceLabel="math.ts:50" />

<MemberHeading id="max32" depth="3" name="MAX32" sig="MAX32" />

<MemberMeta sourceHref="/source/math-ts/#L52" sourceLabel="math.ts:52" />

<MemberHeading id="max" depth="3" name="MAX" sig="MAX" />

<MemberMeta sourceHref="/source/math-ts/#L54" sourceLabel="math.ts:54" />

<MemberHeading id="min" depth="3" name="MIN" sig="MIN" />

<MemberMeta sourceHref="/source/math-ts/#L56" sourceLabel="math.ts:56" />

<MemberHeading id="radians" depth="3" name="RADIANS" sig="RADIANS" />

<MemberMeta sourceHref="/source/math-ts/#L59" sourceLabel="math.ts:59" />

<MemberHeading id="degrees" depth="3" name="DEGREES" sig="DEGREES" />

<MemberMeta sourceHref="/source/math-ts/#L61" sourceLabel="math.ts:61" />

<MemberHeading id="degreesdouble" depth="3" name="DEGREES_DOUBLE" sig="DEGREES_DOUBLE" />

<MemberMeta sourceHref="/source/math-ts/#L64" sourceLabel="math.ts:64" />

<MemberHeading id="radianshalf" depth="3" name="RADIANS_HALF" sig="RADIANS_HALF" />

<MemberMeta sourceHref="/source/math-ts/#L66" sourceLabel="math.ts:66" />

<MemberHeading id="arcsecondstoradians" depth="3" name="ARCSECONDS_TO_RADIANS" sig="ARCSECONDS_TO_RADIANS" />

<MemberMeta sourceHref="/source/math-ts/#L69" sourceLabel="math.ts:69" />

<MemberHeading id="radianstohours" depth="3" name="RADIANS_TO_HOURS" sig="RADIANS_TO_HOURS" />

<MemberMeta sourceHref="/source/math-ts/#L71" sourceLabel="math.ts:71" />

<MemberHeading id="hourstoradians" depth="3" name="HOURS_TO_RADIANS" sig="HOURS_TO_RADIANS" />

<MemberMeta sourceHref="/source/math-ts/#L73" sourceLabel="math.ts:73" />

<MemberHeading id="hourstodegrees" depth="3" name="HOURS_TO_DEGREES" sig="HOURS_TO_DEGREES" />

<MemberMeta sourceHref="/source/math-ts/#L75" sourceLabel="math.ts:75" />

<MemberHeading id="degreestohours" depth="3" name="DEGREES_TO_HOURS" sig="DEGREES_TO_HOURS" />

<MemberMeta sourceHref="/source/math-ts/#L77" sourceLabel="math.ts:77" />

<MemberHeading id="sqrthalf" depth="3" name="SQRT_HALF" sig="SQRT_HALF" />

<MemberMeta sourceHref="/source/math-ts/#L80" sourceLabel="math.ts:80" />

<MemberHeading id="pole" depth="3" name="POLE" sig="POLE: number" />

<MemberMeta sourceHref="/source/mercator-ts/#L10" sourceLabel="mercator.ts:10" />

Mercator size.

<MemberHeading id="poledouble" depth="3" name="POLE_DOUBLE" sig="POLE_DOUBLE: number" />

<MemberMeta sourceHref="/source/mercator-ts/#L35" sourceLabel="mercator.ts:35" />

Double mercator size.

<MemberHeading id="onebypoledouble" depth="3" name="ONE_BY_POLE_DOUBLE" sig="ONE_BY_POLE_DOUBLE: number" />

<MemberMeta sourceHref="/source/mercator-ts/#L42" sourceLabel="mercator.ts:42" />

One by mercator double size.

<MemberHeading id="maxlat" depth="3" name="MAX_LAT" sig="MAX_LAT: number" />

<MemberMeta sourceHref="/source/mercator-ts/#L145" sourceLabel="mercator.ts:145" />

Max mercator latitude.

<MemberHeading id="minlat" depth="3" name="MIN_LAT" sig="MIN_LAT: number" />

<MemberMeta sourceHref="/source/mercator-ts/#L152" sourceLabel="mercator.ts:152" />

Min mercator latitude.

<MemberHeading id="metersperunit" depth="3" name="METERS_PER_UNIT" sig="METERS_PER_UNIT: Record.<string, number>" />

<MemberMeta sourceHref="/source/proj/proj-ts/#L23" sourceLabel="Proj.ts:23" />

Meters per unit lookup table.

<MemberHeading id="opside" depth="3" name="OPSIDE" sig="OPSIDE" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L21" sourceLabel="quadTree.ts:21" />

World opposite side table.

<MemberHeading id="neighbour" depth="3" name="NEIGHBOUR" sig="NEIGHBOUR" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L26" sourceLabel="quadTree.ts:26" />

First index is {N,E,S,W} and second is {NW,NE,SW,SE}

<MemberHeading id="oppart" depth="3" name="OPPART" sig="OPPART" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L37" sourceLabel="quadTree.ts:37" />

Neighbor's oposite part. For example oposite side on the east neighbor side is: \[S]\[SE] = NE

<MemberHeading id="sidecorner" depth="3" name="SIDE_CORNER" sig="SIDE_CORNER" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L48" sourceLabel="quadTree.ts:48" />

Corners of a side, first index is {N,E,S,W}, second one is the position along the side: from west to east or from north to south. Parts have the same indexes as corners.

<MemberHeading id="nopsord" depth="3" name="NOPSORD" sig="NOPSORD" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L59" sourceLabel="quadTree.ts:59" />

Neighbos's opside array order. For example NW node by E side array index is 0, SE node by S side is 1.

<MemberHeading id="cornerside" depth="3" name="CORNERSIDE" sig="CORNERSIDE" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L70" sourceLabel="quadTree.ts:70" />

The second side of a corner. First index is the side {N,E,S,W}, second is the corner {NW,NE,SW,SE}, -1 when the corner doesn't lie on the side.

<MemberHeading id="sideflip" depth="3" name="SIDEFLIP" sig="SIDEFLIP" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L82" sourceLabel="quadTree.ts:82" />

True when the position along the sides of two neighbors runs in opposite directions, both indexes are {N,E,S,W}. Tiles are not mirrored, so they go round their common side in opposite directions, and the positions run along the way on the S and W sides and against it on the N and E ones.

<MemberHeading id="rootpart" depth="3" name="ROOTPART" sig="ROOTPART" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L93" sourceLabel="quadTree.ts:93" />

The part of a root behind the part on its side, and the corner of a neighbor behind the corner on the side, as parts and corners have the same indexes. First index is the side, second is the side of the neighbor, third is the part.

<MemberHeading id="comside" depth="3" name="COMSIDE" sig="COMSIDE" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L105" sourceLabel="quadTree.ts:105" />

First index is {NW,NE,SW,SE}, another one is {N,E,S,W}

<MemberHeading id="partoffset" depth="3" name="PARTOFFSET" sig="PARTOFFSET" />

<MemberMeta sourceHref="/source/quadtree/quadtree-ts/#L116" sourceLabel="quadTree.ts:116" />

Gets segment part left to right or up to down offset against neighbor side. Where 0 - no offset 1 - half segment size offset.

<MemberHeading id="hdrformats" depth="3" name="HDR_FORMATS" sig="HDR_FORMATS" />

<MemberMeta sourceHref="/source/renderer/renderer-ts/#L41" sourceLabel="Renderer.ts:41" />

Formats of the forward and HDR render targets, see IRendererParams.hdrFormat.

<MemberHeading id="maxprojectorlayers" depth="3" name="MAX_PROJECTOR_LAYERS" sig="MAX_PROJECTOR_LAYERS" />

<MemberMeta sourceHref="/source/renderer/projectors/projectormanager-ts/#L17" sourceLabel="ProjectorManager.ts:17" />

Maximum number of depth layers allocated in manager-owned projector array texture. Defines how many projectors can be added to the manager at once.

<MemberHeading id="maxforwardprojectors" depth="3" name="MAX_FORWARD_PROJECTORS" sig="MAX_FORWARD_PROJECTORS" />

<MemberMeta sourceHref="/source/renderer/textureunits-ts/#L8" sourceLabel="textureUnits.ts:8" />

Max projectors per forward draw call, MAX\_PROJECTORS in projectors.glsl.

<MemberHeading id="maxforwardprojectorsources" depth="3" name="MAX_FORWARD_PROJECTOR_SOURCES" sig="MAX_FORWARD_PROJECTOR_SOURCES" />

<MemberMeta sourceHref="/source/renderer/textureunits-ts/#L11" sourceLabel="textureUnits.ts:11" />

Max image/video sources per forward draw call, PROJECTOR\_MAX\_SOURCES in projectors.glsl.

<MemberHeading id="defaultmaxnodes" depth="3" name="DEFAULT_MAX_NODES" sig="DEFAULT_MAX_NODES: number" />

<MemberMeta sourceHref="/source/scene/planet-ts/#L121" sourceLabel="Planet.ts:121" />

Maximum created nodes count. The more nodes count the more memory usage. When the maximum node count is exceeded, memClear() will be called.

**Default:** `400`

<MemberHeading id="raycandidates" depth="3" name="_rayCandidates" sig="_rayCandidates" />

<MemberMeta sourceHref="/source/scene/planet-ts/#L127" sourceLabel="Planet.ts:127" />

A segment the ray of Planet.getRayDistanceTerrain may hit, with the distance where the ray enters its bounding sphere.

<MemberHeading id="raytrianglemargin" depth="3" name="RAY_TRIANGLE_MARGIN" sig="RAY_TRIANGLE_MARGIN" />

<MemberMeta sourceHref="/source/segment/segmentraycast-ts/#L10" sourceLabel="segmentRaycast.ts:10" />

How far outside of a triangle, in barycentric coordinates, the ray still hits it, so that it does not slip through the edge between two triangles by rounding.

<MemberHeading id="projectorshaderparams" depth="3" name="projectorShaderParams" sig="projectorShaderParams" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L15" sourceLabel="uniforms.ts:15" />

Array sizes for projectors.glsl, filled in with stringTemplate2() by every program that includes it.

<MemberHeading id="lightingfeatureuniforms" depth="3" name="lightingFeatureUniforms" sig="lightingFeatureUniforms" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L52" sourceLabel="uniforms.ts:52" />

Uniforms of lightingFeatures.glsl; the ones of a feature switched off are inactive in that variant.

<MemberHeading id="shadowfeatureuniforms" depth="3" name="shadowFeatureUniforms" sig="shadowFeatureUniforms" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L55" sourceLabel="uniforms.ts:55" />

Uniforms of programs that receive shadows but no projectors.

<MemberHeading id="lightingfeaturedefines" depth="3" name="lightingFeatureDefines" sig="lightingFeatureDefines" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L62" sourceLabel="uniforms.ts:62" />

Switch defines of lightingFeatures.glsl. Compiled-in projector and shadow code slows the fragment stage on some GPUs even with nothing active (Mali-G57: +3.5 ms a frame for the terrain at 1920x1150), so programs that include it draw with program.variant(renderer.activeLightingFeatures).

<MemberHeading id="shadowfeaturedefines" depth="3" name="shadowFeatureDefines" sig="shadowFeatureDefines" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L69" sourceLabel="uniforms.ts:69" />

Switch defines of programs that receive shadows but no projectors.

<MemberHeading id="lightingfeatureprojectors" depth="3" name="LIGHTING_FEATURE_PROJECTORS" sig="LIGHTING_FEATURE_PROJECTORS" />

<MemberMeta sourceHref="/source/shaders/common/uniforms-ts/#L75" sourceLabel="uniforms.ts:75" />

Bits of the lighting feature switches in variant masks.

<MemberHeading id="tilestatuscachesize" depth="3" name="TILE_STATUS_CACHE_SIZE" sig="TILE_STATUS_CACHE_SIZE" />

<MemberMeta sourceHref="/source/terrain/globusterrain-ts/#L33" sourceLabel="GlobusTerrain.ts:33" />

Tiles known to be on the server or not.

<MemberHeading id="terraingridsizebyzoom" depth="3" name="TERRAIN_GRID_SIZE_BY_ZOOM" sig="TERRAIN_GRID_SIZE_BY_ZOOM" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L28" sourceLabel="terrainUtils.ts:28" />

Segment grid sizes by zoom of the elevation terrains.

<MemberHeading id="higheraround" depth="3" name="HIGHER_AROUND" sig="HIGHER_AROUND" />

<MemberMeta sourceHref="/source/terrain/terrainutils-ts/#L281" sourceLabel="terrainUtils.ts:281" />

Peak and pit pixels, and their place in the vertex grid.

<MemberHeading id="defaultwidth" depth="3" name="DEFAULT_WIDTH" sig="DEFAULT_WIDTH" />

<MemberMeta sourceHref="/source/ui/dialog-ts/#L20" sourceLabel="Dialog.ts:20" />

Preferred side of the anchor element a dialog opens on.

<MemberHeading id="dragthreshold" depth="3" name="DRAG_THRESHOLD" sig="DRAG_THRESHOLD" />

<MemberMeta sourceHref="/source/ui/dialog-ts/#L25" sourceLabel="Dialog.ts:25" />

Pixels the pointer has to move past its header press before that counts as a drag

<MemberHeading id="dockevents" depth="3" name="DOCK_EVENTS" sig="DOCK_EVENTS" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L18" sourceLabel="Dock.ts:18" />

Which third of a side a dialog was dropped on, and so where it goes.

<MemberHeading id="defaultedgethreshold" depth="3" name="DEFAULT_EDGE_THRESHOLD" sig="DEFAULT_EDGE_THRESHOLD" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L20" sourceLabel="Dock.ts:20" />

Default `edgeThreshold`: the band along a free edge where an unused side offers itself.

<MemberHeading id="defaultsize" depth="3" name="DEFAULT_SIZE" sig="DEFAULT_SIZE" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L23" sourceLabel="Dock.ts:23" />

Default `defaultSize`: what a side opens at when the dialog it takes has no size drawn yet.

<MemberHeading id="minzonesize" depth="3" name="MIN_ZONE_SIZE" sig="MIN_ZONE_SIZE" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L26" sourceLabel="Dock.ts:26" />

No side gets thinner than this, however far its seam is dragged inwards.

<MemberHeading id="minfreesize" depth="3" name="MIN_FREE_SIZE" sig="MIN_FREE_SIZE" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L29" sourceLabel="Dock.ts:29" />

What a side has to leave of the rectangle it takes from, so the sides after it still fit.

<MemberHeading id="minitemshare" depth="3" name="MIN_ITEM_SHARE" sig="MIN_ITEM_SHARE" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L32" sourceLabel="Dock.ts:32" />

The least of a side a dialog stacked in it keeps, so a seam never squeezes one out of sight.

<MemberHeading id="endband" depth="3" name="END_BAND" sig="END_BAND" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L35" sourceLabel="Dock.ts:35" />

How much of a side's length each of its end bands takes.

<MemberHeading id="splittergrab" depth="3" name="SPLITTER_GRAB" sig="SPLITTER_GRAB" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L38" sourceLabel="Dock.ts:38" />

What the pointer gets, centered on the gap between docked dialogs.

<MemberHeading id="splittergrabcoarse" depth="3" name="SPLITTER_GRAB_COARSE" sig="SPLITTER_GRAB_COARSE" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L41" sourceLabel="Dock.ts:41" />

A finger is blunter than a cursor and needs more of an edge to catch.

<MemberHeading id="normalsarray" depth="3" name="NormalsArray" sig="NormalsArray" />

<MemberMeta sourceHref="/source/utils/normalsarray-ts/#L6" sourceLabel="normalsArray.ts:6" />

The normals of the normal map: Float16Array where the browser has it, half the memory, Float32Array otherwise.

<MemberHeading id="shadowcasterrelieffactor" depth="3" name="SHADOW_CASTER_RELIEF_FACTOR" sig="SHADOW_CASTER_RELIEF_FACTOR" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L11" sourceLabel="shadowCameraFit.ts:11" />

How high above the footprint a caster may stand and still reach the shadow map. Raising it is cheap. It only moves the camera sunward.

<MemberHeading id="shadowcasterheightsteps" depth="3" name="SHADOW_CASTER_HEIGHT_STEPS" sig="SHADOW_CASTER_HEIGHT_STEPS" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L20" sourceLabel="shadowCameraFit.ts:20" />

Controls shadow camera height snapping. A value of 1 uses 128, 256, 512 m, etc., preventing small movements every frame.

<MemberHeading id="minsunelevationsin" depth="3" name="MIN_SUN_ELEVATION_SIN" sig="MIN_SUN_ELEVATION_SIN" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L26" sourceLabel="shadowCameraFit.ts:26" />

Sun elevation of about 1 degree, the lowest the caster distance toward the Sun is computed for. Under it the distance grows without bound.

<MemberHeading id="shadowreceiverdepthpadding" depth="3" name="SHADOW_RECEIVER_DEPTH_PADDING" sig="SHADOW_RECEIVER_DEPTH_PADDING" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L32" sourceLabel="shadowCameraFit.ts:32" />

Minimum far-plane margin for terrain below the fitted receivers. fit() adds the measured terrain descent to this value.

<MemberHeading id="shadoworthotexelpadding" depth="3" name="SHADOW_ORTHO_TEXEL_PADDING" sig="SHADOW_ORTHO_TEXEL_PADDING" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L38" sourceLabel="shadowCameraFit.ts:38" />

Extra border around the fitted bounds, in texels. Keeps soft-shadow samples inside the map and prevents edge artifacts.

<MemberHeading id="orthotexelquantizationsteps" depth="3" name="ORTHO_TEXEL_QUANTIZATION_STEPS" sig="ORTHO_TEXEL_QUANTIZATION_STEPS" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L45" sourceLabel="shadowCameraFit.ts:45" />

Snaps the fitted extent to four size levels per doubling. Slack delays shrinking, preventing texel-grid movement and shadow shimmer. See \_quantizeOrthoTexelSize().

<MemberHeading id="minshadoworthosize" depth="3" name="MIN_SHADOW_ORTHO_SIZE" sig="MIN_SHADOW_ORTHO_SIZE" />

<MemberMeta sourceHref="/source/utils/shadowcamerafit-ts/#L55" sourceLabel="shadowCameraFit.ts:55" />

Smallest bounds padding and far-near gap, in world units.

<MemberHeading id="defaultsrc" depth="3" name="DEFAULT_SRC" sig="DEFAULT_SRC" />

<MemberMeta sourceHref="/source/utils/tz-ts/#L14" sourceLabel="tz.ts:14" />

Zone data — a plain GeoJSON FeatureCollection:

- properties.tzid: IANA name ("Europe/Paris", "Etc/GMT+3") — what lookup returns; the bundled file also carries zone (standard offset, hours), zone\_dst and utc\_format.
- geometry: Polygon or MultiPolygon in lon/lat degrees, first ring outer, rest holes.
- non-overlapping, lon within \[-180, 180] split at the antimeridian, lat within ±89.9 (the mercator rendering limit; ±90 breaks the triangulation). Bundled res/tz/timezones.geojson: timezone-boundary-builder with oceans, dissolved by the (standard, DST) offset pair.

<MemberHeading id="maxvariantbits" depth="3" name="MAX_VARIANT_BITS" sig="MAX_VARIANT_BITS" />

<MemberMeta sourceHref="/source/webgl/shaderprogram-ts/#L17" sourceLabel="ShaderProgram.ts:17" />

Shader defines. A boolean is a switch for ShaderProgram.variant, a number or string is a constant.

**Example**

```js
defines: { USE_FOG: true, MAX_LIGHTS: 4 } // #define USE_FOG, #define MAX_LIGHTS 4
```
