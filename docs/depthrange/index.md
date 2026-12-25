---
title: DepthRange
kind: class
longname: DepthRange
description: Nearest and farthest view depth, along the camera forward, of the drawn geometry in each screen tile. Read while the renderer &quot;depthrange&quot; event has handlers, or in the frames where requestRead() is called. The depths of a frame come a few frames later.
---

# DepthRange

<SourceLink href="/source/renderer/depthrange/depthrange-ts/#L36" label="DepthRange.ts:36" />

Nearest and farthest view depth, along the camera forward, of the drawn geometry in each screen tile. Read while the renderer "depthrange" event has handlers, or in the frames where requestRead() is called. The depths of a frame come a few frames later.

**Example**

```js
renderer.events.on("depthrange", (depthRange) => {
    let range = [0, 0];
    if (depthRange.getRange(range)) {
        console.log("nearest", range[0], "farthest", range[1]);
    }
});
```

---

## Constructor

<Signature code="new DepthRange(renderer): DepthRange" />

---

## Instance Methods

<MemberHeading id="requestread" depth="3" name="requestRead" sig="requestRead()" />

<MemberMeta sourceHref="/source/renderer/depthrange/depthrange-ts/#L90" sourceLabel="DepthRange.ts:90" />

Reads the depths of the current frame, even if nobody listens to the "depthrange" event.

<MemberHeading id="getrange" depth="3" name="getRange" sig="getRange(out: Array.<number>)" />

<MemberMeta sourceHref="/source/renderer/depthrange/depthrange-ts/#L113" sourceLabel="DepthRange.ts:113" />

Nearest and farthest view depth of the whole screen. False when nothing is drawn or no frame was read yet.

**Parameters**

- `out` (Array.\<number>) — Receives \[nearest, farthest].

<MemberHeading id="read" depth="3" name="_read" sig="_read()" />

<MemberMeta sourceHref="/source/renderer/depthrange/depthrange-ts/#L133" sourceLabel="DepthRange.ts:133" />

Folds the depth buffer down to the screen tiles and reads them back.
