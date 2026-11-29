<h1 align="center">dev-browser for older x86-64 CPUs</h1>

<p align="center">
  <b>dev-browser 1.0.0, built to run on Linux machines without AVX2 or BMI2.</b><br>
  A fork of <a href="https://github.com/SawyerHood/dev-browser">SawyerHood/dev-browser</a> that adds one release binary:
  <code>dev-browser-linux-x64-baseline</code>.
</p>

<p align="center">
  <a href="https://github.com/stfnRO/dev-browser/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stfnRO/dev-browser?label=release"></a>
  <a href="https://github.com/SawyerHood/dev-browser/issues/145"><img alt="Upstream issue 145" src="https://img.shields.io/badge/upstream-issue%20%23145-blue"></a>
  <img alt="Linux x64, x86-64-v2" src="https://img.shields.io/badge/linux%20x64-x86--64--v2-informational">
  <img alt="MIT license" src="https://img.shields.io/badge/license-MIT-green">
</p>

## Why this fork exists

The official `dev-browser` 1.0.0 Linux x64 binary is compiled for **x86-64-v3** CPUs (AVX2 and BMI2). On anything
older it cannot even print its version:

```text
$ dev-browser --version
Illegal instruction (core dumped)
```

Plenty of home servers, old desktops and cheap mini PCs still run on such CPUs, and that is exactly where people like
to park a headless browser for their coding agents. Upstream has no build for them yet
([SawyerHood/dev-browser#145](https://github.com/SawyerHood/dev-browser/issues/145)), so this fork publishes one.

The code is upstream 1.0.0. The only change is an extra build with Bun's `bun-linux-x64-baseline` target, which needs
**x86-64-v2** (SSE4.2 and POPCNT) instead of AVX2 and BMI2. Same commands, same Puppeteer API, same named pages and
daemon, and it reports `dev-browser 1.0.0`.

## Do you need it?

Ask your CPU:

```bash
for f in sse4_2 popcnt avx2 bmi2; do grep -qw "$f" /proc/cpuinfo && echo "$f yes" || echo "$f no"; done
```

| Your CPU has | Use |
| --- | --- |
| `avx2` **and** `bmi2` | Upstream: `npm install -g dev-browser`. You do not need this fork. |
| `sse4_2` and `popcnt`, but no `avx2` or no `bmi2` | **This fork.** |
| no `sse4_2` | Neither build runs on this CPU. In a VM, check the CPU type first: generic models such as `qemu64` or `kvm64` hide SSE4.2, so set it to `host` or `x86-64-v2`. |

Typical CPUs that need this fork:

| Family | Examples |
| --- | --- |
| Intel Core 1st to 3rd generation (Nehalem, Westmere, Sandy Bridge, Ivy Bridge) | i5-750, i7-2600, i5-3470, Xeon X5650, Xeon E5-2670 v2 |
| Intel Atom, Celeron and Pentium without AVX2 | J1900, J4125, N5105, Pentium G4560, Celeron G5905 |
| AMD Bulldozer, Piledriver and Steamroller | FX-4300, FX-8350, Opteron 6300, A10-7850K |
| AMD Jaguar and Puma | Athlon 5350, GX-series embedded |

CPUs too old for both builds: Intel Core 2 and first generation Atom, AMD Phenom II, Athlon II and other K10 chips.

## Install

```bash
base=https://github.com/stfnRO/dev-browser/releases/latest/download
curl -fL --remote-name-all "$base/dev-browser-linux-x64-baseline" "$base/SHA256SUMS"
grep ' dev-browser-linux-x64-baseline$' SHA256SUMS | sha256sum -c - \
  && sudo install -m 755 dev-browser-linux-x64-baseline /usr/local/bin/dev-browser
hash -r                  # forget a dev-browser this shell already ran from another path
dev-browser --version    # dev-browser 1.0.0
dev-browser install      # only if dev-browser cannot find Chrome
```

The `install` only runs when the checksum matches.

Then use it exactly as the [upstream docs](#quick-start) describe. To update, run the same commands against a newer
release. To remove it, delete `/usr/local/bin/dev-browser`.

> [!IMPORTANT]
> This fork publishes nothing to npm. `npm install -g dev-browser` always installs the upstream package and its
> AVX2 binary. If you also have that installed, check that `command -v dev-browser` prints `/usr/local/bin/dev-browser`.

### Keeping the npm package (optional)

Some agent setups expect the npm package (for its skill files or `npm update`). You can keep it and swap in the
baseline binary, which the package's launcher runs as is:

```bash
sudo DEV_BROWSER_SKIP_DOWNLOAD=1 npm install -g dev-browser@1.0.0
sudo install -m 755 dev-browser-linux-x64-baseline "$(npm root -g)/dev-browser/bin/dev-browser-bin"
dev-browser --version
```

Drop `sudo` if your npm global prefix belongs to you (nvm, for example). Repeat the second line after every
`npm update -g dev-browser`, because the upstream installer downloads the AVX2 binary again.

## How the binaries are built and checked

- Built by this repository's [release workflow](.github/workflows/release.yml) on GitHub Actions, from the tagged
  commit. Nothing is built on a laptop and uploaded by hand.
- Every release ships `SHA256SUMS` for all binaries.
- Before the release is created, the baseline binary has to start under QEMU on emulated **Intel Nehalem** and **AMD
  Piledriver** (FX-4300 class) CPUs, and the regular binary has to crash on the Piledriver model. If either check
  fails, no release is published.
- The release also carries rebuilt `linux-x64`, `linux-arm64`, `darwin-arm64` and `darwin-x64` binaries. They work,
  but on those machines upstream is the better choice.

## Tested on

| Machine | OS | Result |
| --- | --- | --- |
| AMD FX-4300 (Piledriver: AVX, FMA, BMI1, no AVX2, no BMI2) | Ubuntu Server 26.04.1 | `--version`, Chrome launch and a headless page load all work |
| QEMU `-cpu Nehalem` and `-cpu Opteron_G5` | Debian 13 | `--version` works, checked on every release |

## Status

This fork exists until upstream ships a baseline build. The change is small and kept upstream friendly: with it, the
npm installer in this repository picks the baseline binary on its own when `/proc/cpuinfo` lacks `avx2` or `bmi2`, and
gives a clear error on CPUs that cannot run either build. It can go upstream as a pull request. Once upstream ships a
baseline build, use upstream.

---

<sub>Everything below is the upstream README of dev-browser 1.0.0, unchanged.</sub>

<p align="center">
  <img src="assets/header.png" alt="Dev Browser - browser automation for coding agents" width="100%">
</p>

Brought to you by [Do Browser](https://dobrowser.io).

`dev-browser` lets coding agents control Chrome with short JavaScript scripts. The browser stays open between calls,
so an agent can navigate once, inspect the page, act, and verify the result without starting over each time.

**Key features:**

- **Persistent pages.** Named tabs carry state across scripts.
- **Compact snapshots.** Accessibility trees give agents readable output and stable element refs.
- **Real Puppeteer.** Scripts use the Puppeteer Page API plus a small set of agent-focused helpers.
- **Launch or attach.** Start an isolated Chrome profile or connect to a browser you already have open.

## Demo

https://github.com/user-attachments/assets/c6cf7fb9-b1dc-46ed-93b9-6e7240990c53

## CLI installation

```bash
npm install -g dev-browser
dev-browser install    # only needed if dev-browser cannot find Chrome
```

The release binary includes Bun and Puppeteer. Node is not required after installation. macOS and glibc Linux are
supported; Windows and musl Linux are not yet supported.

Snap-packaged Chromium cannot read the default `~/.dev-browser/v1` directory. On Ubuntu, use `dev-browser install`
or point `DEV_BROWSER_CHROME` at another Chrome binary.

If your package manager blocks lifecycle scripts, run `npm rebuild -g dev-browser`, `pnpm approve-builds -g
dev-browser`, or `bun pm -g trust dev-browser`. The CLI will also try to download its binary on first use. For a
private mirror, set `DEV_BROWSER_DOWNLOAD_BASE`; set `DEV_BROWSER_SKIP_DOWNLOAD=1` if you install the binary yourself.

### Quick start

```bash
# Launch a headless browser and run a script
dev-browser --headless <<'EOF'
const page = await browser.getPage("main");
await page.goto("https://example.com");
console.log(await page.title());
EOF

# Attach to Chrome started with `dev-browser chrome`
dev-browser chrome
dev-browser --connect <<'EOF'
console.log(await browser.listPages());
EOF
```

Chrome 136 and newer ignore remote-debugging flags on the default profile. `dev-browser chrome` handles this by using
a dedicated profile and checking that Chrome actually started.

### Using it with coding agents

Tell the agent to run `dev-browser --help`. The built-in guide covers the current API and the preferred
look → act → verify workflow.

Agents that discover local skills can install the bundled skill explicitly:

```bash
dev-browser install-skill --codex   # ~/.codex/skills/dev-browser/SKILL.md
dev-browser install-skill --claude  # ~/.claude/skills/dev-browser/SKILL.md
dev-browser install-skill --agents  # ~/.agents/skills/dev-browser/SKILL.md
```

Run `dev-browser install-skill` without flags to update all three locations.

### Idle browser cleanup

Launched browsers close after 30 minutes without a script by default. Change that per command, in the environment, or
in `~/.dev-browser/v1/config.json`:

```bash
dev-browser --idle-timeout 5m < script.js
DEV_BROWSER_IDLE_TIMEOUT=1h dev-browser -e 'await browser.listPages()'
```

```json
{
  "idleTimeout": "5m"
}
```

Durations accept `30s`, `5m`, `1h`, or raw milliseconds. Set the value to `0` to keep a launched browser open until
`dev-browser stop`. Attached browsers are never closed by idle cleanup. Profiles, cookies, and login state remain on
disk when a launched browser closes.

<details>
<summary>Allowing dev-browser in Claude Code without permission prompts</summary>

Add `dev-browser` to the `allow` list in `.claude/settings.json` for one project or `~/.claude/settings.json` for every
project:

```json
{
  "permissions": {
    "allow": ["Bash(dev-browser *)"]
  }
}
```

This allows any matching command without another prompt. Only do this where you trust the scripts being run:
`node:vm` gives each script fresh globals, but it is not a security sandbox.

</details>

<details>
<summary>Legacy Claude Code plugin installation</summary>

```text
/plugin marketplace add sawyerhood/dev-browser
/plugin install dev-browser@sawyerhood/dev-browser
```

Restart Claude Code after installation.

</details>

## Script API

Scripts get these globals:

```javascript
// Browser control
browser.getPage(nameOrId)    // Get/create a named page, or attach by target ID
browser.newPage()            // Create an anonymous page; close it yourself
browser.listPages()          // [{ id, url, title, name }]
browser.closePage(name)      // Close a named page

// File I/O, restricted to ~/.dev-browser/v1/tmp
saveFile(name, data)
readFile(name)

// Output
console.log()
console.warn()
console.error()
```

Top-level `await` works, and the last expression becomes the command result. Pages are real [Puppeteer Page
objects](https://pptr.dev/api/puppeteer.page) with a few additions:

```javascript
await page.snapshot({ interactive: true }) // Accessibility tree with refs such as e12
await page.click("ref/e12")                 // Refs work in Puppeteer selector methods
await page.ref("e12")                       // ElementHandle for a ref
await page.shot()                           // JPEG path and CSS-pixel dimensions
await page.waitForLoad()                    // Wait for navigation, requests, and DOM activity to settle
await page.fill("#email", "me@example.com")
```

Each command runs in a fresh `node:vm` context inside the daemon. This keeps script globals separate, but it is not a
security boundary. When a command finishes or times out, its page, locator, browser-context, and registry operations
are closed so detached work cannot interfere with the next command.

Scripts may run concurrently. Browser and page creation are serialized, as are input operations on different tabs
through a bring-to-front lock. Two scripts using the same named page can still interleave.

See [`dev-browser --help`](docs/help.md) for the full API, error behavior, configuration, JSON output, MCP tools, and
examples.

## Connecting to an existing browser

`--connect` accepts auto-discovery, a port, an HTTP URL, a WebSocket URL, or a raw CDP Unix socket:

```bash
dev-browser chrome --profile work
dev-browser --connect -e 'await browser.listPages()'
dev-browser --connect 9222 -e 'await browser.listPages()'
dev-browser --connect 'wss://provider.example?token=…' -e 'await browser.listPages()'
```

Attached browsers belong to the user. dev-browser extends only the tabs a script asks for and never closes the browser
because of an idle timeout. Credentials are redacted from logs and status output, while differently authenticated
endpoints remain separate sessions.

## MCP

```bash
claude mcp add dev-browser -- dev-browser mcp --headless
```

The server exposes `dev_browser_run`, `dev_browser_pages`, `dev_browser_browsers`, `dev_browser_stop`, and
`dev_browser_help` over the same warm daemon as the CLI.

## Upgrading to 1.0

Version 1.0 replaces the Playwright/QuickJS implementation from dev-browser 0.2 with the Puppeteer/Bun implementation
developed as doobie. Its state lives under `~/.dev-browser/v1`, separate from both older installations.

To copy durable doobie state:

```bash
doobie stop
dev-browser migrate-from-doobie
```

`migrate-from-doobie` leaves `~/.doobie` untouched. Scripts written for dev-browser 0.2 need to replace helpers such as
`snapshotForAI()` and `getByRef()` with `snapshot()` and `ref/eN`. Computer-use helpers under `page.cua` and
`page.domCua` are not part of 1.0.

## Benchmarks

Measured on Linux with a headless browser and warm daemon, medians of 9 runs:

| Scenario | Time |
| --- | ---: |
| Empty script | ~13 ms |
| `getPage("x")` + `page.title()` | ~14 ms |
| `page.snapshot()` on a SERP-like page | ~18 ms |
| `page.shot()` | ~36 ms |
| Cold daemon and Chrome launch | ~280 ms |

Run them with `bun run build && bun run bench/run.ts --runs 9`. The older end-to-end comparison is in
[dev-browser-eval](https://github.com/SawyerHood/dev-browser-eval).

## Development

```bash
bun install
bun run dev -- -e '1+1'
bun test
bun run build
```

Design notes live in [docs/design-decisions.md](docs/design-decisions.md).

## Releasing

See [RELEASING.md](RELEASING.md) for release-candidate testing, npm trusted publishing, and post-release verification.

## License

MIT

## Author

[Sawyer Hood](https://github.com/sawyerhood)
