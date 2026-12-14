---
title: NetworkMonitor
kind: class
longname: NetworkMonitor
description: "Watches the internet connection, so that tiles and terrain that failed to load without the connection are loaded again when it is back. Reporting: the loaders call reportNetworkError() when a request fails with no answer from the server. It resolves true if the connection is lost, false otherwise. Check: the monitor pings heartbeatUrl. If the ping fails, the connection is lost, and the ping repeats with a growing delay until it succeeds. Session: the session number increments every time the connection is restored. Events: connectionlost - the connection is lost. connectionrestored - the connection is back, the handler gets the new session number."
---

# NetworkMonitor

<SourceLink href="/source/utils/networkmonitor-ts/#L63" label="NetworkMonitor.ts:63" />

Watches the internet connection, so that tiles and terrain that failed to load without the connection are loaded again when it is back.

Reporting: the loaders call reportNetworkError() when a request fails with no answer from the server. It resolves true if the connection is lost, false otherwise.

Check: the monitor pings heartbeatUrl. If the ping fails, the connection is lost, and the ping repeats with a growing delay until it succeeds.

Session: the session number increments every time the connection is restored.

Events:

- connectionlost - the connection is lost.
- connectionrestored - the connection is back, the handler gets the new session number.

---

## Constructor

<Signature
  code="new NetworkMonitor(
	options?: INetworkMonitorParams,
): NetworkMonitor"
/>

**Parameters**

- `options` (INetworkMonitorParams, optional) — Monitor options:
  - `options.heartbeatUrl` (string, optional, default: "\\"https\://openglobus.org\\"") — URL pinged to check the connection. Any HTTP response means the network is alive.
  - `options.minDelay` (number, optional, default: 1000) — Heartbeat delay after the connection is lost, in milliseconds; doubles after every failed ping.
  - `options.maxDelay` (number, optional, default: 30000) — Heartbeat delay ceiling in milliseconds.
  - `options.timeout` (number, optional, default: 10000) — Heartbeat request timeout in milliseconds.
  - `options.log` (boolean, optional, default: true) — Logs connection loss, heartbeat attempts and connection restore to the console.
  - `options.enabled` (boolean, optional, default: true) — When disabled, every network error counts as no connection loss: the loaders retry the request once and then treat the data as missing, no pings are made. The monitor returned by NetworkMonitor.getDefault() is shared by all the planets, so disabling it affects all of them.

---

## Instance Methods

<MemberHeading id="reportnetworkerror" depth="3" name="reportNetworkError" sig="reportNetworkError(): Promise.<boolean>" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L199" sourceLabel="NetworkMonitor.ts:199" />

Reports that a request failed without a server answer (fetch rejected or timed out). Aborts made by the application itself must not be reported.

**Returns**

- `Promise.<boolean>`

<MemberHeading id="checknow" depth="3" name="checkNow" sig="checkNow()" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L231" sourceLabel="NetworkMonitor.ts:231" />

Pings the heartbeat URL right away if the connection is lost.

<MemberHeading id="destroy" depth="3" name="destroy" sig="destroy()" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L248" sourceLabel="NetworkMonitor.ts:248" />

Stops the heartbeat and removes the browser listeners.

## Static Methods

<MemberHeading id="getdefault" depth="3" name="getDefault" sig="getDefault(): NetworkMonitor" />

<MemberMeta badges="static" sourceHref="/source/utils/networkmonitor-ts/#L75" sourceLabel="NetworkMonitor.ts:75" />

The monitor shared by all the loaders, planets and globes, created on first call. Its options can be changed through its public properties, e.g. NetworkMonitor.getDefault().enabled = false.

**Returns**

- [`NetworkMonitor`](/networkmonitor)

## Instance Fields

<MemberHeading id="isonline" depth="3" name="isOnline" sig="isOnline: boolean" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L145" sourceLabel="NetworkMonitor.ts:145" />

False while the connection is lost.

<MemberHeading id="session" depth="3" name="session" sig="session: number" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L154" sourceLabel="NetworkMonitor.ts:154" />

Session number. Increments every time the connection is restored.

<MemberHeading id="enabled" depth="3" name="enabled" sig="enabled: boolean" />

<MemberMeta sourceHref="/source/utils/networkmonitor-ts/#L164" sourceLabel="NetworkMonitor.ts:164" />

Connection loss handling switch. Disabling it while the connection is lost increments the session, so that the data waiting for the connection is loaded again.

## Events

<MemberHeading id="connectionlost" depth="3" name="connectionlost" sig="connectionlost" />

<MemberMeta badges="event" sourceHref="/source/utils/networkmonitor-ts/#L24" sourceLabel="NetworkMonitor.ts:24" />

Triggered when the connection is lost.

<MemberHeading id="connectionrestored" depth="3" name="connectionrestored" sig="connectionrestored" />

<MemberMeta badges="event" sourceHref="/source/utils/networkmonitor-ts/#L30" sourceLabel="NetworkMonitor.ts:30" />

Triggered when the connection is back. The handler gets the new session number.
