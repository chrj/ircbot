# AGENTS.md

Guidance for AI agents and contributors working on the `ircbot` workspace. These
principles are drawn from the conventions actually observed in this repository,
combined with established Rust best practices. When in doubt, **match the
surrounding code** — consistency with what exists beats personal preference.

## Project layout

This is a Cargo workspace (`resolver = "2"`) with three published crates:

- **`ircbot`** — the async IRC bot framework (library + examples + tests).
- **`ircbot-macros`** — the `#[bot]`, `#[plugin]`, `#[command]`, and `#[on]`
  procedural macros. `proc-macro = true`; depends only on `proc-macro2`, `quote`, `syn`,
  plus the validation crates (`cron`, `chrono-tz`) it needs at macro-expansion
  time.
- **`ircbot-plugins`** — the standard plugins (`seen`, …), one feature for each,
  all on by default. It depends on `ircbot` with the `store` feature, and uses
  only the public API of `ircbot`, as a third-party plugin would. The `ircbot`
  dependency is optional: each plugin feature enables it with `dep:ircbot`. A
  new plugin feature must also enable it. A plugin that needs something that
  `ircbot` does not offer shows a gap in the public API: add it to `ircbot`
  instead of a workaround. The crate must also build with no plugin feature
  on: CI runs Clippy and the docs with `--no-default-features`.

The three crate versions are kept **in lockstep**. You do not bump versions by
hand — see [Releasing](#releasing).

## Before you finish: CI must pass

Every change must pass the full CI pipeline. Run the non-Docker checks locally
before considering any task complete:

```sh
cargo fmt --all --check
cargo test --workspace --exclude ircbot-plugins
cargo test --workspace --features tls,store
cargo test -p ircbot --features tls-post-quantum
cargo clippy --workspace --exclude ircbot-plugins --all-targets -- -D warnings
cargo clippy --workspace --all-targets --features tls,store -- -D warnings
cargo clippy -p ircbot --all-targets --features tls-post-quantum -- -D warnings
```

CI runs Test, Clippy and Docs two times: without features, and with `tls` and
`store` (see [Dependencies](#dependencies)). Test and Clippy also run with
`tls-post-quantum`, which selects a different crypto provider. The `integration` feature has its
own CI job.

CI also enforces:

- **Integration tests** (Docker, ngIRCd): `cargo test --features integration --test integration -- --test-threads=1`
- **Security audit**: `cargo audit`
- **Docs**: `cargo doc --no-deps --workspace --exclude ircbot-plugins`, and `cargo doc --no-deps --workspace --features tls,store`, with `RUSTDOCFLAGS="-D warnings"` — broken doc links fail the build.
- **Sync check**: duplicated docs must be byte-identical (see below).

On pull requests, a separate `pr.yml` workflow additionally enforces:

- **Conventional PR title**: the PR title must follow [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat:`, `fix:`, `chore(deps):`, …). release-plz squash-merges PRs using the
  title as the commit message, so the title is what drives changelogs and version
  bumps.
- **API compatibility**: `cargo semver-checks` diffs the public API against the
  base branch. If it finds an **incompatible (breaking) change**, the PR title
  must declare it with a `!` marker (`feat!: …`, `fix(scope)!: …`) — otherwise the
  check fails.

**Clippy is run with `-D warnings`.** Treat every clippy lint as a hard error,
including pedantic ones already in use here (`#[must_use]`, `clippy::too_many_lines`).
Never silence a lint with a blanket `#[allow]` without a clear, local reason.

## Releasing

Releases are automated with [release-plz](https://release-plz.dev) (see
`release-plz.toml` and `.github/workflows/tag.yml`). **Do not bump versions, edit
changelogs, or push tags by hand.**

- Every push to `main` runs release-plz, which opens (or updates) a **release PR**
  that bumps the versions of all three crates in lockstep, updates the
  `CHANGELOG.md` files, and rewrites the
  dependency requirements between the crates.
- Merge the release PR with a **squash merge** (the `main` ruleset requires linear
  history). That publishes the crates to crates.io in dependency order
  (`ircbot-macros`, `ircbot`, then `ircbot-plugins`) and creates the `v{version}`
  git tag and GitHub release for `ircbot`. `ircbot-macros` and `ircbot-plugins`
  are published silently (no tag/release).
- Lockstep is enforced by a shared `version_group` in `release-plz.toml`.
- **Only the merge of the release PR publishes.** `release_always = false` in
  `release-plz.toml` makes a push to `main` open or update the release PR only.
  Without it, a crate whose version is not on crates.io yet is published at
  once, before the release of the `ircbot` that it needs, and the publish fails.
- After you merge the release PR, **wait for its `Tag` run to finish** before you
  merge another PR. release-plz publishes only when the latest commit on `main`
  is the merge of a release PR, so a second squash merge in between skips the
  publish.

The `v*` tags are protected by the `Versions` ruleset, so the workflow
authenticates as a GitHub App (the ruleset's bypass actor) to create them. This
requires the `APP_ID`, `APP_PRIVATE_KEY`, and `CARGO_REGISTRY_TOKEN` repository
secrets.

## Documentation discipline

- **Prefer rustdoc over the README.** The README is kept short and crisp; detailed
  documentation lives in doc comments. User-facing changes (new features, changed
  behaviour, new defaults, new API surface) must be reflected in `README.md`.
- **Every public item gets a doc comment.** Look at any `pub fn`, `pub struct`, or
  `pub const` in this repo — they all have `///` docs. Match that. Both crate
  roots carry `#![warn(missing_docs)]`, and clippy runs with `-D warnings`, so an
  undocumented public item fails CI. Struct fields and enum variants count.
- **Document failure and panics.** Functions returning `Result` carry an
  `# Errors` section; functions that can panic carry a `# Panics` section. This is
  enforced by convention throughout (`connect`, `run_bot`, `take_ctx`, the `#[bot]`
  macro, etc.).
- **Version numbers in the README snippets are not updated by release-plz.**
  The `ircbot = "0.x"` lines in `README.md` (and its copy) and in
  `ircbot-plugins/README.md` name the release that has the documented API. A
  change that needs a new major release must also change these lines.
- **Some files are duplicated and must stay identical.** CI diffs them:
  - `README.md` ↔ `ircbot/README.md`
  - `ircbot-macros/docs/command.md` ↔ `ircbot/docs/command.md`
  - `ircbot-macros/docs/on.md` ↔ `ircbot/docs/on.md`

  Edit **all** copies together. These `.md` files are pulled into rustdoc via
  `#[doc = include_str!(...)]`, so they are real API docs, not just notes.
- After every code change, evaluate if any documentation needs to be updated,
  including `AGENTS.md` or `README.md`.

## Error handling

- The crate defines and uses two aliases (see `ircbot/src/lib.rs`):
  - `BoxError = Box<dyn std::error::Error + Send + Sync>`
  - `Result = std::result::Result<(), BoxError>`

  Handlers return `ircbot::Result`. Use these aliases rather than re-spelling the
  boxed error type.
- **Never `unwrap()`/`expect()` on fallible runtime paths.** Lock poisoning is
  handled deliberately with `.unwrap_or_else(|e| e.into_inner())` so a panicked
  handler can't take down the dispatch loop. Background tasks log and continue
  (`tracing::error!(...)`) rather than panicking.
- `unwrap()`/`expect()` are acceptable in **tests**, in **macro code** (compile-time,
  with a helpful message), and for genuinely-impossible invariants — but always
  with an explanatory message (`expect("take_ctx called twice on the same TestContext")`).
- `?` for propagation; map into `BoxError` at the boundary
  (`.map_err(|e| Box::new(e) as crate::BoxError)`).
- New custom error enums derive `thiserror::Error` (see `Error` in `lib.rs` and
  `StoreError` in `store.rs`). `DeliverError` in `testing.rs` implements
  `Display` and `Error` by hand. Do not use it as a model. Each variant carries the context that makes its
  message actionable (a namespace, a path, a key). A variant that wraps another
  error keeps it in a `source` field. Mark a public error enum
  `#[non_exhaustive]` when new variants are likely, so adding one is not a
  breaking change. Don't add `anyhow`: a library returns typed errors.
- Framework diagnostics go through the [`tracing`](https://docs.rs/tracing) facade,
  not `println!`/`eprintln!`. Lifecycle and failure events use `error!`/`warn!`/`info!`
  with structured fields (`error = %e`, `%server`, …) rather than a `[ircbot]` text
  prefix. Raw IRC traffic (inbound and outbound) is logged at `trace!` on the
  `ircbot::protocol` target (`PROTOCOL_LOG_TARGET`) with a `dir = "recv"|"send"`
  field, so it is opt-in via the subscriber's filter. The crate installs no
  subscriber — that is the application's (and the examples') responsibility.

## Async & concurrency

This is a Tokio program; concurrency correctness is the heart of it. Honour the
patterns already established:

- **Never hold a lock across an `.await` point.** The canonical pattern here is to
  snapshot under a brief lock and release immediately:

  ```rust
  let current: Arc<Vec<HandlerEntry<T>>> = {
      let guard = handlers.read().unwrap_or_else(|e| e.into_inner());
      Arc::clone(&*guard)
  };
  ```

  The `Arc<RwLock<Arc<...>>>` (`HandlerSet`) shape is intentional: the outer `Arc`
  is for cheap cloning, the `RwLock` serialises writes, and the inner `Arc` lets a
  reader take a snapshot with one cheap clone. Preserve this when extending it.
- **Spawned tasks must be cleaned up.** The read loop aborts the keepalive and cron
  tasks and drops the write sender before returning, then awaits the write task. Any
  new long-lived task must be aborted/joined on teardown the same way.
- **Plugins run in their own tasks.** `plugin.rs` gives each plugin one Tokio
  task and a bounded queue. The handler entries that dispatch sees only put a
  message in the queue, so trigger matching, roles, ignore lists and cron stay in
  one place. Keep it so: a plugin handler must never run on the read loop. The
  handlers of the `#[bot]` itself still run in the dispatch loop.
- **Constructors do not connect.** `#[bot]` keeps its server, settings and
  plugins in a `BotSetup` (`setup.rs`), and only `main_loop` connects. The
  generated methods are thin forwarders: put new logic in `BotSetup`, not in the
  macro.
- **Use channels to serialise side effects.** All socket writes funnel through a
  single `mpsc::UnboundedSender<String>` drained by one write task that enforces
  token-bucket flood control. Don't write to the socket from multiple places.
- Use `tokio::select!` for racing the read loop against shutdown signals; use
  `oneshot` for one-time signalling (keepalive failure) and `AtomicBool` with
  `Ordering::Relaxed` for simple cross-task flags.
- Generic task/bot bounds are `T: Send + Sync + 'static`. Share owned state via
  `Arc<T>` and `Arc::clone` before moving into a spawned task.

## API design conventions

- **Builder pattern with `with_*` consuming setters** for optional configuration
  (`State::with_keepalive`, `with_flood_control` take `mut self` and return `Self`).
  A separate `TestContextBuilder` follows the same `self -> Self` style.
- **Accept flexible argument types at boundaries**: `impl Into<String>`,
  `impl AsRef<str>`, `impl IntoIterator<Item = impl Into<String>>`,
  `impl std::fmt::Display`. Convert to owned types once, inside.
- **Named constants for every magic value**, documented and often re-exported:
  `DEFAULT_KEEPALIVE_INTERVAL`, `DEFAULT_FLOOD_BURST`, `CMD_PREFIX`,
  `MAX_IRC_LINE`, `KEEPALIVE_TOKEN`. Don't inline literals that have meaning.
- `#[must_use]` on pure functions whose result must not be discarded
  (`check_trigger`, `glob_match`, `make_handler_set`, `message_text`).
- Keep internal-but-needed-by-macros surface in a `pub mod internal` and document
  it as such. Crate-private fields use `pub(crate)`.
- Re-export the public API flatly from `lib.rs` (`pub use bot::HandlerSet;` etc.)
  so users have one import surface.

## Security & input handling

This crate talks to a hostile network; treat all wire input as untrusted.

- **Sanitise before sending.** All outbound text passes through `sanitize()` to
  strip `\r`, `\n`, and `\0`, preventing IRC command injection. Any new send path
  must do the same. There is a regression test for this — keep it.
- **Respect protocol limits.** IRC lines are capped at 512 bytes; `make_messages`
  splits long output on UTF-8 boundaries (preferring word breaks). Don't emit raw
  unbounded strings.
- **No `unsafe`.** `ircbot/src/lib.rs` sets `#![forbid(unsafe_code)]`, so the
  compiler refuses it. Do not remove this attribute: find a safe way.
- Slicing strings by byte offset is only done where an invariant guarantees a char
  boundary, and that invariant is spelled out in a comment (see the ASCII-nick note
  in `check_trigger`).

## Testing

- **Unit tests live in a `#[cfg(test)] mod tests` at the bottom of the file**
  they cover (`context.rs`, `testing.rs`, `irc.rs`). Integration-style tests for the
  public API live under `ircbot/tests/`.
- **A new example needs `test = true` in its `[[example]]` entry** in
  `ircbot/Cargo.toml`. Without it, `cargo test` builds the example but does not run
  its unit tests.
- **One assertion concept per test, with a descriptive snake_case name** that reads
  as a sentence: `say_in_channel_sends_privmsg_to_channel`,
  `take_ctx_panics_on_second_call`. Group related tests with `// ── section ──`
  banner comments.
- **Test handlers without a network** using `ircbot::testing::TestContext`
  (`::channel`, `::private`, or `::builder()`), then assert on captured replies via
  `next_reply()` / `replies()`. New handler features should ship with this style of
  test.
- **Test the dispatch path with `ircbot::testing::TestBot`.** It sends a raw IRC
  line through `handle_message`, the same function that the read loop calls. Thus
  a `TestBot` test sees changes to trigger matching, role checks, and the
  generated argument wrappers. Put each new step between the read of a line and
  the handler call in `handle_message`. If you put it in the read loop, `TestBot`
  tests skip it.
- Use `#[tokio::test]` for async tests; `#[should_panic(expected = "...")]` to pin
  panic messages.
- Integration tests that need a real server are gated behind the `integration`
  feature and run single-threaded against a Dockerised ngIRCd.
- TLS is tested **without** Docker: `transport.rs` spins up an in-process rustls
  listener on loopback with a self-signed certificate generated by `rcgen` (a
  dev-dependency), so `cargo test --features tls` covers the real handshake, the
  trusted/untrusted split, and the `danger_accept_invalid_certs` escape hatch on
  any machine. Reach for this pattern rather than a container when what you need
  is a server that speaks a few lines of a protocol.

## Formatting & style

- **`rustfmt` defaults, no exceptions** — `cargo fmt --all --check` gates CI.
- `edition = "2021"` in both crates.
- Group imports `std` → external crates → `crate::` with blank lines between groups.
- Use the section-banner comment style already pervasive in the codebase to
  structure longer files:

  ```rust
  // ─── dispatch ────────────────────────────────────────────────────────────────
  ```

- Prefer `let ... else { return ...; }` and `if let` over deep nesting; use
  iterator combinators (`filter_map`, `map_or`, `unwrap_or_default`) the way the
  existing code does, but don't sacrifice readability for cleverness.
- Use inline format args (`format!("{nick}")`, `write!(f, "missing context: {ctx}")`)
  rather than positional `{}` with trailing arguments.

## Procedural-macro specifics (`ircbot-macros`)

- **Validate at compile time when you can.** The `#[on(cron = "...")]` arm parses
  the cron expression and timezone during macro expansion and `panic!`s with a
  long, example-rich message on error — failing the user's build instead of their
  running bot. Prefer this kind of early, friendly failure.
- Generated code refers to the user-facing crate by its absolute path
  (`ircbot::Trigger`, `ircbot::HandlerEntry`, `std::boxed::Box`) so it works
  regardless of the caller's imports.
- Keep parsing robust: custom `syn::parse::Parse` impls for attribute args, and
  graceful fallbacks (`.unwrap_or(...)`) rather than hard failures on optional bits.
- Document macro behaviour in the shared `docs/*.md` files (which are doc-included),
  not only in code comments.

## Dependencies

- Keep the dependency tree small and the surface minimal (`irc-proto` is pulled in
  with `default-features = false`). `cargo audit` runs in CI, and Dependabot is
  configured — prefer well-maintained crates and avoid adding new dependencies for
  things the std library or an existing dep already covers.
- `tracing` is the single sanctioned logging dependency: the library depends only
  on the lightweight facade and emits events; it never pulls in a subscriber.
  `tracing-subscriber` is a **dev-dependency** only (used by the examples). Choosing
  and installing a subscriber is the downstream application's job.
- The crate has no platform-specific code. If one is necessary, gate the
  dependency (`[target.'cfg(unix)'.dependencies]`) and the code
  (`#[cfg(unix)]`), and document the fallback for other platforms.
- TLS is optional, behind the non-default `tls` feature (`tokio-rustls` +
  `rustls-native-certs`), so a plaintext-only bot pays nothing for it.
- Persistence is optional, behind the non-default `store` feature (`rusqlite`
  with `bundled` and `hooks`, `serde`, `serde_json`). The store keeps its own
  tables under the internal namespace `_ircbot`, with versioned steps in
  `INTERNAL_MIGRATIONS`: add new steps at the end, never change an old one. The `store` module re-exports `rusqlite` and gives its
  `Connection` to callers, so a major `rusqlite` update is a breaking change.
- Every change must compile, lint, test, and document **both** without features
  and with `tls` and `store`. `ircbot-plugins` turns on `store`, and Cargo joins
  the features of all packages in one build, so the run without features leaves
  it out with `--exclude ircbot-plugins`. CI runs both:

  ```sh
  cargo clippy --workspace --all-targets --features tls,store -- -D warnings
  cargo test --workspace --features tls,store
  RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --workspace --features tls,store
  ```

  Two traps: an intra-doc link to a `#[cfg(feature = "…")]` item breaks the
  no-feature doc build (write it as a plain code span), and a `pub(crate)` helper
  used only by a feature path is dead code without the feature.
- `tokio-rustls` deliberately uses `default-features = false` with the `ring`
  provider rather than the default `aws_lc_rs`. `ring` builds without cmake and
  a C toolchain, which matters for a library whose users control their own build
  environment. Don't "tidy" this back to default features.
- The `tls-post-quantum` feature selects the `aws_lc_rs` provider, because `ring`
  does not have the key exchange X25519MLKEM768. It is a separate feature, so a bot
  with `tls` alone does not build `aws-lc-rs`. `crypto_provider` in `server.rs`
  makes the selection.
- The crate never installs rustls' process-global `CryptoProvider`. Choosing one
  belongs to the application; a library that installs it behind the caller's back
  breaks an application that wanted a different provider. The provider is passed
  explicitly to `ClientConfig::builder_with_provider` instead.
