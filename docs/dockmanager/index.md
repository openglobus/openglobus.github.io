---
title: DockManager
kind: class
longname: DockManager
description: Docks dialogs to the sides of a host element. Sides claim bands in first-use order, while dialogs on the same side stack and share its length. Draggable edges render in a separate layer, keeping panels flush and preventing clipped seams or thickness-related layout adjustments.
---

# DockManager

<SourceLink href="/source/ui/dock-ts/#L126" label="Dock.ts:126" />

Docks dialogs to the sides of a host element. Sides claim bands in first-use order, while dialogs on the same side stack and share its length.

Draggable edges render in a separate layer, keeping panels flush and preventing clipped seams or thickness-related layout adjustments.

---

## Constructor

<Signature code="new DockManager(params): DockManager" />

---

## Instance Methods

<MemberHeading id="register" depth="3" name="_register" sig="_register()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L222" sourceLabel="Dock.ts:222" />

Puts the dialog under the manager's watch, which is all that being known to it means: where it ends up is left to whoever asked - `attach` reads the dialog's own `dock` option, `dock` is told a side outright, and either of them can be the first here.

<MemberHeading id="getratio" depth="3" name="getRatio" sig="getRatio(dialog: Dialog): number | null" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L319" sourceLabel="Dock.ts:319" />

Returns the dialog's share of its side.

**Parameters**

- `dialog` ([Dialog](/dialog)) — Docked dialog.

**Returns**

- `number | null`

<MemberHeading id="setratio" depth="3" name="setRatio" sig="setRatio(dialog: Dialog, ratio: number)" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L335" sourceLabel="Dock.ts:335" />

Sets the dialog's share of its side, the others split the rest.

**Parameters**

- `dialog` ([Dialog](/dialog)) — Docked dialog.
- `ratio` (number) — Share from 0 to 1.

<MemberHeading id="getsidesize" depth="3" name="getSideSize" sig="getSideSize(side: DockSide): number" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L357" sourceLabel="Dock.ts:357" />

Returns the side thickness.

**Parameters**

- `side` (DockSide) — Dock side.

**Returns**

- `number`

<MemberHeading id="setsidesize" depth="3" name="setSideSize" sig="setSideSize(side: DockSide, px: number)" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L367" sourceLabel="Dock.ts:367" />

Sets the side thickness.

**Parameters**

- `side` (DockSide) — Dock side.
- `px` (number) — Size in pixels.

<MemberHeading id="layout" depth="3" name="layout" sig="layout()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L370" sourceLabel="Dock.ts:370" />

Recomputes every side from the host rectangle, taking a band off it in dock order.

<MemberHeading id="docksize" depth="3" name="_dockSize" sig="_dockSize()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L431" sourceLabel="Dock.ts:431" />

What a side opens at for this dialog: its width standing on end, or its height.

<MemberHeading id="band" depth="3" name="_band" sig="_band()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L447" sourceLabel="Dock.ts:447" />

The band a side takes off a rectangle, and what the sides after it will see.

<MemberHeading id="slot" depth="3" name="_slot" sig="_slot()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L502" sourceLabel="Dock.ts:502" />

Returns a newcomer's stack share: the existing average, normalized to 1 / (count + 1).

<MemberHeading id="opendocked" depth="3" name="_openDocked" sig="_openDocked()" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L545" sourceLabel="Dock.ts:545" />

A dialog can ask to open docked, and it takes its side as soon as it turns up - a dialog created hidden would otherwise let a later one claim the corner first. A side with nothing shown in it costs no room until something is.

## Instance Fields

<MemberHeading id="freerect" depth="3" name="freeRect" sig="freeRect" />

<MemberMeta sourceHref="/source/ui/dock-ts/#L222" sourceLabel="Dock.ts:222" />

The rectangle no side has taken, in host coordinates.
