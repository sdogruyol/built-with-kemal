# Built with Kemal

A curated list of **real projects** built with [Kemal](https://kemalcr.com/). This is not a list of the framework itself, middleware, or shards—it is for applications and services that actually run on Kemal.

A sibling resource is [awesome-crystal](https://github.com/veelenga/awesome-crystal) for the wider Crystal ecosystem; **this list only covers shipped apps and services on Kemal.**

## Inclusion criteria

- The project should be production software or a substantial demo—not only an empty scaffold or a single-file snippet (small but complete example repositories are fine).
- **Open source:** prefer a public repository (GitHub, GitLab, Codeberg, …). When possible, confirm that `kemal` appears as a dependency in `shard.yml` or the entrypoint.
- **Closed source:** no public codebase is required—same inclusion bar applies (software that runs on Kemal).
- Ordering: alphabetical, or alphabetical within each category.

## Entry format

**Open source** — link the repository (first link); product site is optional:

```markdown
* [name or product](source-url) — One sentence on what it does. Optional: [website](https://…)
```

**Closed source** — link the product or primary public page:

```markdown
* [name or product](https://…) — One sentence on what it does.
```

Please add entries via pull request or issue.

## Contents

- [Open source applications](#open-source-applications)
- [Closed-source applications](#closed-source-applications)

---

## Open source applications

* [bit](https://github.com/sjdonado/bit) — Self-hosted URL shortener (SQLite, API keys, minimal click tracking: country, browser, OS, referer). [Website](https://sjdonado.github.io/bit/)
* [Crystal Community](https://github.com/sdogruyol/crystal_community) — Developer directory and map for the Crystal ecosystem (GitHub OAuth, PostgreSQL). [Website](https://crystalcommunity.org)
* [Grafito](https://github.com/ralsina/grafito) — Self-contained web UI for browsing and filtering `journalctl` logs (HTMX, optional LLM-assisted explanations).
* [Invidious](https://github.com/iv-org/invidious) — Open-source alternative front-end to YouTube (lightweight, no ads, subscriptions, many languages). [Website](https://invidious.io)
* [Ktistec](https://github.com/toddsundsted/ktistec) — ActivityPub server for individual users and small groups (Fediverse).
* [Shardbox](https://github.com/shardbox/shardbox-web) — Web app powering the Shardbox Crystal shards catalog. [Website](https://shardbox.org)
* [Shards.info](https://github.com/mamantoha/shards-info) — Indexes GitHub, GitLab, and Codeberg repos that contain Crystal code. [Website](https://shards.info)
* [Sidekiq.cr](https://github.com/hugopl/sidekiq.cr) — Background job processing over Redis (wire-compatible with Ruby Sidekiq), with a Kemal-based web dashboard. [Website](https://sidekiq.org)
* [ToCry](https://github.com/ralsina/tocry) — Self-hosted Kanban-style TODO app (Markdown notes, attachments, Google OAuth or basic auth, optional MCP). [Demo](https://tocry-demo.ralsina.me)

---

## Closed-source applications

Products and services built on Kemal whose source code is not publicly available.

* [Açık Türkiye](https://acikturkiye.com/) — Turkish platform for locality-based civic suggestions and discussion (city, district, neighborhood).

---

## Useful links (outside this list)

* [Kemal](https://kemalcr.com/) — Official website  
* [awesome-crystal](https://github.com/veelenga/awesome-crystal) — Broader Crystal ecosystem list  
