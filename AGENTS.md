# Prototype Instructions

Run the local server yourself and open the preview in the browser available to this environment. Do not give the user server-start instructions when you can run it.

Before making substantial visual changes, use the Product Design plugin's `get-context` skill when the visual source is unclear or no longer matches the current goal. When the user gives durable prototype-specific design feedback, preferences, or decisions, record them in `AGENTS.md`.

When implementing from a selected generated mock, treat that image as the source of truth for layout, component anatomy, density, spacing, color, typography, visible content, and hierarchy.

Build app UI in `src/`. Keep `.openai/hosting.json`, `worker/index.js`, `scripts/prepare-sites-build.mjs`, and `tests/sites-worker.test.mjs` intact so the same local prototype can be handed to Sites. Before a Sites handoff, run `npm run build` and `npm run test:sites`; the build must leave `dist/client/index.html`, `dist/server/index.js`, and `dist/.openai/hosting.json`.

## Product Goal

- The primary user goal is cross-cartoon curriculum lookup: choosing a topic must immediately show matching content from Didi's Day, Yakka Dee, Peppa Pig, Wow English, Big Muzzy, and Little Fox, while hiding cartoons with no match. Preserve episode/Unit/level/series position, vocabulary focus, core phrase information, and honest resource availability. For Little Fox, never present subtitle-only or missing inventory entries as available MP4 videos.
- Selecting a topic chip must reset the cartoon filter and search box. Never let a stale query such as `big` silently reduce the canonical result for a category such as `水果 / 15条`.
- Peppa Pig data comes from `src/peppa-data.json`: 209 unique videos across seasons 1–4. The folder labeled season 5 is a duplicate of season 4 episodes 1–26 and must be deduplicated. The current share has no subtitles, so Peppa records are title/summary-based theme classifications and must not claim transcript-derived phrases.
