### Key Words

- mesh
  - p2p
  - bluetooth
- websockets
- features
  - calendar/tracker
  - offline-first data sync
  - location matchmaking (uber)
- architecture
  - web
  - p2p
  - client-server
- infrastructure
  - vpc
  - subnets
  - aws services (sns, sqs, cloudfront, kms)

### Services

- RO-ALERT - cell tower
- 112 - cell tower
- SOS - cell tower OR satellite
- GPS - satellite

```
SOS -> authorities
 ^         ^
 |         |
112 --------
```

### Infrastructure

- cell tower
- Wi-Fi access point (for assisted positioning data)
- LEO (Low-Earth Orbit) SOS satellites (e.g., Globalstar) - ~1,414 km
- LEO (Low-Earth Orbit) internet/cellular satellites (e.g., Starlink Direct-to-Cell) - ~550 km
- MEO (Medium-Earth Orbit) GPS navigation satellites - ~20,200 km
- MEO (Medium-Earth Orbit) Galileo navigation satellites - ~23,222 km
