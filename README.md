<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="ascension-workflow-studio by AI Ascension" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**AI Ascension** · [All repositories](https://github.com/AI-Ascension) · [Docs](docs/) · [Contributing](https://github.com/AI-Ascension/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/AI-Ascension/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-dark.svg">
  <img alt="AI-Ascension — Inspect how AI requests to a game get fenced, one Rust contract at a time. Bounded runtime host trace confirmed. Deterministic tests: confirmed." src="https://raw.githubusercontent.com/AI-Ascension/.github/main/profile/assets/banner-light.svg" width="100%">
</picture>

# Ascension Workflow Studio

## About

Ascension Workflow Studio is a local-first browser app for authoring and inspecting admitted Ascension workflows. It is a client and presentation layer. Canonical workflow validation, persistence, scheduling, command processing, and gameplay authority remain in [AI-Ascension/sts2-harness](https://github.com/AI-Ascension/sts2-harness).

The checked-in fixture adapter works without a harness process. The live adapter targets a harness owner API. Fixture behavior does not establish behavior against a live harness process.

See the reviewed [Chromium screenshot of the Studio designer in fixture mode](docs/evidence/screenshots/studio-designer-chromium.png), showing a workflow definition contract, bounded JSON editor, and semantic node list.

AI-Ascension is an independent project. It is not affiliated with or endorsed by Mega Crit or Valve and grants no rights to game files, assets, or marks.

## Features

- Author and inspect workflow definitions in a checked-in catalog library and a React Flow designer. A keyboard-accessible semantic list editor keeps layout data separate.
- Use the deterministic fixture adapter, or connect to a live owner API through a same-origin adapter. The Studio supports owner validation, owner-backed draft and publication adapters, and revision-safe controls.
- Inspect runs, compare replays, recover event projections, and export redacted data.
- Import recorded-run candidate ZIP files in **Recorded runs** for local inspection. ZIP files up to 16 MiB are accepted, extracting to no more than 32 MiB and 25,000 records. All entries are validated before inspection. The import has a pinned protocol, a validation CLI, and browser verification; see [recorded-run import](docs/architecture/recorded-run-import.md).
- Recover uncertain run submissions in the current tab. **Check original submission** reads the owner's retained result, and only an explicit `missing` result enables **Retry the same request**. Pending or failed results keep the original request identity and allow inspection of a reserved run. See [submission recovery](docs/architecture/submission-recovery.md) for the owner contract, authentication changes, reload limitations, and evidence boundary.

The draft adapter targets the merged additive owner contract in [Phase 1 integration](docs/architecture/phase1-integration.md). A Phase 1-only owner reports the draft and publication routes as unavailable.

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19, TypeScript, Vite |
| Workflow canvas | React Flow (`@xyflow/react`) |
| Validation and data | Zod, Ajv, `@noble/hashes` |
| Tests | Vitest, Testing Library, Playwright |

## Quick Start

Requires Node.js 24.16 or later, as specified in `package.json`.

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. The development server binds to `127.0.0.1:4173`. The default mode is the explicit fixture adapter, so you can inspect the designer without a harness process. See the [development guide](docs/operations/DEVELOPMENT.md) and [integration contract](docs/architecture/phase1-integration.md) before connecting a harness.

### Run the checks

```sh
npm run typecheck
npm run lint
npm test
npm run build
```

CI verifies accepted Phase 1 artifact digests and every recorded-run Studio pin before the normal tests. The corresponding local commands are:

```sh
node tools/verify-contract-pins.mjs
node --test tools/verify-contract-pins.test.mjs
```

To check the copied recorded-run protocol inventory, run this from `contracts/recorded-run-candidate`:

```sh
sha256sum --check --strict SHA256SUMS
```

Update producer pins only with reviewed contract changes and consumer regression results. Historical owner source digests in the Phase 1 lock record those commits; they do not require every later owner commit to have identical source.

## Status

Phase 2 is merged. The evidence and its boundaries are in [Phase 2 evidence](docs/evidence/PHASE2_EVIDENCE.md). The compatibility lock against the Phase 1 owner heads is documented in [Phase 1 integration](docs/architecture/phase1-integration.md).

The live-owner browser job builds its pinned harness revision from the harness directory, so Rust uses that revision's `rust-toolchain.toml`. It is a synthetic, authenticated loopback check and does not establish game or provider compatibility.

This repository does not deploy the app or automatically merge future changes. The Phase 2 evidence packet makes no claim of a release, deployment, live game session, or native hierarchy.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
