# Security audit

December 2026, audited at rex-rune `b38f257b` (then `f0147521`) and libcosmic `009fb9d4`. Covered this repo's code, the pinned core (rex-rune, rexrs, ghostty-vt, ghostty-vt-sys), all build scripts and git dependencies, the Zig download, and CI.

Nothing malicious or tampered with was found, and there are no argument injection, shell injection, or host-key bypass issues. The medium bug found in the core is now fixed in rex-rune `f0147521`, and its diff was reviewed as well (see "Core upgrade review").

## Re-run

```sh
cargo audit                 # RustSec advisories over Cargo.lock
cargo deny check            # advisories, licenses, bans and sources (deny.toml)
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
shellcheck scripts/*.sh
```

`deny.toml` lists each accepted advisory and why. Unmaintained and unsound crates fail anywhere in the dependency graph, so new ones will break the check until fixed or explicitly allowed.

## Findings

| # | Severity | Finding | Status |
|---|---|---|---|
| 1 | Medium | Remote panes never drain Ghostty's event queue (rex-rune `src/terminal.rs`, `TerminalStream::feed`). Every bell, title, query reply, and clipboard write is queued forever, so noisy output (`yes $'\a'`, repeated OSC 52) can exhaust memory. | Fixed: rex-rune `f0147521` (from `9dcb992`, "Bound terminal events") drains events every 4 KiB of output and after each resize, denies clipboard writes, and turns off size reports. |
| 2 | Medium | `serde_json` 1.0.154 had RUSTSEC-2026-0650 (stack overflow on untrusted JSON), -0649, and -0659, plus five yanked crates in `Cargo.lock`. | Fixed: updated `serde_json` to 1.0.157 and replaced yanked crates in `Cargo.lock` (`ab_glyph` 0.2.33, `owned_ttf_parser` 0.25.3). |
| 3 | Medium | The release build job exposed a `contents: write` token to all build scripts, Zig, and tag-pinned actions, and checkout persisted credentials in `.git/config`. | Fixed: the build job runs read-only with no token, no cache, and `persist-credentials: false`. A separate publish job verifies `.sha256` files and only runs `gh`. |
| 4 | Medium (CI) / low | GitHub Actions were pinned by mutable tag/branch, and CI ran `cargo clippy` / `cargo test` without `--locked`. | Fixed: pinned actions by commit SHA and added `--locked` everywhere. |
| 5 | Low to medium | The plaintext `http` check could be bypassed with `http://example.com\.ts.net:7297`, which passed as a tailnet host even though the core's URL parser connects to `example.com` in cleartext. | Fixed: `boxes.rs` validates hosts using `url::Url` (same parser as the core). Added regression test. |
| 6 | Low | `ssh://` users and hosts allowed shell metacharacters (`ssh://$(cmd)@box`), which OpenSSH < 9.6 could pass to `ProxyCommand`, `LocalCommand`, or `Match exec` via `%h`/`%r`/`%u` (CVE-2023-51385). | Fixed: restricted hosts to `[A-Za-z0-9._:%-]` and users to `[A-Za-z0-9._@+-]` on box creation and before any key or setup step. Added regression test. |
| 7 | Low | `plain()` allowed some invisible characters through (soft hyphen, Unicode tag characters `U+E0000` block, `U+206A..206F`, Hangul fillers, and other format characters). | Fixed: dropped all Unicode `Cf` format characters, line/paragraph separators, and Hangul fillers. Added regression test. |
| 8 | Low | The "keys only" setup script ran `sshd -T` without connection parameters, which ignores `Match` blocks that could still allow password logins. | Fixed: the script now warns when `Match` blocks exist in `sshd` config. |
| 9 | Low | Unknown prompt kinds could be answered from the inbox, even if they were a password prompt under a new name. | Fixed: only `permission`, `question`, and empty kinds can be answered in the inbox. Others must be answered in the terminal. Added regression test. |
| 10 | Low | `RUST_LOG=trace` or `debug` caused tungstenite to log full websocket messages (tokens, data tickets, keystrokes, screens). | Fixed: capped `tungstenite` and `tokio_tungstenite` at `warn`. Explicitly targeting a submodule (like `tungstenite::protocol=trace`) still works if requested. |
| 11 | Low | Newly created config directories used the default mode (usually `0755`). | Fixed: new config directories are created with mode `0700`. `boxes.json` was already written atomically with mode `0600`. |
| 12 | Info | `crates/cosmic` had no `unsafe` code but did not enforce `#![forbid(unsafe_code)]`. | Fixed: added `#![forbid(unsafe_code)]`, matching `crates/backend`. |

## Accepted risks

- **Unsound or unmaintained crates under libcosmic:** `lru` 0.16 (RUSTSEC-2026-0253, unsound only if a key's `Hash` or `Eq` panics), `memmap2` 0.8 (RUSTSEC-2026-0186, maps the compositor's keymap), and unmaintained `basic-toml`, `rustybuzz`, and `ttf-parser`. None parse remote input. Revisit when upgrading libcosmic.
- **Plain `http` to 100.64.0.0/10:** This range covers both Tailscale and carrier-grade NAT, so off a tailnet traffic can cross an ISP network in cleartext. The app cannot tell them apart. Use `https://` or `ssh://` to avoid this.
- **Interrupted "keys only" step:** If the SSH session drops between writing the config file and running `sshd -t`, the file remains on disk. Its contents are static and valid, and key login is verified beforehand.
- **Pasting without bracketed paste:** In a local shell without bracketed paste enabled, newlines act as Enter (standard terminal behavior). Control characters are still stripped.

## Core upgrade review (rex-rune `b38f257b` to `f0147521`)

86 commits. Most of the diff is in the bundled UI toolkit (`vendor/rune`), which this app does not build. In the code we do build:

- **Unchanged:** `ghostty-vt` and `ghostty-vt-sys` (same `libghostty-vt` build and Zig 0.17.1), `tokio-tungstenite` 0.30, TLS setup, SSH options, endpoint parsing, host-key handling, and remote-control refusal (`perform::receive`). No build scripts or vendored manifests changed, and `Cargo.lock` added no new crates.
- **SSH:** Trimming `ssh` stderr now slices on a character boundary to avoid panics. Other SSH changes are test-only.
- **API:** The core speaks API revision 37 and negotiates down to 31 with `rex 1.0.1`.
- **Commands:** Taking pane size still uses explicit `OwnMode::Take`. Closes keep the previous behavior (server default undo window, no connection pinning, dropped while disconnected).
- **New model state:** None grows unboundedly under our usage. `session_close_checks` only populates on `CheckEmptySession` (never sent here), and `local_tabs` tracks one entry per open session.
- **Live test:** `examples/live.rs` passes against `rex 1.0.1`. It runs its throwaway session in `/bin/bash` and skips the local-echo check on links under 25 ms (where local echo is off by design).

Upstream `libghostty-vt` has tagged `vt-1.1.0` and crates.io has `ghostty-vt` 0.9.0 (`libghostty-vt` 1.0.1), but neither can be bumped independently because `rex-rune` pins `ghostty-vt = "=0.8.0"` and relies on a custom image iterator in its patched copy. Similarly, `a10y/rexrs` has newer commits (`a1210c6`), but `rex-rune` depends on its own copy regenerated for API 37 (Rex 1.0.2-preview.1), so both stay patched to `rex-rune`.

## Upstream (rex-rune, ghostty-vt), low or info

Still present at `f0147521`. Re-check or report these when upgrading the core:

- The `ssh` probe and remote `rex version --json` read unbounded stdout for up to 30s and 45s. A compromised remote host could send gigabytes of output.
- `rexrs` queues incoming events without a bound while an RPC call waits (`protocol.rs`), bounded only by bandwidth times the timeout.
- Resize metadata accepts dimensions up to 65535 x 65535 (server-originated only).
- `libghostty-vt` is built with `ReleaseFast` in `ghostty-vt-sys`, disabling Zig bounds and overflow checks while parsing untrusted terminal output. `ReleaseSafe` would keep those checks.
- `set_png_decoder` sets a process-wide function pointer from each host thread and from `local.rs`. It always writes the same pointer, so it is harmless in practice.
- Some unused `ghostty-vt` wrapper APIs have lifetime soundness holes (`PlacementIteration::update`, `graphemes_buf`, `Bytes::new_with_alloc`).
- `ghostty-vt-sys` downloads Ghostty source from `tip.files.ghostty.org` and verifies a pinned SHA-256 before extracting. If that URL is pruned, clean builds fail closed. Its tar extraction does not reject `..` paths, which only matters if the pinned tarball itself were malicious.

## Checked and sound

- **TLS:** `https://` and `wss://` verify certificates and hostnames via rustls and system roots, with no bypasses.
- **SSH:** Every non-interactive `ssh` call uses `BatchMode=yes` and `StrictHostKeyChecking=yes`, places `--` before the destination, rejects leading `-` and whitespace in users/hosts, and parses ports as numbers. Host keys require manual fingerprint confirmation, changed keys are never auto-fixed, and `known_hosts` appends without following symlinks.
- **Local commands** (`ssh-keygen`, `ssh-copy-id`, `ssh-add`, `rex server install`) pass arguments as an argv list through `sh -c '"$@"…'` without interpolation. Passphrases, passwords, and `sudo` prompts run inside a terminal pane so the app never reads secrets. The remote "keys only" script is a constant string.
- **Server setup:** Starting a server shows a confirmation dialog with the exact command. Installing runs `rex server install` interactively in a terminal.
- **Server text:** All UI labels, titles, statuses, agent messages, and screen excerpts pass through `plain()`. Inbox replies are limited to one line with no control characters (max 2000 chars) and only send if the question's timestamp is unchanged.
- **Input connection:** `client.kind` is `"other"`, so prompts never route to it. Outgoing frames respect `max_message_bytes`, and input while disconnected or stalled is dropped instead of queued.
- **Local shells:** Output flows through a bounded channel, programs cannot write to the clipboard, and title reports (`CSI 21 t`) stay disabled.
- **Paste:** Bound to the box and pane focused when paste was triggered.
- **Settings:** Values loaded from cosmic-config are validated against fixed options.
- **Credentials:** Tokens stay in memory only, and holding types do not log or print them.
- **ghostty-vt FFI:** All `unsafe` paths exercised here validate nulls, lengths, and buffer sizes. `frame.rs` reads owned copies rather than raw FFI memory.
- **Supply chain:** All git dependencies are locked to full commit SHAs (`pop-os`, `iced-rs`, `rex-rune`, and `jackpot51/rust-atomicwrites`), and `[patch]` entries resolve to the same `rex-rune` commit. Out of 71 build scripts, only `ghostty-vt-sys` accesses the network and verifies a pinned SHA-256. The Zig 0.17.1 checksums in `scripts/fetch-zig.sh` match `ziglang.org` and are checked before extraction. Every copyleft license in the graph has a permissive alternative.
