# Commands and permissions

Command: /srvstatus (alias /ss on supported adapters)

| Command | Description |
| --- | --- |
| /srvstatus | List monitored servers |
| /srvstatus list | List monitored servers |
| /srvstatus info <server> | Show a server snapshot |
| /srvstatus check <server> | Queue a fresh check |
| /srvstatus check all | Queue checks for all servers |
| /srvstatus history <server> | Recent state transitions (BungeeCord adapter) |

Permissions:
- serverstatus.admin â€” required to execute administrative status commands.
- serverstatus.view â€” used by Velocity's command visibility/permission check.

Command behavior differs slightly between adapters.