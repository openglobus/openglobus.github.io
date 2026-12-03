---
title: ExtensionHost
kind: class
longname: ExtensionHost
description: Extensions of a renderer. Every renderer has its own host, so two globes on the page have independent extension states. Extensions are activated when the renderer is initialized, so its scenes, the planet too, are already there.
---

# ExtensionHost

<SourceLink href="/source/extensions/extensionhost-ts/#L114" label="ExtensionHost.ts:114" />

Extensions of a renderer. Every renderer has its own host, so two globes on the page have independent extension states. Extensions are activated when the renderer is initialized, so its scenes, the planet too, are already there.

**Example**

```js
const globe = new Globe({ target: "map", extensions: [hello] });
await globe.extensions.add(other);
// in activate(host)
host.globe?.planet.addLayer(layer);
globe.extensions.get("demo.other").exports;
await globe.extensions.remove("demo.other");
```

---

## Constructor

<Signature code="new ExtensionHost(renderer: Renderer): ExtensionHost" />

**Parameters**

- `renderer` ([Renderer](/renderer)) — Renderer.

---

## Instance Methods

<MemberHeading id="init" depth="3" name="init" sig="init()" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L136" sourceLabel="ExtensionHost.ts:136" />

<MemberHeading
  id="add"
  depth="3"
  name="add"
  sig="add(
	extension: IExtension,
	options?: IAddExtensionOptions,
): Promise.<IExtensionInfo>"
/>

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L182" sourceLabel="ExtensionHost.ts:182" />

Adds and activates extensions, the promise resolves when they are active. Adding an extension again does nothing.

**Parameters**

- `extension` (IExtension) — Extension.
- `options` (IAddExtensionOptions, optional) — strict doesn't activate an extension built for another openglobus version.

**Returns**

- `Promise.<IExtensionInfo>`

**Example**

```js
await globe.extensions.add(hello, { strict: true });
```

<MemberHeading
  id="load"
  depth="3"
  name="load"
  sig="load(
	src: string | Array.<(string|ILoadItem)>,
	options?: ILoadExtensionOptions,
): Promise.<IExtensionInfo>"
/>

<MemberMeta badges="async" sourceHref="/source/extensions/extensionhost-ts/#L220" sourceLabel="ExtensionHost.ts:220" />

Loads extension modules at runtime and adds them. Their "@openglobus/og" imports get the og of the app: the og file the app runs, or options.og when og is bundled into the app. Several modules are added together, so they are activated in the order of their requires.

**Parameters**

- `src` (string | Array.\<(string|ILoadItem)>) — Module url or urls.
- `options` (ILoadExtensionOptions, optional) — integrity of a single module, og of the app, strict as in add.

**Returns**

- `Promise.<IExtensionInfo>`

**Example**

```js
await globe.extensions.load("https://example.com/og-hello/index.js", { integrity: "sha384-..." });

import * as og from "@openglobus/og";
await globe.extensions.load([rulerUrl, { url: profileUrl, integrity: "sha384-..." }], { og });
```

<MemberHeading id="remove" depth="3" name="remove" sig="remove(id: string): Promise.<void>" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L245" sourceLabel="ExtensionHost.ts:245" />

Removes the extension, calls its deactivate.

**Parameters**

- `id` (string) — Extension id.

**Returns**

- `Promise.<void>`

<MemberHeading id="has" depth="3" name="has" sig="has(id: string): boolean" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L292" sourceLabel="ExtensionHost.ts:292" />

Returns true when the extension is active.

**Parameters**

- `id` (string) — Extension id.

**Returns**

- `boolean`

<MemberHeading id="get" depth="3" name="get" sig="get(id: string): IExtensionInfo | undefined" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L302" sourceLabel="ExtensionHost.ts:302" />

Returns the extension info, exports is what activate returned.

**Parameters**

- `id` (string) — Extension id.

**Returns**

- `IExtensionInfo | undefined`

<MemberHeading id="list" depth="3" name="list" sig="list(): Array.<IExtensionInfo>" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L311" sourceLabel="ExtensionHost.ts:311" />

Returns all added extensions.

**Returns**

- `Array.<IExtensionInfo>`

<MemberHeading id="destroy" depth="3" name="destroy" sig="destroy()" />

<MemberMeta sourceHref="/source/extensions/extensionhost-ts/#L319" sourceLabel="ExtensionHost.ts:319" />
