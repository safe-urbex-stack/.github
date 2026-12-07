# Safe Urbex

See https://www.youtube.com/watch?v=Oz61dZ6XT1k.

## Introduction

Safe Urbex keeps a group reachable and accounted for when there is no cell signal and no Wi-Fi. People who explore abandoned sites, caves, and remote trails lose contact exactly where an accident is most likely and help is furthest away. The app closes that gap: phones talk directly to each other over a local mesh, detect when something goes wrong, and carry the alert out to the network as soon as any device regains a connection.

Main goals:

- danger prevention in unstable environment by:
  - using mesh communication when infrastructure is unavailable
  - sharing location with peers in the background, and with the server only when the user opts in
  - detecting incidents and falls, and raising SOS and emergency-contact alerts
  - relaying alerts peer-to-peer until one device reaches cell signal and syncs them to the server
  - escalating automatically to the emergency list, then to authorities, when a device stays out of contact with the server past a set time
  - warning others about hazards: weather changes, animals, unstable trails, terrain, and medical incidents
- easy to integrate with other systems having users (e.g. django server)

### Responsibility

Our users are not babies and total responsible for themselves. No central server decrypts their conversations for 112 support.

Rules:

- don't go if not allowed
- don't harm and cause others bad times
- don't take/change/put anything where you go
- tell someone your plan and expected return time before you leave
- keep your own emergency contacts and medical info up to date
- carry your own safety gear; the app is a backup, not a rescue service
- respect that peers nearby may relay your messages, and relay theirs in turn

Automatic escalation to authorities is a feature the user controls. It is configurable and on by default; the user can change its thresholds or turn it off. The app is a safety aid, not a guaranteed rescue service, and users accept responsibility for their own decisions.

Our features are compatible with both transmission models:

- internet
- bluethooth

We sync local data with the remote server whenever possible, using all the available techniques like partial writes.

### Maps

The goals of the application don't include to build, store, or maintain maps. Existing (better) resources already exist:

- https://maps.google.com/
- https://varful.ro/harta/
- https://urbexology.com/

Instead of building our own map, we build a dedicated integrations for all these map providers, preventing solution (re-)duplication.

Services like:

- GPS
- phone IMU sensors (accelerometer, gyro, magnetometer, barometer for elevation)

are still used but with other purposes (e.g. estimate movement with no external reference).

### Hosting

The architecture mixes peer-to-peer and client-server, in the style of WebRTC: peers exchange messages, audio, and video directly, while a central server
handles the few things peers cannot do for themselves.

The server is needed for:

- **Identity and auth:** verifies who each user is and issues trust credentials.
- **Key exchange:** brokers trust for end-to-end encryption, never holding the keys.
- **Discovery:** helps peers find each other and connect before dropping to local mesh.
- **Sync point:** forwards queued locations, alerts, and messages when a peer reconnects.

Everything else runs peer-to-peer. The server is a trust and relay point, not a place that reads user data.

Clients can either:

- self-host the central server
  - and integrate it with their own users or identity providers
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
| Range                         | Short           | Short             | Short to medium      |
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
  - routing between cell singal and bluethoot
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
  - strong terms that protects me. the user is mandated, to give a correct acknowledgement back to us, otherwise, legal issues on him

## Outside of Scope

- Warnings
  - create map warnings
- Media
  - build the place map
- Statistics
  - heartbeat

## Solve Later

- Onboarding and group formation: you have "create accounts" and "create events," but nothing on how a group is formed before a trip (invite peers, join an event, exchange keys while you still have signal). This is the precondition for everything offline. It's the most important missing piece.
- Trust and key management lifecycle: key exchange is mentioned, but not revocation, device loss, re-keying, or what happens when someone's phone is lost/stolen mid-trip. For a safety+privacy product this matters.

## big challenges

- ble short range
- ble multiple hopss
- time ordering with no server

## very big challenges

- os restrictions
  - a safety session: a foreground service on Android with an ongoing notification ("Safe Urbex session active"), and the location background mode on iOS. This is exactly how fitness and nav apps survive for hours
- application
  - platform integration: i want the system to be integrable with other apps
  - for client side will use flutter => platforms = android/web/windows/linux and if possible ios
- ble VS lora
