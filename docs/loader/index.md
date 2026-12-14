---
title: Loader
kind: class
longname: Loader
description: "Queued data loader. A request failed with no server answer is held until the network monitor tells whether the connection is lost: then it gets the &quot;offline&quot; status, otherwise it is retried once."
---

# Loader

<SourceLink href="/source/utils/loader-ts/#L72" label="Loader.ts:72" />

Queued data loader. A request failed with no server answer is held until the network monitor tells whether the connection is lost: then it gets the "offline" status, otherwise it is retried once.

---

## Constructor

<Signature code="new Loader(maxRequests?: number, timeout?: number): Loader" />

**Parameters**

- `maxRequests` (number, optional, default: 24) — Maximum number of simultaneous requests.
- `timeout` (number, optional, default: 30000) — Request timeout in milliseconds, 0 or Infinity disables it. A request with its own options.signal has no timeout, its abort gives the "abort" status.

---

## Instance Methods

<MemberHeading id="request" depth="3" name="_request" sig="_request()" />

<MemberMeta badges="protected" sourceHref="/source/utils/loader-ts/#L171" sourceLabel="Loader.ts:171" />

Makes the request. The "network" status means there was no server answer: fetch or body reading failed, or the request timed out.

<MemberHeading id="isstale" depth="3" name="_isStale" sig="_isStale()" />

<MemberMeta badges="protected" sourceHref="/source/utils/loader-ts/#L279" sourceLabel="Loader.ts:279" />

True for a request aborted while it was loading: it does not count for the new requests of the sender.

<MemberHeading id="hold" depth="3" name="_hold" sig="_hold()" />

<MemberMeta badges="protected" sourceHref="/source/utils/loader-ts/#L341" sourceLabel="Loader.ts:341" />

Holds a request failed with no server answer until the network monitor tells whether the connection is lost.

## Instance Fields

<MemberHeading id="isfree" depth="3" name="isFree" sig="isFree" />

<MemberMeta sourceHref="/source/utils/loader-ts/#L416" sourceLabel="Loader.ts:416" />

Returns true when there is nothing being loaded and nothing left in the queue.

**Returns**

- `boolean`
