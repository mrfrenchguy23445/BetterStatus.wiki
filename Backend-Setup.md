# Backend companion setup

The backend companion is an optional Paper/Spigot plugin. Install the backend JAR on every backend where you need:
- PlaceholderAPI status placeholders.
- Proxy snapshot delivery to placeholders.
- Vanish-aware online player counts.

It is not a proxy plugin.

## Optional integrations
- PlaceholderAPI is required only for placeholders.
- EssentialsX, SuperVanish, and PremiumVanish are detected when installed.
- A compatible proxy adapter must be installed on the network.

## Plugin messaging limitation

The companion requests snapshots through the BungeeCord plugin-message channel. It needs at least one connected player on that backend to send a request. If a backend is empty, cached placeholders and vanish adjustments may stop updating until a player joins.