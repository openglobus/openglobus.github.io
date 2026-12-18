---
title: Checkbox
kind: class
longname: Checkbox
description: Checkbox with an optional mixed state. A click on a mixed checkbox always makes it checked. Setting checked clears the mixed state, setting indeterminate leaves checked as it is and fires no change . setChecked(v, true) is how a program shows a state without it reading as a user's click.
---

# Checkbox

<SourceLink href="/source/ui/checkbox-ts/#L42" label="Checkbox.ts:42" />

Checkbox with an optional mixed state.

A click on a mixed checkbox always makes it checked. Setting `checked` clears the mixed state, setting `indeterminate` leaves `checked` as it is and fires no `change`. `setChecked(v, true)` is how a program shows a state without it reading as a user's click.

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

## Instance Methods

<MemberHeading id="setchecked" depth="3" name="setChecked" sig="setChecked(isChecked: boolean, silent?: boolean)" />

<MemberMeta sourceHref="/source/ui/checkbox-ts/#L127" sourceLabel="Checkbox.ts:127" />

Sets the checked state and clears the mixed state. Fires `change` only when the value changes.

**Parameters**

- `isChecked` (boolean) — Checked state.
- `silent` (boolean, optional, default: false) — Do not fire "change".

## Instance Fields

<MemberHeading id="checked" depth="3" name="checked" sig="checked" />

<MemberMeta sourceHref="/source/ui/checkbox-ts/#L114" sourceLabel="Checkbox.ts:114" />

Checked state. Setting it clears the mixed state, also when the value stays the same.

<MemberHeading id="indeterminate" depth="3" name="indeterminate" sig="indeterminate" />

<MemberMeta sourceHref="/source/ui/checkbox-ts/#L143" sourceLabel="Checkbox.ts:143" />

Mixed state. Setting it fires no `change` and does not touch `checked`.
