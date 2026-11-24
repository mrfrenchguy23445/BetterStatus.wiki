# Installation

## Select the proxy adapter
- BungeeCord/Waterfall: use the BungeeCord artifact.
- Velocity: use the Velocity artifact.

Do not install both adapters on the same proxy.

## Build from source

Requirements: JDK 21+ and Maven 3.9+.

Run from the repository root:

```powershell
mvn clean package
```

Artifacts:
- proxy-bungee/target/betterstatus-bungee-2.0.0.jar
- proxy-velocity/target/betterstatus-velocity-2.0.0.jar
- backend/target/betterstatus-backend-2.0.0.jar

## Install
1. Stop the proxy.
2. Put the matching proxy JAR in its plugins folder.
3. Start once to generate configuration.
4. Configure exact backend server names.
5. Install the backend companion on each Paper/Spigot server where placeholders or vanish-aware counts are needed.
6. Restart the backend servers and proxy.
7. Check console logs for startup errors.

Backend snapshot requests use the BungeeCord plugin-message channel. A backend needs at least one connected player to request fresh snapshots.