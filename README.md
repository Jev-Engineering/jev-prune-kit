<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="jev-prune-kit by Jev Engineering" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**Jev Engineering** · [All repositories](https://github.com/Jev-Engineering) · [Docs](docs/) · [Contributing](https://github.com/Jev-Engineering/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/Jev-Engineering/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<p align="center"><img src="assets/banner.jpg" alt="A stream of document cards passes through a telescope lens filter; duplicates fade while one retained amber card stays bright." width="100%"></p>

<div align="center">

# Jev Prune Kit

**Drop the duplicate file-read, keep the evidence.**

A stdlib-only installer, a bounded TypeSafe/Jev assessment engine, three
experimental request-projection adapters, and a reusable native decision-gate
contract for agent harnesses.

`v0.1.0` · `Python ≥ 3.10` · `zero dependencies` · `offline install` · **experimental**

[Install](#install) · [Compatibility](docs/COMPATIBILITY.md) · [Standalone use](#standalone-use) · [Tests](#tests) · [Security](docs/SECURITY.md) · [Repository map](#repository-map)

</div>

---

## About

Long agent sessions can read the same file repeatedly. Each identical result
body is sent again on later requests. Jev Prune Kit finds exact repeats, asks a
pinned evaluator whether an older copy can be omitted, and, with a native
adapter, leaves that body out of outgoing requests. It replaces the body with a
one-line marker naming the retained copy. The native transcript is not edited.

Nothing is summarized. Call and result envelopes, identities, and every other
role stay byte-identical. The original content is retained whenever a proof no
longer matches.

The assessment flow:

```text
  native transcript  ──  never edited, never scanned automatically
          │
          ▼
    snapshot()        normalize one explicitly supplied `pi` | `opencode` |
          │           `openai` message list; reject anything ambiguous
          ▼
   candidates()       an older read result whose text AND request arguments
          │           exactly match a later retained one — outside the last
          │           16 messages and the current user turn
          ▼
     prepare()  ───▶  TypeSafe  jev-1.13.0  ───▶  validate_answers()
          │           coverage ≥ .99 · unique ≤ .01 · unresolved ≤ .01
          ▼
     receipts         { session, format, source proof, witness proof }
          │           SHA-256 hashes and native IDs only — never context text
          ▼
      project()       a copy of outgoing messages, with that duplicated body
                      replaced by an omission marker. Re-verified every time;
                      a stale proof retains the original.
```

This is not a universal `/prune`: seven of the ten install targets receive an
assessment skill only, and a skill cannot edit harness-held context. It does not
replace `/compact`; native compaction keeps its original meaning, and choosing
Compact makes zero Jev calls. Projection removes result-body bytes, not tokens;
host token counters, compaction thresholds, and provider-side lineage may still
use the original history. Nothing is installed until `--apply`.

No real harness session or live TypeSafe service was used to validate this
build. See [VALIDATION.md](docs/VALIDATION.md). Read
[docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) before enabling native adapters.

## Install

Python 3.10+ is required in a persistent location. Pi and OpenCode adapters use
Node built-ins supplied by the host; they need no npm or pip. Development and
the recorded tests used Linux, Python 3.13.5, and Node 22.16.0. Windows and
macOS execution are untested. The kit does not bundle or install harness
executables.

Stop running harness sessions first, then extract this directory anywhere. The
default action prints a plan and makes no writes or network calls:

```powershell
py -3 .\install.py --all --experimental-adapters --pi-choice
```

Add `--apply` to write. This installs the assessment skill into all ten
namespaces and native plugins into Pi, OpenCode, and Hermes:

```powershell
py -3 .\install.py --all --apply --experimental-adapters --pi-choice --activate-hermes
```

On macOS/Linux, use `python3 ./install.py`. The `install.sh` and `install.ps1`
wrappers forward to the same script.

| Flag | Effect |
|---|---|
| *(none)* | Print the plan. Nothing is written. |
| `--apply` | Perform the preflighted writes. |
| `--all` | Target all ten default roots, even for absent harnesses. Installs no vendor binaries. |
| `--target NAME` | Repeatable explicit target selection. |
| `--root NAME=PATH` | Repeatable separate profile namespaces. |
| `--experimental-adapters` | Also install the Pi, OpenCode, and Hermes native plugins. |
| `--pi-choice` | Pi's Prune/Compact/Pause chooser on threshold and overflow events. Requires the adapters flag. |
| `--activate-hermes` | Run Hermes's own `plugins enable` afterwards. Requires `--apply` and `--experimental-adapters`. |
| `--home` / `--data-home` | Base for default roots / persistent runtime, manifest, and state. |
| `--doctor` | Read-only integrity and capability report. |
| `--uninstall` | Remove unchanged owned files only. |
| `--no-bus` | Do not participate in [jev-bus](docs/BUS.md); claim every supported hook, as in 0.1.0. |
| `--force-carrier` | Take a host's transform hook even if another jev-bus package carries it. |

Omitting `--experimental-adapters` installs skills only, which cannot perform live
pruning. `--pi-choice` and `--activate-hermes` require that flag. An existing
native installation will not silently downgrade to skills only; uninstall first.

### Self-contained installer

The separately supplied `install_jev_prune.py` embeds the runtime and docs. It
verifies the embedded payload's SHA-256, extracts safely to a temporary
directory, and copies a persistent runtime before writing any wrapper. It does
not download or execute an unpinned remote script. Its flags match `install.py`.
Regenerate it with `python3 build_release.py`, which writes `install_jev_prune.py` and
`jev-prune-kit.zip` to the repository's parent directory. The checksum detects corruption;
it is not a publisher signature and does not replace source review.

## Quick Start

Preview the default install plan:

```sh
python3 install.py --all
```

To write the install, run `python3 install.py --all --apply`. For the experimental
Pi, OpenCode, and Hermes adapters, add `--experimental-adapters`; Pi's optional
chooser also needs `--pi-choice`. Restart harnesses after installation.
Read [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) for each host's supported
behavior and [docs/SECURITY.md](docs/SECURITY.md) before enabling remote
assessment.

Use the standalone inspector with an explicitly supplied snapshot:

```sh
python3 runner.py inspect examples/pi-snapshot.json
```

`inspect` performs no model call. The example is fabricated test data. To assess
it remotely, first configure explicit consent and credentials as described in
[Configuration](#configuration), then run:

```sh
python3 runner.py assess examples/pi-snapshot.json
```

Assessment returns a hash-bound proposal; it does not apply anything to a live
harness.

## Usage

### Coverage

| Target | Default install | With `--experimental-adapters` |
|---|---|---|
| **Pi** | assessment skill | native `/prune`, context transform, optional Prune/Compact/Pause chooser |
| **OpenCode** | assessment skill | native `/prune`, experimental message transform |
| **Hermes** | assessment skill | native `/prune [session-id]`, single-user request middleware |
| OpenClaw, Codex, Claude Code, Gemini CLI, Cursor, GitHub Copilot CLI, shared `.agents` | assessment skill | unchanged: no source patch, settings, or hook edits |

No adapter implements the complete native scheduler contract: none certifies a
next-request token budget or transparently resumes a paused task. The executable,
tested host contract is [`jev_prune/gate.py`](jev_prune/gate.py); see
[docs/NATIVE_CONTRACT.md](docs/NATIVE_CONTRACT.md). The full host matrix and
qualifications are in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md).

### Inside the harness

- **Pi:** Restart Pi or run `/reload` to pick up new extensions. Then run `/prune`
  at an idle boundary after at least one ordinary request.
  With the optional chooser, Compact passes through untouched. Prune and Pause
  cancel compaction and stop the current run; explicitly resume it. This is not
  seamless continuation.
- **OpenCode:** Restart, then run `/prune` after a request has been captured. The
  command deliberately ends with a visible command-result error after printing
  its result, so no new model turn starts. Automatic compaction is not
  intercepted.
- **Hermes:** Enable and restart the plugin, then run `/prune` in an explicitly
  opted-in single-user process. Supply an exact session ID when several are
  captured. Native compression is unchanged.
- **Other targets:** Invoke the `jev-prune` skill through the host's skill
  selector (Codex `$jev-prune`; Claude commonly `/jev-prune`). It reports actual
  capabilities and can inspect a snapshot supplied explicitly. It is not a
  native `/prune` and does not touch hidden context.

After a manual prune, proof receipts decide which matching outgoing bodies are
omitted. The original transcript is preserved, no native compacted checkpoint
is created, and existing host token counters may still trigger native
compaction.

### Standalone use

The core recognizes only explicitly supported native message formats (`pi`,
`opencode`, and `openai`). It never guesses a transcript layout or scans host
session directories. A snapshot has this shape:

```text
{"format":"pi|opencode|openai","session":"<exact-id>","messages":[...],"receipts":[]}
```

### Inspect and uninstall

```powershell
py -3 .\install.py --doctor
py -3 .\install.py --uninstall                  # preview
py -3 .\install.py --uninstall --apply          # remove unchanged owned files
```

Doctor verifies file hashes and reports intended capabilities. It cannot confirm
that a running harness loaded an adapter. Uninstall preserves modified files,
receipts, backups, and native plugin-manager configuration. Remove an obsolete
Hermes enable-list entry with Hermes's own manager. Removing a projection adapter
makes the original context visible again, which can increase context pressure.
Stop and restart harnesses around these operations.

### Coexisting with `jev-context-fabric`

[`jev-context-fabric`](https://github.com/Jev-Engineering/jev-context-fabric)
prunes old assistant prose and injects retrieved evidence. This kit substitutes
duplicate read-result bodies. They target different message classes, but both
use OpenCode's `experimental.chat.messages.transform` and both can register
`/prune`.

`jev-bus` coordinates the shared hook: one carrier per host owns it, and other
packages run as ordered stages inside that carrier.

```text
Pi       ── carrier: jev-prune-kit      (this kit: sole Pi adapter)
Hermes   ── carrier: jev-prune-kit      (this kit: request middleware)
OpenCode ── carrier: jev-context-fabric (implements V1 and V2; this kit is v1-era)

  the chain, in every carrier:
    100  jev-prune.dedup    claims tool-result:read
    200  jev-context.view   claims assistant-prose, message-remove, system-append
```

Each stage declares the message classes it may touch. Two packages claiming
overlapping classes on one host cause an install failure. Carrier slots follow a
rank table carried by both packages, so assignment is independent of install
order.

Order matters: `jev-context-fabric` keys messages by array position, so this
kit's dedup runs first. Projection substitutes bodies in place without changing
array length, preserving the positions used by the other package.

This kit reaches OpenCode V2, which it does not implement; `jev-context-fabric`
reaches Pi and Hermes, where it has no adapter. Skill-only targets expose no
outgoing-request transform, so neither package can project there. When another
package carries a host, this kit registers no `/prune` and does no projection
itself. It still captures requests and contributes dedup inside the carrier's
chain.

```sh
python3 install.py --all --experimental-adapters          # plan; prints the jev_bus block
python3 install.py --all --apply --experimental-adapters  # negotiate and write
python3 install.py --all --apply --no-bus                 # opt out; standalone 0.1.0 behaviour
python3 install.py --all --apply --force-carrier          # take a host from its current holder
```

The bus is additive and not a prerequisite. A stage error, timeout, or
unrecognized result contributes nothing; the chain continues with that stage's
own input. If the chain contributes no stage of this kit, the adapter falls back
to its direct projection. It approves nothing, and joining a chain never starts
a paid call: a stage runs only local `project`; assessment stays behind `/prune`
and `JEV_PRUNE_ALLOW_REMOTE`.

Do not combine this kit with another extension that registers `/prune` and is not
a jev-bus package. [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) states the rule for those.

The full contract, wire format, and vendored-file hashes are in
[docs/BUS.md](docs/BUS.md), byte-identical in both repositories.

## Configuration

### Enabling remote assessment

Copy `.env.example` to `.env` beside `runner.py` and set `TYPESAFE_API_KEY`.
Set `JEV_PRUNE_ALLOW_REMOTE=1` only after reviewing [docs/SECURITY.md](docs/SECURITY.md).
Local `.env` files are ignored by Git.

Assessment reads the runtime-root `.env`, not the current directory or parent
directories. For installed adapters, set `JEV_PRUNE_ENV_FILE` to the absolute
path of your private `.env` before launching the harness; installation does not
copy it. Process variables override file values, including empty values. Only
the key and remote-consent setting are loaded. Syntax is one `NAME=value` per
line, optional matching single or double quotes, optional `export`, and whole-
line `#` comments. Values are literal: no interpolation, escapes, multiline
values, or inline comments. Inspection, projection, and installation do not
load this file.

Installation and `inspect` never call TypeSafe. Remote assessment stays off
until deliberately enabled in the terminal that launches the harness, after
reading [docs/SECURITY.md](docs/SECURITY.md).

```powershell
$env:JEV_PRUNE_ALLOW_REMOTE = '1'
# TYPESAFE_API_KEY must already be supplied securely in this process.

# Hermes only: a local single-user process, NEVER a shared gateway.
$env:JEV_PRUNE_HERMES_SINGLE_USER = '1'
```

```sh
export JEV_PRUNE_ALLOW_REMOTE=1
# TYPESAFE_API_KEY comes from your secret manager / launch environment.
export JEV_PRUNE_HERMES_SINGLE_USER=1  # only for a local single-user Hermes
```

Supply the key through a secret-management mechanism rather than hardcoding it.
The service is pinned to HTTPS `api.typesafe.ai/v1/systemone` and model
`jev-1.13.0`: no configurable endpoint, redirects, or retry loop. Assessment
sends the current goal plus selected read arguments and result bodies, not an
exhaustive transcript. That material can still contain private code, paths, or
secrets. The credential-pattern check is a veto, not a complete redactor.
Python networking does not inherit a host's managed egress or residency policy.
Do not enable remote assessment in a restricted environment without approval.

### Bounds

| | |
|---|---|
| Candidate pairs per assessment | 8 |
| Bytes per result body or goal | 8,000 |
| TypeSafe request / response | 24,000 / 32,000 bytes |
| Receipts per session | 128 |
| Local adapter input / output | 8 MiB |
| Protected tail | the last 16 messages or the current user turn, whichever starts earlier |
| Smallest candidate result body | 256 bytes |
| Eligible tools | `read`, `read_file`, `file_read` |
| Deadlines | 10 s transport child process, 13 s JS bridge assessment |

These are in-code resource limits, not performance promises. No probability
threshold is a semantic safety guarantee.

### Profiles and containers

The persistent runtime defaults to `~/.jev-prune/runtime`; override it with
`--data-home`. Repeat `--root` to select separate namespaces without touching
credentials:

```powershell
py -3 .\install.py --apply --experimental-adapters `
  --root 'claude=C:\Users\<user>\claude-personal' `
  --root 'claude=C:\Users\<user>\claude-work' `
  --root 'hermes=C:\Users\<user>\hermes-local' `
  --root 'opencode=C:\Users\<user>\.config\opencode'
```

Launch each harness with its matching config-home setting. Root discovery honors
`CLAUDE_CONFIG_DIR`, `HERMES_HOME`, `OPENCLAW_STATE_DIR`, `OPENCODE_CONFIG_DIR`,
`PI_CODING_AGENT_DIR`, and `XDG_CONFIG_HOME`. `CODEX_HOME` detects an
installation, but current Codex user skills live at `HOME/.agents/skills`; an
explicit Codex root names that `.agents` namespace, not an auth or config
directory. Use separate OS homes or containers for distinct global Codex skill
visibility.

Inside a container, run the installer in that container with its persistent
user-home volume mounted (`--home /home/agent --data-home /home/agent/.jev-prune`).
No root is needed. Do not copy a Windows-generated wrapper into Linux: embedded
runtime and interpreter paths are absolute. Symlinked destinations are refused.

## Development

### Tests

```sh
python3 -m unittest discover -s tests -v
node --test tests/native.test.mjs
python3 examples/gate_demo.py --choice prune
```

Set `PYTHON_BINARY` if `python3` is not the interpreter the Node suite should
spawn. The current tree has 94 Python tests and 13 Node test cases in
`tests/native.test.mjs`. `test_bus.py` (25 tests) covers the jev-bus contract, and
`test_config.py` (7 tests) covers `.env` loading.

The reference run's logs, `tests-python.log` (73 tests) and `tests-node.log`
(15 tests), do not name `test_bus.py` or `test_config.py`.
These local tests are not live harness or model tests. Evaluator responses are
deterministic fixtures, not measured accuracy or savings.
[VALIDATION.md](docs/VALIDATION.md) lists what was and was not exercised.

The gate demo is offline and simulated. Its choices are `prune`, `compact`, and
`pause`; it makes no model or actual harness call.

### Repository map

| Path | Role |
|---|---|
| `jev_prune/core.py` | Snapshot normalization, conservative selection, receipt validation, projection |
| `jev_prune/client.py` | Bounded TypeSafe transport, isolated in a child process |
| `jev_prune/worker.py` | JSON-over-stdio `assess` / `project` / `inspect` protocol |
| `jev_prune/gate.py` | Host decision-state contract: Prune, Compact, Pause |
| `jev_prune/installer.py` | Root detection, plans, backups, ownership, doctor, removal |
| `jev_prune/fsutil.py` | Symlink refusal, atomic writes, locks, receipt store |
| `jev_prune/bus.py` | jev-bus registry: carrier ranks, stage claims, and claim-conflict checks |
| `jev_prune/config.py` | Reads `TYPESAFE_API_KEY` and `JEV_PRUNE_ALLOW_REMOTE` from the runtime `.env`, for remote assessment only |
| `jev_prune/cli.py` | The `inspect` and `assess` commands behind `runner.py` |
| `adapters/` | `pi.mjs`, `opencode.mjs`, `hermes.py`, shared `bridge.mjs`, and `bus.mjs` (jev-bus chaining) |
| `docs/` | [Compatibility](docs/COMPATIBILITY.md) · [Security](docs/SECURITY.md) · [Validation](docs/VALIDATION.md) · [Native contract](docs/NATIVE_CONTRACT.md) · [Bus](docs/BUS.md) |
| `build_release.py` | Reproducible self-contained installer and source ZIP |
| `runner.py` | Entry point for `inspect` and `assess`, plus the worker and bus-stage modes the adapters call |
| `install.py`, `install.sh`, `install.ps1` | Installer. The shell and PowerShell wrappers forward to `install.py`. |
| `tests/`, `examples/` | Unit tests and fixtures. `examples/pi-snapshot.json` is fabricated; `examples/gate_demo.py` is an offline simulation. |

There is no MCP server in this kit. An MCP assessment tool alone would not
provide context-editing authority.

## License

Code and documentation are released under the [MIT License](LICENSE).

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
