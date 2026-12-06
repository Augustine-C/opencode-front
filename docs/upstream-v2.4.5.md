# OpenCode v2.4.5 port

OpenCode Front imports upstream commit `891bb1ba27226896e237752663fa4d9e5067ed1d`. Both manifests pin Bun 1.4.4. All three GitHub Actions Bun setups read the root manifest. Package version `2.4.5+0` stages as release `2.4.5.0`.

The vertical sidebar uses upstream width persistence for the single-column layout and keeps the port's independent project and session widths in the layered layout. Upstream New navigation temporarily takes over the sidebar when enabled. The port restores the saved project layout when the experiment is disabled. In Sessions mode, the upstream list owns its actions and the native toolbar keeps the sidebar toggle and platform menu.

The Electron shell uses its existing single renderer window for Settings and retains the existing-service attachment, ChatGPT/Codex sign-in, and official CodeArts GUI host. The upstream Settings pop-out is available in the web frontend.

## Local validation

- The exact upstream plan and inventory audit validated 4,159 pristine files and 80 overlays. The final plan reported zero changes, collisions, or missing roots.
- Bun 1.4.4 passed `bun run check` (80 tests and 307 assertions plus native host integration), `bun run build`, and a repeat frozen hoisted install. The lockfile hash matched before and after.
- 150 targeted upstream tests passed, covering navigation, question and permission handling, settings routes, and automation schedule formatting.
- Nine production browser keepers passed against fixture data. They covered grouping, the layered sidebar, history navigation, the About clipboard action, source version display, saved layouts, the simulated native frame, service connection, and the official GUI host. An additional check verified independent sidebar widths across reloads and that toggling the New navigation experiment restores the saved layered layout.
- Desktop staging verified the `2.4.5.0` mapping. The ad hoc signed macOS package passed strict signature verification and contained the unpacked FFI binding. The release workflow's archive command produced byte-identical CodeArts ZIPs with valid CRCs.

## Production fixture comparison

Both builds used Bun 1.4.4, the production Vite fixture, and Chromium 155.0.8059.86 with mock service data.

| Interaction | v2.4.3 median | v2.4.5 median |
| --- | ---: | ---: |
| First history match after a page prepend | 25.95 ms | 25.85 ms |
| Open group navigator with 20 sessions | 32.4 ms | 32.5 ms |
| Open group navigator with 100 sessions | 32.5 ms | 32.5 ms |
| Open group navigator with 500 sessions | 32.6 ms | 32.6 ms |

Raw timings, logs, and browser screenshots are in `work/v2.4.5` in the isolated worktree. Strobe could not start because its timeline harness imports the excluded upstream e2e mock server. Live provider sign-in, full transcript performance, and native browser streaming against a real service remain unverified.
