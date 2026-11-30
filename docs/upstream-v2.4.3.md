# OpenCode v2.4.3 port

OpenCode Front imports OpenCode commit `4e517ca4987fd57daffef1b47dd16c31c165b114`. Both manifests pin Bun 1.4.4. All three GitHub Actions Bun setups read the root manifest. Package version `2.4.3+0` stages as release `2.4.3.0`.

The titlebar keeps upstream pinning, the Automations view, and session copy actions alongside the port's layered project sidebar, optional grouping, and compact native toolbar. The native sidebar exposes the same Automations entry as the upstream sidebar. The app uses upstream's shared JSX custom-element declaration. The partial browser workspace adds the stream modules required by the official native browser plugin. The import excludes the upstream Lab stories and preserves the existing frontend-only scope. The published web notice and bundled OpenMono license identify the exact source and font license.

Existing service attachment, ChatGPT/Codex account sign-in, and the official CodeArts GUI host continue through their existing integration points.

## Local validation

- `bun run upstream:plan` and `bun run upstream:record` against the exact commit validated 4,088 pristine files and 80 overlays. The final plan has zero changes, collisions, or missing roots.
- Bun 1.4.4 passed `bun run check` (80 tests, 307 assertions, and native host integration) and `bun run build` (production/PWA and native bundles). The five upstream tab-group tests and fourteen stream and egress tests passed. A frozen hoisted reinstall preserved the lockfile.
- Nine production browser keepers passed with mock services. They exercised grouping, the layered sidebar, timeline history navigation, About clipboard, version provenance, saved project layout, native-frame controls, service connection, and the official GUI host. A separate smoke check verified that existing layered settings survived and that the question submission preference persisted.
- Desktop staging verified the package and mapped release versions and loaded the macOS FFI binding. The ad hoc signed arm64 package passed strict signature verification and contained the unpacked FFI binding. Two runs of the release workflow's CodeArts archive command produced byte-identical archives that passed ZIP integrity checks.

## Production fixture comparison

Both versions used Bun 1.4.4, the production Vite fixture, and Chromium 155.0.8059.86 with mock service data.

| Interaction | v2.4.2 median | v2.4.3 median |
| --- | ---: | ---: |
| First history match after a page prepend | 26.0 ms | 26.1 ms |
| Open group navigator with 20 sessions | 32.3 ms | 32.3 ms |
| Open group navigator with 100 sessions | 32.5 ms | 32.6 ms |
| Open group navigator with 500 sessions | 32.5 ms | 33.0 ms |

Raw results, keeper screenshots, and logs are under `work/v2.4.3` in the isolated worktree. The upstream Strobe timeline harness requires an e2e mock-server module outside the frontend import. Full transcript performance, live provider sign-in, and the native browser stream against a real service remain unverified.
