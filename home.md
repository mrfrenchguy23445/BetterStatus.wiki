# BetterServerStatus

A Minecraft network monitoring plugin for proxy networks. Monitor backend availability, latency, player counts, health states, and Discord transition alerts.

## Quick links
- [[Installation]]
- [[BungeeCord-Setup]]
- [[Velocity-Setup]]
- [[Backend-Setup]]
- [[Configuration]]
- [[Commands-and-Permissions]]
- [[Placeholders]]
- [[Vanish-Integration]]
- [[Discord-Webhooks]]
- [[API]]
- [[Troubleshooting]]

## Components

| Component | Purpose |
| --- | --- |
| BungeeCord adapter | Monitoring on BungeeCord and compatible Waterfall proxies |
| Velocity adapter | Native Velocity monitoring adapter |
| Backend companion | PlaceholderAPI support and vanish-aware player counts |
| Common module | Shared models, monitoring, protocol, API, storage, and notifications |

Install exactly one proxy adapter. The backend companion is optional unless you need backend placeholders or vanish-aware counts.

## Requirements
- Java 21 or newer for the current build
- Maven 3.9+ to build from source
- BungeeCord/Waterfall or Velocity 3.x
- Paper/Spigot backend servers; the backend module currently compiles against Paper API 1.21.4
- PlaceholderAPI for in-game placeholders

The declared API version is not a guarantee that every server release has been tested.