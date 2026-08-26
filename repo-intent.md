# Repo intent — apiarylens

**Open-source, self-hosted apiary intelligence and hive management for beekeepers.**

## What this repo is

The public product monorepo for ApiaryLens — from a single backyard hive to a
commercial apiary operation. The MVP architecture and UAT contract are accepted;
implementation began 2026-07-15.

Non-negotiable principles that apply to every decision in this repo:
- **Open source first** — the core platform is and will remain open source
- **Self-hosted first** — a beekeeper can run their entire hive record on their own
  hardware

## Shape

- `apps/`, `packages/` — the pnpm-workspace product monorepo
- `docker/`, `release/`, `packaging/` — self-hosted deployment artifacts
- `docs/product/mvp-definition.md` — the accepted MVP Definition and UAT Contract
- `docs/architecture/versioning-release-and-update-lifecycle.md` — the accepted
  cross-profile versioning and safe-update contract
- `docs/RELOCATED.md` — points to the private design record holding the full
  Master Architecture and Design Plan

## How it relates to other repos

- **`apiarylens.org`** — public marketing/docs/community site, reads Markdown from here
- **`apiarylens.app`** — hosted PWA demo, syncs its interface from here
- **`apiarylens.dev`** — developer portal, imports versioned API contracts from here
- **`apiarylens-ops`** — private planning/ops, never product source
- **`scout-bee`** — separately released installer that consumes this repo's immutable
  release artifacts without building or copying its source
- **`.github`** — org profile/community-health config

## Status

Active implementation, MVP phase (started 2026-07-15). This is the authoritative
core repository — everything else in the org either presents it, deploys it, or
installs it.
