---
title: ExtensionRecord
kind: class
longname: ExtensionRecord
description: Extension module in a {@link ExtensionHost.load} list.
---

# ExtensionRecord

<SourceLink href="/source/extensions/extensionhost-ts/#L46" label="ExtensionHost.ts:46" />

Extension module in a `ExtensionHost.load` list.

**Properties**

- `url` (string) — Module url.
- `integrity` (string, optional) — Hash of the module file, load fails if the file was changed on the server. See `ILoadOptions`.

---

## Constructor

<Signature code="new ExtensionRecord(extension, strict, auto): ExtensionRecord" />
