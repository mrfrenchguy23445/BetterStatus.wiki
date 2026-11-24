# PlaceholderAPI placeholders

Install PlaceholderAPI and the BetterServerStatus backend companion on the backend server.

Replace lobby in these examples with the configured server name.

## Per-server placeholders

| Placeholder | Meaning |
| --- | --- |
| %srvstatus_lobby% | Legacy status text |
| %srvstatus_lobby_state% | State enum |
| %srvstatus_lobby_online% | Boolean online indicator |
| %srvstatus_lobby_players% | Online player count |
| %srvstatus_lobby_max% | Maximum player count |
| %srvstatus_lobby_playercount% | online/max |
| %srvstatus_lobby_ping% | Ping in milliseconds |
| %srvstatus_lobby_motd% | MOTD |
| %srvstatus_lobby_version% | Server version |
| %srvstatus_lobby_uptime% | Uptime in seconds |
| %srvstatus_lobby_downtime% | Time since last successful ping |
| %srvstatus_lobby_lastseen% | Last successful check timestamp |
| %srvstatus_lobby_health% | Health state |

## Network placeholders

| Placeholder | Meaning |
| --- | --- |
| %srvstatus_playercount% | Total online / total capacity |
| %srvstatus_total_playercount% | Alias of total player count |
| %srvstatus_total_players% | Total online players |
| %srvstatus_total_max% | Total capacity |
| %srvstatus_total_servers% | Number of monitored servers |
| %srvstatus_online_servers% | Online/degraded server count |
| %srvstatus_offline_servers% | Offline/unreachable server count |
| %srvstatus_network_status% | Aggregate network state |

Example TAB lines:

```text
Network: %srvstatus_playercount%
Lobby: %srvstatus_lobby_playercount%
Survival: %srvstatus_survival_playercount%
```

Placeholders read the backend's local cache. Unknown server names return Unknown.