# ircbot

[![ircbot on crates.io](https://img.shields.io/crates/v/ircbot.svg)](https://crates.io/crates/ircbot)
[![ircbot-macros on crates.io](https://img.shields.io/crates/v/ircbot-macros.svg)](https://crates.io/crates/ircbot-macros)
[![docs.rs](https://docs.rs/ircbot/badge.svg)](https://docs.rs/ircbot)

An async IRC bot framework for Rust powered by [Tokio](https://tokio.rs/) and procedural macros.

```rust,ignore
use ircbot::{bot, Context, User, Result};

#[bot]
impl MyBot {
    #[command("ping")]
    async fn ping(&self, ctx: Context) -> Result {
        ctx.reply("Pong!")
    }

    // Typed args: the words after `!add` are parsed into `a` and `b`.
    #[command("add")]
    async fn add(&self, ctx: Context, a: i64, b: i64) -> Result {
        ctx.reply(a + b)
    }

    #[on(message = "you are *")]
    async fn praise_me(&self, ctx: Context) -> Result {
        ctx.say("Correct.")
    }

    #[on(event = "JOIN")]
    async fn welcome(&self, ctx: Context, user: User) -> Result {
        ctx.say(format!("Welcome, {}!", user.nick))
    }

    #[on(cron = "0 0 9 * * MON-FRI", target = "#general")]
    async fn morning(&self, ctx: Context) -> Result {
        ctx.say("Good morning!")
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    MyBot::new("mybot", "localhost:6667", ["general"])
        .main_loop()
        .await
}
```

## Highlights

- **Proc-macro API** — annotate methods with `#[command]` or `#[on]`; `#[bot]` wires everything up.
- **Plugins** — `#[plugin]` makes a set of handlers with its own state; `.plugin(..)` adds it to a bot, and each plugin runs in its own task. See [Plugins](#plugins).
- **Typed state** — `#[bot(state = MyState)]` adds a `pub state` field your handlers can read; mutate it through interior mutability (`Mutex`/atomics). `MyBot::new_with_state(…, state)` starts the bot from a state you built, for example one that opens a database. Add `no_default` (`#[bot(state = MyState, no_default)]`) when the state has no `Default`. See `examples/stateful_bot.rs`, and `examples/sqlite_bot.rs` for a state that keeps its data in the store (see [Persistence](#persistence)).
- **Flexible triggers** — commands (`!ping`), glob patterns (`"you are *"`), raw IRC events, mention detection, `/me` actions and CTCP commands, cron schedules — all with optional target-channel and regex filters. CTCP messages reach only the `action` and `ctcp` triggers, never the text triggers.
- **Typed command arguments** — declare `async fn add(&self, ctx: Context, a: i64, b: i64)` and the words after `!add` are parsed into the parameters (`FromStr` types, a trailing `String`/`Vec`, `Option<T>`); on bad input the bot replies with a generated usage string.
- **Reply helpers** — `ctx.reply()`, `ctx.say()`, `ctx.action()`, `ctx.notice()`, `ctx.whisper()`.
- **Channel control** — `ctx.join()` and `ctx.part()` to make the bot enter or leave channels from a handler.
- **Channel modes** — `ctx.mode("+o", ["alice"])` changes the modes of the channel, and refuses an argument that would change the meaning of the line.
- **Raw escape hatch** — `ctx.raw()` sends any IRC line the helpers don't wrap (`INVITE`, `WHOIS`, …), still sanitized. `ctx.params()` reads the parameters of any message, for example a numeric.
- **Moderation** — `ctx.set_topic()` and `ctx.kick()` act on the channel the message arrived in.
- **Access control** — define roles with `.with_role("admin", ["*!*@trusted.host"])` (hostmask) or `.with_role("admin", Role::account(["alice"]))` (services account, with IRCv3 `account-tag`), and gate commands with `#[command("op", role = "admin")]`; unauthorized senders are silently ignored.
- **Ignore list** — `.with_ignore(["*!*@spam.example", "otherbot!*@*"])` drops a message from a matching sender before any trigger, and answers no CTCP for it.
- **Channel or query** — `scope = "channel"` or `scope = "private"` limits a handler to one kind of target, so an administrative command can stay out of the channel.
- **No self-replies** — the messages of the bot itself do not reach handlers; a handler that needs them uses `#[on(event = "JOIN", include_self)]`.
- **Message accessors** — `ctx.nick()`, `ctx.is_from_self()`, `ctx.mentions_me()` to inspect who sent a message and what it says.
- **Formatting codes** — triggers match the text without the IRC bold, colour, and italic codes, and the captures carry it without them; `#[on(..., raw)]` keeps them. `ctx.plain_text()` and `ircbot::format::strip()` strip any text.
- **Keepalive & auto-reconnect** — periodic `PING`/`PONG` monitoring; reconnects and re-joins on drop. The bot retries until it is connected again, and each failed attempt doubles the delay, from 5 seconds up to 5 minutes (`.with_reconnect(delay, max_delay)`). A server that accepts the connection and then closes it, as a reconnect throttle does, counts as a failed attempt too. If the configured nick is already in use, the bot automatically retries with a suffixed alternative (`bot`, `bot_`, …).
- **Authentication** — SASL `PLAIN` and `EXTERNAL` (CertFP) during registration, a `PASS` server password, and IRCv3 capability negotiation. A rejected login fails the connection instead of continuing unauthenticated.
- **Persistence** (optional) — the `store` feature keeps bot data in one SQLite file: typed key/value data, SQL access, and versioned schema migrations for each part of the bot.
- **TLS** (optional) — `Server::tls("irc.libera.chat:6697")` behind the `tls` feature, with certificate verification against the platform root store, private-CA and self-signed support, and client certificates for CertFP.
- **Flood protection** — token-bucket rate limiter (default: burst 4, 1 msg / 500 ms).
- **Auto message splitting** — long messages are word-wrapped and split within the 512-byte IRC limit.
- **Output sanitization** — `\r`, `\n`, `\0` stripped from every outgoing message.
- **Unit-testable** — `ircbot::testing::TestContext` lets you test handlers without a live server, and `ircbot::testing::TestBot` sends a raw IRC line through the real trigger matching and argument parsing.
- **Structured logging** — diagnostics are emitted through [`tracing`](https://docs.rs/tracing); you pick the subscriber, level, and format. Raw IRC traffic is available opt-in on the `ircbot::protocol` target.

Full API reference: **[docs.rs/ircbot](https://docs.rs/ircbot)**

## Getting started

```toml
[dependencies]
ircbot = "0.8"
tokio  = { version = "1", features = ["full"] }
```

See the [`basic_bot` example](ircbot/examples/basic_bot.rs) and the [docs](https://docs.rs/ircbot) for the complete API, testing helpers, and lower-level `State` / `internal` APIs.

## Authentication

Most networks want a bot to identify itself. The credentials live on `Server`,
because the handshake needs them before the bot exists:

```rust,ignore
use ircbot::Server;

MyBot::new(
    "mybot",
    Server::tls("irc.libera.chat:6697").with_sasl_plain("mybot", &password),
    ["rust"],
)
```

The bot authenticates during registration, before it joins a channel. It is
therefore already identified when it arrives, which is what `+r` channels
require and what earns the account its cloak.

Three methods are available:

- `with_sasl_plain(account, password)` — an account name and a password. The
  password travels in a reversible encoding, so use it only over TLS.
- `with_sasl_external()` — the server reads the account from the TLS client
  certificate (CertFP), and no password is sent. Set the certificate with
  `Server::tls(..).with_client_cert_pem(..)`, and register its fingerprint with
  the network first.
- `with_password(password)` — a server password (`PASS`). This authenticates to
  the server itself, not to its services.

**A failed SASL exchange fails the connection.** If the network offers no SASL,
or rejects the credentials, `connect` returns an error. The bot does not
continue unauthenticated: a bot that loses its identity without saying so is the
fault SASL exists to prevent.

`with_capabilities` asks for further IRCv3 capabilities, for example
`server-time` or `multi-prefix`. The framework requests the ones the server
advertises and skips the rest. It does not interpret them itself — what they
change reaches handlers on the raw message.

A bot with no credentials sends the same bare `NICK`/`USER` handshake as before,
and no `CAP` line at all.

## TLS

TLS is behind the optional `tls` feature, which pulls in
[rustls](https://github.com/rustls/rustls):

```toml
[dependencies]
ircbot = { version = "0.8", features = ["tls"] }
```

The second argument to `new` is the server, and it decides the transport. A bare
`"host:port"` string connects in plaintext; `Server::tls` connects over TLS,
verifying the certificate against the platform's root store:

```rust,ignore
use ircbot::Server;

MyBot::new("mybot", Server::tls("irc.libera.chat:6697"), ["rust"])
    .main_loop()
    .await
```

The transport is never inferred from the port number, so a misconfigured port
cannot silently downgrade the connection to plaintext.

For a network with a private CA or a self-signed certificate, trust that
certificate specifically rather than turning verification off:

```rust,ignore
Server::tls("irc.internal.example:6697")
    .with_extra_root_pem(std::fs::read("ca.pem")?)
```

`with_client_cert_pem` presents a client certificate for CertFP, which
`with_sasl_external` then authenticates with. `with_sni` overrides the verified
hostname when connecting by IP.
`danger_accept_invalid_certs` disables verification entirely — it is meant for a
development server on `localhost`, leaves the connection unauthenticated, and
logs a warning on every connect.

### Post-quantum key exchange

An attacker can record traffic today and decrypt it later with a quantum computer.
The optional `tls-post-quantum` feature adds the key exchange X25519MLKEM768, which
protects a connection from that attack:

```toml
[dependencies]
ircbot = { version = "0.8", features = ["tls-post-quantum"] }
```

The feature turns on `tls` and needs no change to the code of the bot. If a server
does not support X25519MLKEM768, the connection uses a different key exchange. The
feature uses the `aws-lc-rs` library in place of `ring`, so the build takes more time.

## Plugins

A bot can use plugins. A plugin is a set of handlers with its own state, made
with `#[plugin]`. The `plugin` method of a `#[bot]` adds it:

```rust,ignore
use ircbot::{bot, plugin, Context, Result};

#[plugin(name = "greeter")]
impl Greeter {
    #[command("hello")]
    async fn hello(&self, ctx: Context) -> Result {
        ctx.reply("hello!")
    }
}

#[bot]
impl MyBot {}   // a bot can also have its own handlers

MyBot::new("mybot", "irc.example.net:6667", ["rust"])
    .plugin(Greeter)
    .plugin(Counter::from_state(CounterState::default()))
    .main_loop()
    .await
```

`with_help()` turns on a built-in `!help`. It lists the commands of the bot
and its plugins that the sender can use, and `!help <command>` shows the usage
and the first line of the doc comment of the handler.

`main_loop` checks the bot and its plugins before it connects. It refuses two
plugins with the same name, a command that two of them have (the bot itself
included), and a command whose role no `with_role` defines.

The [`ircbot-plugins`](https://crates.io/crates/ircbot-plugins) crate has
standard plugins: `seen`, `notify` and `ops`.

The handlers of the bot itself run in the dispatch loop. Each plugin runs in
its own task, with a queue. A slow plugin does not delay the others, a panic
in a plugin is logged and does not stop the bot, and each plugin gets its
messages in order. A reply that a plugin sends after the connection is lost
does not reach the server, also after the bot reconnects. See the
[`plugin` module docs](https://docs.rs/ircbot/latest/ircbot/plugin/) for the
details and the reason.

## Persistence

The optional `store` feature keeps bot data in one SQLite file. It pulls in
[rusqlite](https://github.com/rusqlite/rusqlite), `serde` and `serde_json`, and
builds SQLite from source, so a bot needs no system SQLite library:

```toml
[dependencies]
ircbot = { version = "0.8", features = ["store"] }
```

A `Store` is the open database. Each part of the bot gets its own `Namespace`.
A namespace keeps typed key/value data as JSON, through
[serde](https://serde.rs), with no schema:

```rust,ignore
use ircbot::store::Store;

let store = Store::open("bot.db")?;
let karma = store.namespace("karma")?;
karma.set("alice", &3_i64).await?;
let score: Option<i64> = karma.get("alice").await?;
```

For relational data, a namespace also runs SQL and applies its own schema
migrations. Each call runs on Tokio's blocking pool:

```rust,ignore
let quotes = store.namespace("quotes")?;
quotes.migrate(&["CREATE TABLE quotes_quote (id INTEGER PRIMARY KEY, text TEXT NOT NULL)"]).await?;

let count: i64 = quotes
    .sql(|conn| conn.query_row("SELECT count(*) FROM quotes_quote", [], |row| row.get(0)))
    .await?;
```

Put the namespace in the bot state with `#[bot(state = MyState, no_default)]`,
and start the bot with `new_with_state`. See the
[`store` module docs](https://docs.rs/ircbot/latest/ircbot/store/) for the
naming rules and how migrations work. The
[`sqlite_bot` example](ircbot/examples/sqlite_bot.rs) is a complete bot that uses
the store.

## Logging

The framework emits structured [`tracing`](https://docs.rs/tracing) events and
installs no subscriber of its own, so verbosity, format, and destination are
yours to configure. Raw IRC traffic is available opt-in on the `ircbot::protocol`
target.

See the [`logging` module docs](https://docs.rs/ircbot/latest/ircbot/logging/)
for subscriber setup and the raw-protocol opt-in.

## License

MIT

## AI Disclaimer

This project was written primarily by AI, orchestrated, supervised and reviewed by a human (me).
Feel free to use any AI tool for contributions to this project.
