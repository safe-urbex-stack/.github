# Thesis

Everything newly created here is, in fact, part of my bachelor's degree.

See [documentation](https://github.com/varful-stack/.github).

## Goals

- **Existing problem:** people exploring caves, abandoned sites, and remote trails lose contact exactly where an accident is most likely and help is furthest away.
- **Original solution:** a safety app that keeps a group reachable and accounted for with no cell signal and no Wi-Fi, over a phone-to-phone mesh.

## Overall goal

Safe Urbex prevents danger in unstable, off-grid environments. The core idea: phones talk directly to each other over a local mesh, detect when something goes wrong, and carry the alert out to the network as soon as any device regains a connection. A central server handles only identity, key exchange, and sync, and never reads user data.

How I imagined solving it:

- **Phone-only mesh:** BLE as the always-on safety backbone, Wi-Fi Direct / Aware on demand for calls and media.
- **Trip session:** an explicit user-started session that keeps safety work running in the background for hours, within what mobile operating systems allow.
- **Store-and-forward relay:** alerts hop peer-to-peer and cache on nearby phones until one reaches signal and syncs to the server.
- **Reusable engine:** a Flutter package holding the whole mobile engine, consumed by a thin app, so self-hosting clients integrate it through a simple API.

## Features with the most engineering work

- **BLE mesh relay:** multi-hop store-and-forward with dedup, loop avoidance, TTL, and retries.
- **Offline sync:** partial writes and conflict resolution between local storage and the server.
- **Trip-session background runtime:** Android foreground service and iOS location background mode under OS restrictions.
- **Incident detection:** fall and no-motion detection with a cancel countdown before escalation.
- **Escalation engine:** connectivity-timeout triggers that email emergency contacts, then authorities.
- **End-to-end encryption:** server-brokered key exchange where the server never holds the keys.
- **Delivery acknowledgement:** sender-side confirmation that a relayed alert actually got through.

## Keywords

`off-grid` `mesh networking` `BLE` `Wi-Fi Direct` `peer-to-peer` `WebRTC` `offline-first` `store-and-forward` `end-to-end encryption` `incident detection` `Flutter` `self-hosting` `distributed systems` `safety`
