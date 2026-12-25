---
title: CubeQuadTreeStrategy
kind: class
longname: CubeQuadTreeStrategy
description: "Quad trees on the six faces of a cube inflated to the ellipsoid: the tiles are close to squares all over the planet and there are no poles in the tree."
---

# CubeQuadTreeStrategy

**Extends:&#x20;**`QuadTreeStrategy`

<SourceLink href="/source/quadtree/cube/cubequadtreestrategy-ts/#L22" label="CubeQuadTreeStrategy.ts:22" />

Quad trees on the six faces of a cube inflated to the ellipsoid: the tiles are close to squares all over the planet and there are no poles in the tree.

---

## Constructor

<Signature code="new CubeQuadTreeStrategy(params): CubeQuadTreeStrategy" />

---

## Instance Methods

<MemberHeading id="clearlayermaterial" depth="3" name="clearLayerMaterial" sig="clearLayerMaterial(layer, keepRendered)" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L265" sourceLabel="QuadTreeStrategy.ts:265" />

_Inherited from `QuadTreeStrategy#clearLayerMaterial`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#clearLayerMaterial`

clears layer material from the quad tree list.

**Parameters**

- `layer`
- `keepRendered` (default: false) — if true, keeps materials that are currently rendered.

<MemberHeading id="getviewcamerarenderednodes" depth="3" name="getViewCameraRenderedNodes" sig="getViewCameraRenderedNodes(slot: number, frustumIndex?: number)" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L375" sourceLabel="QuadTreeStrategy.ts:375" />

_Inherited from `QuadTreeStrategy#getViewCameraRenderedNodes`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#getViewCameraRenderedNodes`

Nodes of a renderer depth camera: where it sees the main camera nodes it gets the same ones, elsewhere nodes chosen with the main camera LOD.

**Parameters**

- `slot` (number) — Depth camera index in the renderer depth camera handler.
- `frustumIndex` (number, optional, default: 0) — Depth camera frustum index.

<MemberHeading id="getviewcameraopenfrustums" depth="3" name="_getViewCameraOpenFrustums" sig="_getViewCameraOpenFrustums()" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L404" sourceLabel="QuadTreeStrategy.ts:404" />

_Inherited from `QuadTreeStrategy#_getViewCameraOpenFrustums`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_getViewCameraOpenFrustums`

Mask of the view camera frustums whose node lists are not full yet.

<MemberHeading id="isunderviewshadowmergednode" depth="3" name="_isUnderViewShadowMergedNode" sig="_isUnderViewShadowMergedNode()" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L346" sourceLabel="QuadTreeStrategy.ts:346" />

_Inherited from `QuadTreeStrategy#_isUnderViewShadowMergedNode`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_isUnderViewShadowMergedNode`

Whether the view camera has taken the node, or one above it, as fine enough for its shadow map.

<MemberHeading id="addviewshadowmergednode" depth="3" name="_addViewShadowMergedNode" sig="_addViewShadowMergedNode()" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L358" sourceLabel="QuadTreeStrategy.ts:358" />

_Inherited from `QuadTreeStrategy#_addViewShadowMergedNode`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_addViewShadowMergedNode`

Takes a node in place of the ones under it.

<MemberHeading id="collectviewcamerasrendernodes" depth="3" name="_collectViewCamerasRenderNodes" sig="_collectViewCamerasRenderNodes()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L451" sourceLabel="QuadTreeStrategy.ts:451" />

_Inherited from `QuadTreeStrategy#_collectViewCamerasRenderNodes`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_collectViewCamerasRenderNodes`

Collects nodes for the depth cameras, after the main camera nodes are collected. Takes the nodes the main camera has not rendered, then its opaque ones. Shadow maps replace small nodes with a bigger one when its detail is enough.

<MemberHeading id="collectrendernodes" depth="3" name="collectRenderNodes" sig="collectRenderNodes()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L581" sourceLabel="QuadTreeStrategy.ts:581" />

_Inherited from `QuadTreeStrategy#collectRenderNodes`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#collectRenderNodes`

Collects visible quad nodes.

<MemberHeading id="addopaquenode" depth="3" name="_addOpaqueNode" sig="_addOpaqueNode()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L662" sourceLabel="QuadTreeStrategy.ts:662" />

_Inherited from `QuadTreeStrategy#_addOpaqueNode`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_addOpaqueNode`

Takes the node into the opaque nodes of the frame, the neighbors are searched among them. A parent fading under its children comes here from each of them, it is taken once.

<MemberHeading id="equalizeopaquenodes" depth="3" name="_equalizeOpaqueNodes" sig="_equalizeOpaqueNodes()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L705" sourceLabel="QuadTreeStrategy.ts:705" />

_Inherited from `QuadTreeStrategy#_equalizeOpaqueNodes`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_equalizeOpaqueNodes`

Joins the edges of the opaque nodes with their neighbors, once a frame and before any pass, so that the depth cameras and the screen draw the same surface.

<MemberHeading id="updatehorizondist" depth="3" name="_updateHorizonDist" sig="_updateHorizonDist()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L748" sourceLabel="QuadTreeStrategy.ts:748" />

_Inherited from `QuadTreeStrategy#_updateHorizonDist`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_updateHorizonDist`

Calculates the distance from the camera to the horizon of the highest terrain point: a point farther than it is under the horizon. Used in renderTree to skip rendering of segments that are under the horizon.

<MemberHeading id="collectviewrendernodes" depth="3" name="_collectViewRenderNodes" sig="_collectViewRenderNodes()" />

<MemberMeta badges="protected" sourceHref="/source/quadtree/quadtreestrategy-ts/#L776" sourceLabel="QuadTreeStrategy.ts:776" />

_Inherited from `QuadTreeStrategy#_collectViewRenderNodes`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#_collectViewRenderNodes`

The tree traversal of a view camera, it runs after the main camera one.

<MemberHeading id="clear" depth="3" name="clear" sig="clear(keepViewCameraBranches?: boolean)" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L806" sourceLabel="QuadTreeStrategy.ts:806" />

_Inherited from `QuadTreeStrategy#clear`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#clear`

Destroys the branches the main camera does not render.

**Parameters**

- `keepViewCameraBranches` (boolean, optional, default: false) — Keeps the branches leading to the nodes the depth cameras render now. They are under the nodes the main camera has not gone into, and would be made and loaded again.

<MemberHeading id="getnodebylonlat" depth="3" name="getNodeByLonLat" sig="getNodeByLonLat(lonLat: LonLat, zoom?: number): Node | null" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L823" sourceLabel="QuadTreeStrategy.ts:823" />

_Inherited from `QuadTreeStrategy#getNodeByLonLat`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#getNodeByLonLat`

Returns the most detailed node made under the point, not deeper than the zoom.

**Parameters**

- `lonLat` ([LonLat](/lonlat)) — Point.
- `zoom` (number, optional) — Maximal node zoom.

**Returns**

- [`Node`](/node)` | null`

## Instance Fields

<MemberHeading id="renderready" depth="3" name="renderReady" sig="renderReady" />

<MemberMeta sourceHref="/source/quadtree/quadtreestrategy-ts/#L293" sourceLabel="QuadTreeStrategy.ts:293" />

_Inherited from `QuadTreeStrategy#renderReady`_

**Overrides:&#x20;**`CubeQuadTreeStrategy#renderReady`

Returns true when every rendered segment has got its materials applied and the completion has already been announced.

**Returns**

- `boolean`
