---
title: Material
kind: class
longname: Material
---

# Material

<SourceLink href="/source/layer/material-ts/#L13" label="Material.ts:13" />

---

## Constructor

<Signature code="new Material(segment: Segment, layer: Layer): Material" />

**Parameters**

- `segment` ([Segment](/segment))
- `layer` ([Layer](/layer))

---

## Instance Methods

<MemberHeading id="createtexture" depth="3" name="_createTexture" sig="_createTexture()" />

<MemberMeta sourceHref="/source/layer/material-ts/#L80" sourceLabel="Material.ts:80" />

The own ready texture is re-uploaded with texSubImage2D instead of creating a new one. It works while the image size stays the same, which is always true for tiles. After textureNotExists() the material is ready too, but it may hold a parent or default texture, which must not be overwritten.

## Instance Fields

<MemberHeading id="isloading" depth="3" name="isLoading" sig="isLoading: boolean" />

<MemberMeta sourceHref="/source/layer/material-ts/#L62" sourceLabel="Material.ts:62" />

Material is loading now. A loading that started before the connection was restored counts as finished, so that the data lost to the connection loss is loaded again.
