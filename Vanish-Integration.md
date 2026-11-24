# Vanish integration

BetterServerStatus can exclude vanished staff from reported online player counts.

## Supported integrations
- EssentialsX vanish through the Essentials user API.
- SuperVanish.
- PremiumVanish.
- The common player metadata flag named vanished as a compatibility fallback.

## Setup
1. Install a BetterServerStatus proxy adapter.
2. Install the backend companion on every backend where vanish-aware counts are needed.
3. Install and configure your vanish plugin normally.
4. Restart the backend and proxy.
5. Test with a staff account that is actually vanished.

Vanish plugins are optional dependencies.

## Behavior and limitations
- The backend companion detects vanished players and sends a hidden-player count to the proxy.
- BungeeCord and Velocity subtract that count from monitored online totals.
- Maximum capacity is unchanged.
- BetterServerStatus does not modify the actual player list or vanish behavior.
- Proxy-only installation cannot inspect backend vanish state.
- Plugin-message updates require a player connected to that backend.
- Custom vanish plugins may need a dedicated integration.

If a supported plugin does not work with a particular version, report its exact name and version.