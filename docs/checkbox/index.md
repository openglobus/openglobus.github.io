---
title: Checkbox
kind: class
longname: Checkbox
description: Checkbox with an optional mixed state. A click on a mixed checkbox always makes it checked. Setting checked clears the mixed state, setting indeterminate leaves checked as it is and fires no change .
---

# Checkbox

<SourceLink href="/source/ui/checkbox-ts/#L41" label="Checkbox.ts:41" />

Checkbox with an optional mixed state.

A click on a mixed checkbox always makes it checked. Setting `checked` clears the mixed state, setting `indeterminate` leaves `checked` as it is and fires no `change`.

**Example**

```js
const all = new ui.Checkbox({ label: "All layers", indeterminate: true });
all.events.on("change", (checked) => layers.forEach((layer) => layer.setVisibility(checked)));
all.appendTo(dialog.container);
```

---

## Constructor

<Signature code="new Checkbox(options?: ICheckboxParams): Checkbox" />

**Parameters**

- `options` (ICheckboxParams, optional)
  - `options.label` (string, optional) — Label text.
  - `options.checked` (boolean, optional, default: false) — Checked state.
  - `options.disabled` (boolean, optional, default: false) — Disabled state.
  - `options.indeterminate` (boolean, optional, default: false) — Mixed state, for a group where only some items are on.

---

## Instance Fields

<MemberHeading id="checked" depth="3" name="checked" sig="checked" />

<MemberMeta sourceHref="/source/ui/checkbox-ts/#L113" sourceLabel="Checkbox.ts:113" />

Checked state. Setting it clears the mixed state, also when the value stays the same.

<MemberHeading id="indeterminate" depth="3" name="indeterminate" sig="indeterminate" />

<MemberMeta sourceHref="/source/ui/checkbox-ts/#L131" sourceLabel="Checkbox.ts:131" />

Mixed state. Setting it fires no `change` and does not touch `checked`.
