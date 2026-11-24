# Configuration

## BungeeCord

File: plugins/BetterStatus/config.yml

| Setting | Default | Description |
| --- | --- | --- |
| servers | lobby, survival, dev | Backend names to monitor |
| settings.update-interval-seconds | 5 | Check interval |
| settings.timeout-millis | 3000 | Ping timeout |
| settings.failure-threshold | 3 | Failures before OFFLINE |
| settings.recovery-threshold | 2 | Successful checks before recovery |
| settings.warning-ping-millis | 150 | Latency threshold for DEGRADED |
| settings.critical-ping-millis | 300 | Critical latency threshold |
| messages.online | &aOnline | Legacy online text |
| messages.offline | &cOffline | Legacy offline text |
| messages.maintenance | &6Maintenance | Maintenance text |
| storage.enabled | true | Enable SQLite history |
| discord.webhook-url | empty | Optional Discord webhook |

## Velocity

File: plugins/betterstatus/config.properties

The servers property is comma-separated. Other monitoring properties correspond to the BungeeCord settings. Velocity creates SQLite history automatically and accepts discord-webhook-url.

## Backend

The backend companion currently has no separate user-facing configuration file. Vanish detection is automatic when supported plugin metadata or APIs are available.