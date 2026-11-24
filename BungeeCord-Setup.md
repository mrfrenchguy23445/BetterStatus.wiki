# BungeeCord / Waterfall setup

Install the BungeeCord artifact in the proxy plugins folder, start once, edit plugins/BetterStatus/config.yml, then restart.

Example:

```yaml
servers:
  - lobby
  - survival
settings:
  update-interval-seconds: 5
  timeout-millis: 3000
  failure-threshold: 3
  recovery-threshold: 2
  warning-ping-millis: 150
  critical-ping-millis: 300
messages:
  online: "&aOnline"
  offline: "&cOffline"
  maintenance: "&6Maintenance"
storage:
  enabled: true
discord:
  webhook-url: ""
```

Names under servers must exactly match the names in BungeeCord config.yml.

The adapter attempts to hook into the Maintenance plugin API when available. Install the backend companion separately on servers that need placeholders or vanish-aware counts.