# Troubleshooting

## Placeholders show Unknown
- Confirm the backend name exactly matches proxy configuration.
- Confirm the proxy adapter and backend companion are enabled.
- Ensure at least one player is connected to that backend.
- Check proxy and backend console logs.

## Player counts include vanished staff
- Confirm the backend companion is installed on that backend.
- Confirm EssentialsX, SuperVanish, or PremiumVanish is enabled.
- Test with a player who is actually vanished.
- Allow a few seconds for the next plugin-message update.
- Custom vanish plugins may need an additional API hook.

## Server marked OFFLINE
- Verify the backend is reachable from the proxy.
- Check configured address and port.
- Review timeout and failure-threshold settings.
- Monitoring uses server-list ping; it does not log into the backend.

## Discord alerts missing
- Verify the webhook URL.
- Ensure the proxy can reach Discord over HTTPS.
- Check console logs.
- Keep the URL private.

## Build errors

Build from the repository root with JDK 21+ and Maven 3.9+:

```powershell
mvn clean verify
```

Run Maven from the root so the common module is built before the adapters.