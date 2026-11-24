# Java API

The shared API is exposed by the proxy adapter through ServerStatusApi.

Available operations:
- getServer(name) â€” retrieve a cached server snapshot.
- getServers() â€” retrieve all monitored snapshots.
- checkServer(name) â€” request a fresh asynchronous check.
- addListener(listener) and removeListener(listener) â€” observe state transitions.
- setMaintenance(server, true/false) â€” set or clear maintenance state.

The API is part of the common module. Check repository source for exact package and signatures for the version in use.