# AGENTS.md

## Cursor Cloud specific instructions

This is **30 seconds of code**, a curated collection of JavaScript snippets published as an npm package and a static documentation website.

### Node.js version

This project requires **Node.js 10** (`node-sass@4.9.x` and other dependencies are incompatible with Node.js 12+). The environment uses `nvm` with Node 10 set as default.

### Key commands

All commands are defined in `package.json` under `scripts`:

| Command | Purpose |
|---|---|
| `npm test` | Run Jest test suite (output goes to `test/testlog` via jest-tap-reporter) |
| `npm run linter` | Lint snippet files |
| `npm run builder` | Generate `README.md` from snippets |
| `npm run webber` | Generate static HTML website in `docs/` |
| `npm run packager` | Bundle snippets into distributable JS files in `dist/` |
| `npm run tester` | Scaffold/update test files for new snippets |

### Non-obvious caveats

- **Test output**: Jest uses `jest-tap-reporter` which writes results to `test/testlog` instead of stdout. Check that file for detailed test results. The exit code still reflects pass/fail.
- **Pre-existing test failures**: `isDuplexStream` and `getImages` tests fail due to environment issues (stream tests run from wrong cwd, getImages has a syntax issue). These are pre-existing in the repo.
- **Static website**: After running `npm run webber`, serve `docs/` with any static file server (e.g., `python3 -m http.server 8080 --directory docs`). Do **not** use `npx http-server` as it has compatibility issues with Node.js 10.
- **Browserslist warning**: `npm run packager` emits a "caniuse-lite is outdated" warning — this is harmless and can be ignored.
