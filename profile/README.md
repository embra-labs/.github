<a href="https://embra.cloud/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/embra-labs/.github/main/profile/banner-dark.png">
    <img src="https://raw.githubusercontent.com/embra-labs/.github/main/profile/banner-light.png" alt="Embra: Ship with agents, scale on Postgres. App and dedicated PostgreSQL, hosted in Vietnam." width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://console.embra.cloud/"><b>Console</b></a> &nbsp;·&nbsp;
  <a href="https://docs.embra.cloud/">Docs</a> &nbsp;·&nbsp;
  <a href="https://embra.cloud/en/pricing/">Pricing</a> &nbsp;·&nbsp;
  <a href="https://embra.cloud/engineering/">Engineering</a> &nbsp;·&nbsp;
  <a href="https://github.com/embra-labs/.github/blob/main/docs/changelog.md">Changelog</a> &nbsp;·&nbsp;
  <a href="mailto:hello@embra.cloud">hello@embra.cloud</a>
</p>

<p align="center">
  <img alt="Region: Ho Chi Minh City" src="https://img.shields.io/badge/region-Ho%20Chi%20Minh%20City-0a0a0a?style=flat-square">
  <img alt="Dedicated PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-dedicated-2b4bff?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-server-0a0a0a?style=flat-square">
  <a href="https://embra.cloud/terms/#uptime"><img alt="99.9% uptime commitment" src="https://img.shields.io/badge/uptime%20commitment-99.9%25-0a0a0a?style=flat-square"></a>
</p>

Deploy from GitHub, get a dedicated Postgres with continuous backup, and let your AI agent do the work. Anything that could lose data waits for your approval.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/embra-labs/.github/main/profile/review.png" alt="Your decision: type production to approve the deploy" width="100%">
      <br><b>Review before production.</b> Agents propose, you approve. Migrations are graded A–F before they run.
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/embra-labs/.github/main/profile/restore.png" alt="Restore data: point in time, running database untouched" width="100%">
      <br><b>Point-in-time restore.</b> Restore into a copy first. The running database is not touched.
    </td>
  </tr>
</table>

### Get started

```sh
curl -fsSL https://console.embra.cloud/install.sh | sh
embra login
```

Or sign in to the [console](https://console.embra.cloud/) with GitHub: 14-day free trial, then pay by usage. Connect your agent through [MCP](https://docs.embra.cloud/en/huong-dan/mcp/).

### Repositories

| Repository | |
| :--- | :--- |
| [cli](https://github.com/embra-labs/cli) | Embra CLI. Signed builds in [cli-releases](https://github.com/embra-labs/cli-releases/releases). |
| [embra-docs](https://github.com/embra-labs/embra-docs) | Source for [docs.embra.cloud](https://docs.embra.cloud/). |
| [backfill-demo](https://github.com/embra-labs/backfill-demo) | Runnable Postgres crash/resume demo from our [8M-row backfill report](https://embra.cloud/engineering/backfill-8m/). |
| [sample-astro-nest](https://github.com/embra-labs/sample-astro-nest) | Astro + React + NestJS + Postgres sample app. |
| [context](https://github.com/embra-labs/context) | Service container for Go: ordered start, bounded shutdown. Standard library only. |

<sub>Built by <a href="https://github.com/hxuan190">Hoàng Xuân</a> in Vietnam · <a href="https://embra.cloud/ve-embra/">About</a> · Runs on a single server today, no failover.</sub>
