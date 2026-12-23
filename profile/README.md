<p align="center">
  <a href="https://embra.cloud/">
    <img src="https://raw.githubusercontent.com/embra-labs/.github/main/profile/cover.svg" alt="Embra — App hosting, with Postgres in mind." width="960" />
  </a>
</p>

<p align="center">
  <a href="https://embra.cloud/">Website</a> &nbsp;·&nbsp;
  <a href="https://docs.embra.cloud/">Docs</a> &nbsp;·&nbsp;
  <a href="https://embra.cloud/engineering/">Engineering</a> &nbsp;·&nbsp;
  <a href="https://github.com/embra-labs/.github/blob/main/docs/start-here.md">Start here (Tiếng Việt)</a> &nbsp;·&nbsp;
  <a href="https://embra.cloud/bang-gia/">Pricing</a> &nbsp;·&nbsp;
  <a href="https://github.com/embra-labs/.github/blob/main/docs/changelog.md">Changelog</a> &nbsp;·&nbsp;
  <a href="mailto:hello@embra.cloud">Contact</a>
</p>

App and PostgreSQL hosting for developers and small teams in Vietnam, on servers in Ho Chi Minh City: deploy from GitHub, follow your app, and keep your database recoverable in one project.

If the person writing code is also configuring servers and handling deployments, Embra is designed to bring that work into one workflow. Database review and recovery preparation are part of it.

**Paid beta since 25 October 2026, open sign-up.** Sign in to the [console](https://console.embra.cloud/) with a GitHub account at least 30 days old and you get a free 14-day trial. After that you pay by usage: a small app with one database is about 171,000 VND a month ([pricing](https://embra.cloud/en/pricing/)). Production apps and databases have a [99.9% monthly uptime commitment](https://embra.cloud/terms/#uptime). Embra runs on a single server today, with no failover.

The beta includes deploys from GitHub through the dashboard, a dedicated Postgres with migration review, continuous backup with point-in-time restore, workers, cron, file buckets, custom domains, logs and metrics, the [CLI](https://docs.embra.cloud/en/cli/cai-dat/), and an [MCP server](https://docs.embra.cloud/en/huong-dan/mcp/) where agents build and propose while production waits for your approval by default. Queues, auth, email and realtime are not available yet.

### What we're building

Shipping an app means changing code **and** the data it depends on. We're designing Embra around the full deployment workflow:

- **Build and deploy the app.** Configure environments, inspect build logs, and follow release history alongside Postgres.

- **Understand database changes before deployment.** Rehearse migrations and surface their impact before applying them.
- **Keep consequential changes under your control.** Make approval an explicit part of the workflow.
- **Make recovery decisions clear.** Show what can be restored, and what data could be lost.

### Engineering notes

[Backfilling 8 million rows: correctness passed, latency did not](https://embra.cloud/engineering/backfill-8m/) (Tiếng Việt). A lab report on transactional checkpoints, interrupted backfills, and p99 measurement—with figures, aggregate data, and measurement limits.

Try the [runnable backfill demo](https://github.com/embra-labs/backfill-demo): one command, two crash boundaries, and negative controls that catch skipped/repeated work. A separate 1,000-row teaching fixture, not the article’s benchmark.

### Who is building it?

[Hoàng Xuân](https://github.com/hxuan190) builds and supports Embra. Read [who is behind Embra](https://embra.cloud/ve-embra/) (Tiếng Việt) or the [FAQ](https://embra.cloud/en/faq/).

### Explore Embra

| Repository | What you'll find |
| :--- | :--- |
| [backfill-demo](https://github.com/embra-labs/backfill-demo) | Runnable PostgreSQL crash/resume example with CI and negative controls. |
| [cli](https://github.com/embra-labs/cli) | Home of the Embra command-line client. Signed releases are in [cli-releases](https://github.com/embra-labs/cli-releases/releases). |
| [embra-cloud](https://github.com/embra-labs/embra-cloud) | Source for the Embra website. |
| [embra-docs](https://github.com/embra-labs/embra-docs) | Source for [docs.embra.cloud](https://docs.embra.cloud/). |

Building an app with Postgres? [See pricing →](https://embra.cloud/en/pricing/)
