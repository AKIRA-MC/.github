<div align="center">

<img src="logo.png" alt="AKIRA" width="150" />

# AKIRA

**French Minecraft network, 2023–2026.** UHC, Practice, Lobby.

<br/>

<a href="https://github.com/AKIRA-MC/Shared"><img src="https://img.shields.io/badge/Shared-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Shared" /></a>
<a href="https://github.com/AKIRA-MC/Bukkit-Engine"><img src="https://img.shields.io/badge/Bukkit_Engine-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Bukkit Engine" /></a>
<a href="https://github.com/AKIRA-MC/Velocity-Engine"><img src="https://img.shields.io/badge/Velocity_Engine-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Velocity Engine" /></a>
<a href="https://github.com/AKIRA-MC/UHC"><img src="https://img.shields.io/badge/UHC-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="UHC" /></a>
<a href="https://github.com/AKIRA-MC/Practice"><img src="https://img.shields.io/badge/Practice-E8213F?style=for-the-badge&logo=github&logoColor=white" alt="Practice" /></a>

<img src="https://img.shields.io/github/stars/AKIRA-MC?style=for-the-badge&logo=github&label=stars&color=4A63FF&labelColor=18181B" alt="Stars" />
<img src="https://img.shields.io/badge/license-MIT-4A63FF?style=for-the-badge&labelColor=18181B" alt="MIT" />

</div>

<br/>

AKIRA closed in 2026. Rather than leave the code in private repositories, we're publishing the libraries every server on the network was built on, and the game servers themselves.

## Projects

- **[Shared](https://github.com/AKIRA-MC/Shared)**: profiles, ranks, punishments, guilds, matches, and the Redis messaging between servers.
- **[Bukkit Engine](https://github.com/AKIRA-MC/Bukkit-Engine)**: the Spigot 1.8.8 framework under every game mode. Commands, menus, scoreboards, nametags, packet-only entities.
- **[Velocity Engine](https://github.com/AKIRA-MC/Velocity-Engine)**: the proxy plugin. Queues, maintenance, routing, friends, guilds.
- **[UHC](https://github.com/AKIRA-MC/UHC)**: the UHC server and the API role-based modes plugged into. Game cycle, 23 scenarios, teams, worlds.
- **[Practice](https://github.com/AKIRA-MC/Practice)**: the PvP practice server. Ranked duels, parties, FFA, per-kit Elo, seasons, match replays.

All MIT. This is production code as it was: no tests, a few hacks, and dependencies on a Maven repository that no longer exists.

## Architecture

```mermaid
flowchart LR
    P([Players]) --> V[Velocity proxy<br/>Velocity Engine]
    V --> G[Game servers<br/>UHC, Practice<br/>on Bukkit Engine]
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
