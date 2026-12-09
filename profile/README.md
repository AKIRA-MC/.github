<div align="center">

<img src="logo.png" alt="AKIRA" width="150" />

# AKIRA

**A French Minecraft network, built from scratch between 2023 and 2026.**<br/>
UHC, Practice, Lobby, and everything that held them together.

<br/>

<a href="https://github.com/AKIRA-MC/Shared"><img src="https://img.shields.io/badge/Shared-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Shared" /></a>
<a href="https://github.com/AKIRA-MC/Bukkit-Engine"><img src="https://img.shields.io/badge/Bukkit_Engine-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Bukkit Engine" /></a>
<a href="https://github.com/AKIRA-MC/Velocity-Engine"><img src="https://img.shields.io/badge/Velocity_Engine-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Velocity Engine" /></a>

<img src="https://img.shields.io/github/stars/AKIRA-MC?style=for-the-badge&logo=github&label=stars&color=4A63FF&labelColor=18181B" alt="Stars" />
<img src="https://img.shields.io/badge/license-MIT-4A63FF?style=for-the-badge&labelColor=18181B" alt="MIT" />

</div>

<br/>

AKIRA was built by a handful of developers, with no off-the-shelf framework. Every server ran on our own engine, every player's profile, rank and sanctions followed them across the network, and the whole thing scaled up and down with CloudNet. The network is closed now, so we're opening its core.

## Open source

### [Shared](https://github.com/AKIRA-MC/Shared)
Profiles, ranks, punishments, guilds, matches and cross-server messaging. The layer every other project depends on.

![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Shared?style=flat-square&label=commits&color=E8213F&labelColor=18181B)
![last commit](https://img.shields.io/github/last-commit/AKIRA-MC/Shared?style=flat-square&label=last%20commit&color=4A63FF&labelColor=18181B)
![contributors](https://img.shields.io/github/contributors/AKIRA-MC/Shared?style=flat-square&color=4A63FF&labelColor=18181B)

### [Bukkit Engine](https://github.com/AKIRA-MC/Bukkit-Engine)
The framework game servers ran on: commands, menus, scoreboards, nametags, client-side entities, moderation.

![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Bukkit-Engine?style=flat-square&label=commits&color=E8213F&labelColor=18181B)
![last commit](https://img.shields.io/github/last-commit/AKIRA-MC/Bukkit-Engine?style=flat-square&label=last%20commit&color=4A63FF&labelColor=18181B)
![contributors](https://img.shields.io/github/contributors/AKIRA-MC/Bukkit-Engine?style=flat-square&color=4A63FF&labelColor=18181B)

### [Velocity Engine](https://github.com/AKIRA-MC/Velocity-Engine)
The proxy plugin: queues, maintenance, routing, friends, guilds and network-wide commands.

![commits](https://img.shields.io/github/commit-activity/t/AKIRA-MC/Velocity-Engine?style=flat-square&label=commits&color=E8213F&labelColor=18181B)
![last commit](https://img.shields.io/github/last-commit/AKIRA-MC/Velocity-Engine?style=flat-square&label=last%20commit&color=4A63FF&labelColor=18181B)
![contributors](https://img.shields.io/github/contributors/AKIRA-MC/Velocity-Engine?style=flat-square&color=4A63FF&labelColor=18181B)

All three are MIT-licensed and published as they ran in production: real code from a small team, not a polished framework.

## How it fits together

```mermaid
flowchart LR
    P([Players]) --> V[Velocity proxy<br/>Velocity Engine]
    V --> G[Game servers<br/>Bukkit Engine]
    V -.-> S
    G -.-> S[Shared]
    S --> M[(MongoDB)]
    S --> H[(Hazelcast)]
    S --> R[(Redis pub/sub)]

    style V fill:#E8213F,stroke:#E8213F,color:#fff
    style G fill:#E8213F,stroke:#E8213F,color:#fff
    style S fill:#4A63FF,stroke:#4A63FF,color:#fff
```

MongoDB stored everything, Hazelcast kept a shared cache in front of it, and Redis carried the packets that kept servers in sync. CloudNet started and stopped game servers on demand.

## Stack

<p>
  <img src="https://img.shields.io/badge/Java_23-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spigot_1.8.8-F7CF0D?style=for-the-badge&logoColor=black" alt="Spigot" />
  <img src="https://img.shields.io/badge/Velocity-1BB0E5?style=for-the-badge" alt="Velocity" />
  <img src="https://img.shields.io/badge/CloudNet-0078D7?style=for-the-badge" alt="CloudNet" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Hazelcast-2C7FF4?style=for-the-badge" alt="Hazelcast" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white" alt="Gradle" />
</p>
