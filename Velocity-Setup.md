# Velocity setup

Install the Velocity artifact in Velocity's plugins folder and start once. Edit plugins/betterstatus/config.properties and restart.

Example:

```properties
servers=lobby,survival
update-interval-seconds=5
timeout-millis=3000
failure-threshold=3
recovery-threshold=2
warning-ping-millis=150
critical-ping-millis=300
discord-webhook-url=
```

The servers property is a comma-separated list of exact registered server names. Install the backend companion where placeholders or vanish-aware counts are required.