<div align="center">

<img src="logo.png" alt="AKIRA" width="140" />

# AKIRA

A French Minecraft network, built from scratch since 2023: UHC, Practice, Lobby, and everything that holds them together.

[akiramc.fr](https://akiramc.fr)

</div>

---

AKIRA is built by a handful of developers, with no off-the-shelf framework. Every server runs on our own engine, every player's profile, rank and sanctions follow them across the network, and the whole thing scales up and down with CloudNet. We're opening the core of it.

## Open source

| | | |
| --- | --- | --- |
| [**Shared**](https://github.com/AKIRA-MC/Shared) | Profiles, ranks, punishments, guilds, matches and cross-server messaging. The layer every other project depends on. | ![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Shared?style=flat-square&label=commits) |
| [**Bukkit Engine**](https://github.com/AKIRA-MC/Bukkit-Engine) | The framework game servers run on: commands, menus, scoreboards, nametags, client-side entities, moderation. | ![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Bukkit-Engine?style=flat-square&label=commits) |
| [**Velocity Engine**](https://github.com/AKIRA-MC/Velocity-Engine) | The proxy plugin: queues, maintenance, routing, friends, guilds and network-wide commands. | ![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Velocity-Engine?style=flat-square&label=commits) |

All three are MIT-licensed and published as they run in production: real code from a small team, not a polished framework.

## How it fits together

```mermaid
flowchart LR
    P[Players] --> V[Velocity proxy<br/>Velocity Engine]
    V --> G[Game servers<br/>Bukkit Engine]
    V -.-> S
    G -.-> S[Shared]
    S --> M[(MongoDB)]
    S --> H[(Hazelcast)]
    S --> R[(Redis pub/sub)]
```

MongoDB stores everything, Hazelcast keeps a shared cache in front of it, and Redis carries the packets that keep servers in sync. CloudNet starts and stops game servers on demand.

**Stack**: Java 23, Spigot 1.8.8, Velocity, CloudNet, MongoDB, Hazelcast, Redis.
