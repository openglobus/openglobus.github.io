---
title: Node
kind: class
longname: Node
description: Quad tree planet segment node.
---

# Node

<SourceLink href="/source/quadtree/node-ts/#L92" label="Node.ts:92" />

Quad tree planet segment node.

---

## Constructor

<Signature
  code="new Node(
	segmentPrototype: Segment,
	quadTreeStrategy: QuadTreeStrategy,
	partId: number,
	parent: Node,
	id: number,
	tileZoom: number,
	extent: Extent,
): Node"
/>

**Parameters**

- `segmentPrototype` ([Segment](/segment)) — Planet segment node constructor.
- `quadTreeStrategy` (QuadTreeStrategy) — Quad tree strategy handler.
- `partId` (number) — NorthEast, SouthWest etc.
- `parent` ([Node](/node)) — Parent of this node.
- `id` (number) — Tree node identifier (id \* 4 + 1);
- `tileZoom` (number) — Deep index of the quad tree.
- `extent` ([Extent](/extent)) — Segment extent.

---

## Instance Methods

<MemberHeading id="getequalneighbor" depth="3" name="getEqualNeighbor" sig="getEqualNeighbor(side: number): Node" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L250" sourceLabel="Node.ts:250" />

Returns the same deep existent neighbour node.

**Parameters**

- `side` (number) — Neighbour side index e.g. og.quadTree.N, og.quadTree.W etc.

**Returns**

- [`Node`](/node)

<MemberHeading id="getfrustummask" depth="3" name="getFrustumMask" sig="getFrustumMask(cam: Camera): number" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L425" sourceLabel="Node.ts:425" />

Bit mask of the camera frustums the node is in, the same test renderTree makes.

**Parameters**

- `cam` ([Camera](/camera)) — Camera.

**Returns**

- `number`

<MemberHeading id="renderviewcameratree" depth="3" name="renderViewCameraTree" sig="renderViewCameraTree()" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L447" sourceLabel="Node.ts:447" />

Collects nodes for a depth camera, after the main camera traversal. Does not change the node state. mainState - follow the main camera nodes, otherwise choose by its LOD. merge - a shadow map: stop at nodes as detailed as its texels, with a LOD that ignores the main camera slope.

<MemberHeading id="isrenderedorfading" depth="3" name="isRenderedOrFading" sig="isRenderedOrFading(): boolean" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L623" sourceLabel="Node.ts:623" />

Returns true if the node is rendered, or fades in or out after a level of detail change.

**Returns**

- `boolean`

<MemberHeading id="isinfadingtransition" depth="3" name="isInFadingTransition" sig="isInFadingTransition(): boolean" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L633" sourceLabel="Node.ts:633" />

Returns true if the node is drawn this frame as a fading node of a level of detail change: a parent fading out after zooming in, or a child fading out after zooming out.

**Returns**

- `boolean`

<MemberHeading id="addtorender" depth="3" name="addToRender" sig="addToRender()" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L724" sourceLabel="Node.ts:724" />

Picking up current node to render processing.

<MemberHeading id="getrenderednodesneighbors" depth="3" name="getRenderedNodesNeighbors" sig="getRenderedNodesNeighbors(frame: number)" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L802" sourceLabel="Node.ts:802" />

Links the node with its neighbors of the same or lower zoom among the nodes marked with the frame. The deeper ones find this node themselves, as both sides of a pair are set by applyNeighbor.

**Parameters**

- `frame` (number) — Neighbor search counter of the strategy.

<MemberHeading id="linksideneighbors" depth="3" name="_linkSideNeighbors" sig="_linkSideNeighbors()" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L812" sourceLabel="Node.ts:812" />

Climbs to the node that holds both this node and the tile next to it, or to the neighbor tree when the side lies on the edge of the tree, and goes down to the tile by the mirrored path.

<MemberHeading id="cleartree" depth="3" name="clearTree" sig="clearTree(keepViewCameraBranches?: boolean)" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L1137" sourceLabel="Node.ts:1137" />

Destroys the branches the main camera does not render.

**Parameters**

- `keepViewCameraBranches` (boolean, optional, default: false) — Keeps the branches the last view camera collection has gone through, they lead to the nodes the depth cameras render.

<MemberHeading
  id="getcornerneighbor"
  depth="3"
  name="getCornerNeighbor"
  sig="getCornerNeighbor(
	side: number,
	corner: number,
): Node | null | undefined"
/>

<MemberMeta sourceHref="/source/quadtree/node-ts/#L1199" sourceLabel="Node.ts:1199" />

Returns the neighbor behind the side that has a corner in the same point as the corner of this node.

**Parameters**

- `side` (number) — The side that the corner belongs to.
- `corner` (number) — Corner index, NW, NE, SW or SE.

**Returns**

- [`Node`](/node)` | null | undefined`

<MemberHeading id="getneighborcorner" depth="3" name="getNeighborCorner" sig="getNeighborCorner(side: number, corner: number): number" />

<MemberMeta sourceHref="/source/quadtree/node-ts/#L1234" sourceLabel="Node.ts:1234" />

Returns the corner of the neighbors behind the side that lies in the same point as the corner of this node.

**Parameters**

- `side` (number) — The side that the corner belongs to.
- `corner` (number) — Corner index, NW, NE, SW or SE.

**Returns**

- `number`
