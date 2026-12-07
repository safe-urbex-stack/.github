# Safe Urbex

See https://www.youtube.com/watch?v=Oz61dZ6XT1k.

## Introduction

Safe Urbex keeps a group reachable and accounted for when there is no cell signal and no Wi-Fi. People who explore abandoned sites, caves, and remote trails lose contact exactly where an accident is most likely and help is furthest away. The app closes that gap: phones talk directly to each other over a local mesh, detect when something goes wrong, and carry the alert out to the network as soon as any device regains a connection.

Main goals:

- **Danger prevention:** keep an unstable-environment group safe when infrastructure fails, by:
  - using mesh communication when infrastructure is unavailable
  - sharing location with peers in the background, and with the server only when the user opts in
  - detecting incidents and falls, and raising SOS and emergency-contact alerts
  - relaying alerts peer-to-peer until one device reaches cell signal and syncs them to the server
  - escalating automatically to the emergency list, then to authorities, when a device stays out of contact with the server past a set time
  - warning others about hazards: weather changes, animals, unstable trails, terrain, and medical incidents
- **Easy integration:** plug into other systems that have users (e.g. Django server).

### Responsibility

Our users are not babies and totally responsible for themselves. No central server decrypts their conversations for 112 support.

Rules:

- **Permission first:** don't go if not allowed.
- **No harm:** don't harm or cause others bad times.
- **Leave untouched:** don't take, change, or put anything where you go.
- **Share your plan:** tell someone your route and return time before you leave.
- **Stay current:** keep your emergency contacts and medical info up to date.
- **Carry gear:** bring your own safety gear; the app is a backup, not a rescue service.
- **Relay fairly:** peers may relay your messages, so relay theirs in turn.

Automatic escalation to authorities is a feature the user controls. It is configurable and on by default; the user can change its thresholds or turn it off. The app is a safety aid, not a guaranteed rescue service, and users accept responsibility for their own decisions. Strong terms and conditions protect us: the user is required to send back a correct acknowledgement, and failing to do so puts the legal responsibility on them.

Our features are compatible with both transmission models:

- internet
- bluetooth

We sync local data with the remote server whenever possible, using all the available techniques like partial writes.

### Maps

The goals of the application don't include to build, store, or maintain maps. Existing (better) resources already exist:

- https://maps.google.com/
- https://varful.ro/harta/
- https://urbexology.com/

Instead of building our own map, we build dedicated integrations for all these map providers, preventing solution (re-)duplication.

Services like:

- GPS
- phone IMU sensors (accelerometer, gyro, magnetometer, barometer for elevation)

are still used but with other purposes (e.g. estimate movement with no external reference).

### Hosting

The architecture mixes peer-to-peer and client-server, in the style of WebRTC: peers exchange messages, audio, and video directly, while a central server handles the few things peers cannot do for themselves.

The server is needed for:

- **Identity and auth:** verifies who each user is and issues trust credentials.
- **Key exchange:** brokers trust for end-to-end encryption, never holding the keys.
- **Discovery:** helps peers find each other and connect before dropping to local mesh.
- **Sync point:** forwards queued locations, alerts, and messages when a peer reconnects.

Everything else runs peer-to-peer. The server is a trust and relay point, not a place that reads user data.

Clients can either:

- self-host the central server
  - and integrate it with their own users or identity providers
  - we host our own instance; clients may configure and run their own
  - mobile is split in two layers: a Flutter package holding the whole mobile engine, and a thin app implementing that package
  - self-hosting clients download our Flutter package and use it in their own apps through a simple API
- use the instance we provide
  - for users who want something simple with no setup

More capabilities can be added over time, since this is a fully open-source solution that is easy to integrate with other systems, such as Django servers.

### Trip session

Background work runs inside an explicit trip session the user starts before leaving. The session is what lets the app keep working for hours while backgrounded, and it matches what mobile operating systems sanction for navigation and fitness apps.

- **User-started:** the user opens a session for a trip; all background safety work runs for its duration.
- **Android:** a foreground service with an ongoing notification keeps the app alive.
- **iOS:** the location background mode keeps the app alive.
- **No continuous scanning:** Bluetooth discovery runs only while pairing devices, not in the background; after pairing, the session exchanges small data with known peers.
- **Ends explicitly:** the user ends the session on return, which also triggers a final sync.

### Transport

The safety mesh runs on BLE as its always-on backbone. Wi-Fi Direct / Aware spins up on demand for audio, video, and media, then tears down.

| Dimension                     | BLE             | Bluetooth Classic | Wi-Fi Direct / Aware |
| ----------------------------- | --------------- | ----------------- | -------------------- |
| Throughput                    | Low             | Medium            | High                 |
| Range                         | ~10–30 m        | ~10–30 m          | ~50–100 m            |
| Power draw                    | Very low        | Medium            | High                 |
| Media (audio/video)           | No              | Limited           | Yes                  |
| Small data (location, alerts) | Ideal           | Workable          | Overkill             |
| Topology                      | Meshable        | Point-to-point    | Peer-to-peer groups  |
| Background on iOS             | Restricted      | Restricted        | Very restricted      |
| Best role here                | Safety backbone | Legacy audio      | On-demand media      |

## Features

- Connect
  - create accounts
  - create events
- Safety (background, app-managed mechanisms)
  - emergency contacts
  - background location sharing (with peers (by default), server (if checked))
  - background incident/fall detection
    - "cancel / I'm fine" countdown before any escalation
  - battery policy (duty-cycle radios and location, low-battery degraded mode)
- Warnings (background, app-triggered events)
  - when peer alerts
  - when you/peer losing internet (go back to sync your info)
  - when sudden weather changes
  - no central server connectivity triggers (>= x hours => automatic emergency contacts emails, >= 2\*x => authorities; x set by the user within allowed thresholds; escalation configurable, default on)
- Alerts (foreground, user-triggered events)
  - create alert report
  - ask if peer okay
  - alert peers (over Bluetooth or cellular; different from SOS)
  - SOS button (handled by the phone over cellular data; does not work without it)
- Communication
  - p2p communication until the first device finds cell signal
    - send to all nearby phones
    - cache in all nearby phones (if needed)
    - first to get access to send the server data, send it
    - correct retries and syncs
    - delivery confirmation / acknowledgement (sender knows if it got through)
  - routing between cell signal and bluetooth
- Messages (p2p/server, configurable)
  - conversations
  - temporary messages
  - audio/video calls (like regular calls, e.g. WhatsApp)
  - share location
  - share screen
- Events
  - track/record routes
  - livestream
- Statistics (things after the event, per user, for all users)
  - reports for local authorities
  - data for later blogs
  - distance
  - elevation
  - pauses
  - times
  - connection lost coordinates, times, where mesh helped
  - true positives (false positives) of the warning emails
  - incident rates
- Storage (p2p/server configurable)
  - event history
  - photos, videos
  - personal stats
- Pages
  - static readme pages about urbex topics (news, protection, weapons, typical watch-outs, what signs mean)

## Outside of Scope

- Warnings
  - create map warnings
- Media
  - build the place map
- Statistics
  - heartbeat

## Challenges

- **Onboarding and group formation:** how a group forms before a trip (invite peers, join an event, exchange keys while still on signal). This is the precondition for everything offline, and the most important missing piece.
- **Trust and key lifecycle:** beyond key exchange, we need revocation, re-keying, and handling a device lost or stolen mid-trip. Matters for a safety and privacy product.

## Hard

- **BLE range:** short reach, worse through rock and concrete.
- **BLE mesh:** multiple hops with relay, dedup, loop avoidance, and TTL.
- **Time ordering:** ordering events and messages with no authoritative server clock.

## Very Hard

- **OS restrictions:** background limits, addressed by the trip session (Android foreground service with an ongoing notification, iOS location background mode), the same way fitness and navigation apps survive for hours.
