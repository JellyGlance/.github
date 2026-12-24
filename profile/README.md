<div align="center">

<h3>Jellyfin and Emby administration, in one place.</h3>

<p>
  JellyGlance is a self-hosted dashboard that runs alongside your media server.<br>
  Live sessions, libraries, requests, downloads, statistics and server operations, without the tab juggling.
</p>

<p>
  <a href="https://jellyglance.com"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/JellyGlance/Companion-App"><b>Companion App</b></a> &nbsp;·&nbsp;
  <a href="https://docs.jellyglance.com"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://demo.jellyglance.com"><b>Live Demo</b></a> &nbsp;·&nbsp;
  <a href="https://discord.gg/dMGhv8j2kx"><b>Discord</b></a>
</p>

<p>
  <a href="https://github.com/JellyGlance/Server/releases"><img src="https://img.shields.io/github/v/release/JellyGlance/Server?style=flat&label=release&color=7b5cff" alt="Latest release"></a>
  <a href="https://github.com/JellyGlance/Companion-App/releases"><img src="https://img.shields.io/github/v/release/JellyGlance/Companion-App?style=flat&label=App-Version&color=7b5cff" alt="Latest release"></a>
  <a href="https://github.com/JellyGlance/Server/stargazers"><img src="https://img.shields.io/github/stars/JellyGlance/Server?style=flat&color=7b5cff" alt="GitHub stars"></a>
  <a href="https://github.com/JellyGlance/Server/pkgs/container/server"><img src="https://img.shields.io/badge/ghcr.io-jellyglance%2Fserver-7b5cff?style=flat&logo=docker&logoColor=white" alt="Container image"></a>
  <a href="https://discord.gg/dMGhv8j2kx"><img src="https://img.shields.io/badge/discord-community-7b5cff?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
</p>

<br>

<a href="https://demo.jellyglance.com">
  <img src="https://github.com/JellyGlance/Server/raw/main/docs/images/jellyglance-hero.png" alt="JellyGlance dashboard" width="880">
</a>

</div>

<br>

## Overview

| | |
| --- | --- |
| **Live playback** | Active sessions with client, device, bitrate and direct play / transcode status |
| **Libraries** | Totals, recent additions, per-library scans and metadata gap detection |
| **Requests & downloads** | Jellyseerr / Overseerr requests alongside torrent and Usenet queues |
| **Statistics** | Watch-time trends, activity heatmaps and shareable weekly, monthly and yearly recaps |
| **Operations** | Jobs, logs, backups, API keys, webhooks, plugins and health checks |
| **Access** | Local accounts, Quick Connect or OIDC SSO with roles and an audit trail |
| **Integrations** | Wizarr, Tdarr, Maintainerr, Cleanuparr, SickChill and more, shown only when configured |

## Getting started

```bash
docker compose up -d
```

Download the example compose file from the [Getting Started guide](https://docs.jellyglance.com/guide/getting-started/#docker-start), set `JWT_SECRET`, `POSTGRES_PASSWORD` and `TZ`, then open `http://localhost:3000`.
JellyGlance is also available in **Unraid Community Apps**.

## Projects

| Repository | Description |
| --- | --- |
| [**Server**](https://github.com/JellyGlance/Server) | The JellyGlance dashboard |
| [**Companion-App**](https://github.com/JellyGlance/Companion-App) | Android companion app |
| [**OpenDeck-JellyGlance**](https://github.com/JellyGlance/OpenDeck-JellyGlance) | Live JellyGlance widgets for Stream Deck via OpenDeck |
| [**Documentation**](https://github.com/JellyGlance/Documentation) | Source for [docs.jellyglance.com](https://docs.jellyglance.com) |
| [**Demo**](https://github.com/JellyGlance/Demo) | Read-only demo with a simulated media server |
| [**Website**](https://github.com/JellyGlance/Website) | Source for [jellyglance.com](https://jellyglance.com) |

## Contributors

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/Nerdy-Technician">
        <img src="https://avatars.githubusercontent.com/u/45691205?v=4&s=100" width="80" alt="Nerdy-Technician"><br>
        <sub><b>Nerdy-Technician</b></sub>
      </a><br>
      <sub>Creator &amp; maintainer</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/After-Shock">
        <img src="https://avatars.githubusercontent.com/u/17056047?v=4&s=100" width="80" alt="After-Shock"><br>
        <sub><b>After-Shock</b></sub>
      </a><br>
      <sub>Contributor</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/greenham">
        <img src="https://avatars.githubusercontent.com/u/431647?v=4&s=100" width="80" alt="greenham"><br>
        <sub><b>greenham</b></sub>
      </a><br>
      <sub>Contributor</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/Gdanycz">
        <img src="https://avatars.githubusercontent.com/u/60316826?v=4&s=100" width="80" alt="Gdanycz"><br>
        <sub><b>Gdanycz</b></sub>
      </a><br>
      <sub>Contributor</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/mcgarrah">
        <img src="https://avatars.githubusercontent.com/u/4611572?v=4&s=100" width="80" alt="mcgarrah"><br>
        <sub><b>mcgarrah</b></sub>
      </a><br>
      <sub>Contributor</sub>
    </td>
        <td align="center" width="140">
      <a href="https://github.com/roondar">
        <img src="https://avatars.githubusercontent.com/u/634279?v=4&s=100" width="80" alt="roondar"><br>
        <sub><b>roondar</b></sub>
      </a><br>
      <sub>Contributor</sub>
    </td>
  </tr>
</table>

Want to contribute? Issues and pull requests are welcome on [Server](https://github.com/JellyGlance/Server). For questions, join us on [Discord](https://discord.gg/dMGhv8j2kx).

<br>

<div align="center">
  <sub>
    Built and maintained by <a href="https://nerdytech.dev">Nerdy Technician</a> &nbsp;·&nbsp;
    <a href="https://buymeacoffee.com/nerdytechnician">Support the project</a>
    <br>
    JellyGlance manages your own media server and does not provide or promote access to pirated content.
  </sub>
</div>
