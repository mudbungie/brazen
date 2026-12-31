# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims to
follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is hand-authored: it is the deliberate, human-readable record of what
each release ships. `release-plz` prepends future versions above the entries
below — see the "Releasing" section of the README.

## [Unreleased]

## [0.0.27](https://github.com/mudbungie/brazen/compare/v0.0.26...v0.0.27) - 2026-12-31

### Changes

- The lockfile moves past serde_json's advisories (RUSTSEC-2026-0649, -0650, -0659): cargo audit holds release PR #25 (v0.0.27) [bl-f7bc]
- Reasoning requests ask Anthropic for readable thinking (display: summarized); Claude 5+ default to omitted [bl-b48e]

## [0.0.26](https://github.com/mudbungie/brazen/compare/v0.0.25...v0.0.26) - 2026-12-03

### Changes

- HTTPS key exchange is post-quantum: rustls on aws-lc-rs, X25519MLKEM768 offered first, ring gone [bl-f02a]

## [0.0.25](https://github.com/mudbungie/brazen/compare/v0.0.24...v0.0.25) - 2026-11-21

### Changes

- A token endpoint's refusal is printed in its own words, and a row can say its token endpoint takes a JSON body [bl-103b]

## [0.0.24](https://github.com/mudbungie/brazen/compare/v0.0.23...v0.0.24) - 2026-11-20

### Changes

- Pasted-code sign-in: an oauth row with no device endpoint is signed in from any browser anywhere, in two command lines (--login prints the URL, --login --code finishes) [bl-2764]

## [0.0.23](https://github.com/mudbungie/brazen/compare/v0.0.22...v0.0.23) - 2026-11-18

### Changes

- curate the 0.0.21 changelog entry: one line per user-visible change, dump merged into the hand-authored line [bl-f3d1]
- Envelope mode: bz takes its command line as one JSON object on stdin and refuses every flag a far caller may not send [bl-216d]

## [0.0.22](https://github.com/mudbungie/brazen/compare/v0.0.21...v0.0.22) - 2026-11-18

### Changes

- The ChatGPT row's model listing omits the newest models: its discovery pin sits below every release, and the backend now gates new models on a minimum client version [bl-6e28]

## [0.0.21](https://github.com/mudbungie/brazen/compare/v0.0.20...v0.0.21) - 2026-11-18

### Added

- `header_commands` provider-row key: header name → argv; the command's trimmed stdout is the header value on every request the row makes, and the same-named `beta_headers` entry stands when the command yields nothing — for a value another tool owns, such as an installed CLI's version in `user-agent` [bl-0839]

### Changed

- dependencies: rustix 1.1.6 (RUSTSEC-2026-0486) [bl-93f9]
- the macOS release binaries and CI build on `macos-15`; GitHub retired the `macos-14` runners on 2026-11-02 [bl-93f9]

## [0.0.20](https://github.com/mudbungie/brazen/compare/v0.0.19...v0.0.20) - 2026-10-22

### Changes

- curate the 0.0.19 changelog entry: one line per user-visible change, dump merged into the hand-authored lines [bl-af04]

## [0.0.19](https://github.com/mudbungie/brazen/compare/v0.0.18...v0.0.19) - 2026-10-22

### Added

- image OUTPUT (model-returned images): a canonical `Image` content kind and `image_delta`, decoded from Google `inlineData` parts and the OpenAI Responses `image_generation_call` item; the text and pretty sinks write `./bz-<sha256[..12]>.<ext>` and name the path on stderr, `--json` carries the base64 [bl-0987, bl-669b, bl-c851, bl-490e, bl-d48a]
- `--image` knob (env `BRAZEN_IMAGE`, file `image`): Google `responseModalities`, the Responses `image_generation` tool, a loud reject on every other dialect; `--list-providers` gains the `image` tuning fact [bl-842b]
- provider-typed tools (`{"type":"image_generation"}`, …) project verbatim; the provider tool `name` is optional [bl-83b4]
- `google_cloudcode` protocol: the `google_genai` body and chunk in the Cloud Code `{model,request}` / `{response}` envelope, with a POST + name-keyed `--list-models` [bl-29f5, bl-885e]
- `client_secret` oauth row field, sent on every grant — what the Google sign-in recipe (the Antigravity client, `specs/auth.md` §11) needs [bl-a133, bl-cbd4]
- `bz --login` with no `--provider` lists the sign-in catalog (every row carrying an oauth block, built-in or yours) in the `--list-providers` shapes, exit 0 — was a 78 [bl-6feb]
- `thinking_tokens` is its own usage counter where the provider serves the split; `output_tokens` excludes it by default and `--usage-fold-thinking` (env `BRAZEN_USAGE_FOLD_THINKING`, file `usage_fold_thinking`) folds it back in [bl-2042]

### Changed

- the built-in provider rows are presets, not routing: a bare `bz "q"`, a model prefix, and `--list-providers` now reach only the ROUTING TABLE — rows you declared in config plus built-in rows you hold a credential for (`bz --login`, the vendor env var, `--api-key`); an untouched preset is still reachable by `--provider`. A fresh install with nothing held exits 78 "no provider resolved" (was 77 on `anthropic`). `ollama`/`claude-code` need a `[[provider]] name = "…"` line or `--provider` to be in the table [bl-6feb]
- `auth = "bearer"` / `"oauth2"` rows need no `api_header`: resolution supplies `Authorization: Bearer`; `openai`, `openai-responses` and `mistral` discover `OPENAI_API_KEY` / `MISTRAL_API_KEY` as ambient credentials like `anthropic` does `ANTHROPIC_API_KEY` [bl-6feb]
- one output-cap floor (`budget + 4096`) for every thinking-budget dialect, and an absent cap is filled from the served `max_output_tokens` — fixes the Claude-via-Cloud-Code 400 and Gemini truncation under `--reasoning` [bl-0aa3]
- image edit replay: Google's `thoughtSignature` on a returned image part is dropped by design (not load-bearing) [bl-739a]
- dependencies: rustls 0.23.46, rustls-webpki 0.103.16, webpki-roots / webpki-root-certs 1.0.10 (RUSTSEC-2026-0285/0346/0348/0349/0381/0382/0383) [bl-e47b]

### Removed

- the built-in `google` API-key provider row (free-tier quota 0, every call 429; agents kept picking it over the working `antigravity` row): bare `-m gemini-*` no longer routes anywhere, and an operator who wants the row adds it to config; the `google_generative_ai` protocol is unchanged [bl-d0bf]

## [0.0.18](https://github.com/mudbungie/brazen/compare/v0.0.17...v0.0.18) - 2026-09-06

### Changes

- the OpenAI dialects send no prompt_cache_key: a byte-identical append-only ladder read 0 cached tokens on gpt steps 3 and 4 while the same ladder held ~13k on every claude step [bl-8b47]

## [0.0.17](https://github.com/mudbungie/brazen/compare/v0.0.16...v0.0.17) - 2026-09-06

### Changes

- the ingress masquerade can only be routed by model string, so an OAuth row sharing a family with a keyless row is unreachable from --serve [bl-e809]

## [0.0.16](https://github.com/mudbungie/brazen/compare/v0.0.15...v0.0.16) - 2026-09-06

### Changes

- bz --serve 400s on stream_options, which the OpenAI SDK sends on every stream: no SDK-built harness can use the masquerade [bl-0f80]

## [0.0.15](https://github.com/mudbungie/brazen/compare/v0.0.14...v0.0.15) - 2026-09-06

### Changes

- bz cannot borrow the Codex CLI's sign-in: the openai-chatgpt row has no ambient source, so a stale bz --login token refuses every ChatGPT request while codex itself is signed in [bl-ee04]

## [0.0.14](https://github.com/mudbungie/brazen/compare/v0.0.13...v0.0.14) - 2026-09-04

### Changes

- Cargo.toml packages by an exclude denylist: a missing entry costs an unrecallable publication — declare an include allowlist instead [bl-e087]

## [0.0.13](https://github.com/mudbungie/brazen/compare/v0.0.12...v0.0.13) - 2026-09-04

### Changes

- a provider row may state the context window its list does not serve, and that window rides the Usage event like a served one [bl-c655]

## [0.0.12](https://github.com/mudbungie/brazen/compare/v0.0.11...v0.0.12) - 2026-09-04

### Changes

- publish per-row capability declines (tools, multi-turn) on the read surface [bl-5053]

## [0.0.11](https://github.com/mudbungie/brazen/compare/v0.0.10...v0.0.11) - 2026-09-04

### Changes

- the release PR is merged by a hand: an auto-merge job for the release PR, derived for this repository's token topology [bl-9d21]

## [0.0.10](https://github.com/mudbungie/brazen/compare/v0.0.9...v0.0.10) - 2026-09-04

### Changes

- canonical Usage counters are not disjoint: the cached slice is INSIDE the prompt counter on openai/openai_responses/google_genai, and nothing on the event says so [bl-d192]
- ollama_chat sends no options.num_ctx, and a body_defaults options object beside a typed cap is dropped whole [bl-f19d]

## [0.0.9](https://github.com/mudbungie/brazen/compare/v0.0.8...v0.0.9) - 2026-09-03

### Changes

- Merge remote-tracking branch 'origin/main'
- report the model's context window in-band: an additive context_window field on the Usage event, so a harness that makes no model-list call can divide the counters it already records by the window they fill [bl-fb0c]

### Changes

- report the model's context window in-band: the resolved row's
  `context_window` is stamped onto every `usage` event, so a consumer that runs
  no `--list-models` call gets the denominator for the counters it already
  records on the stream it already reads. Additive under `v=1` and omitted (not
  `null`) when the row states no window — a window-less stream is byte-identical
  to the pre-window shape [bl-fb0c]

## [0.0.8](https://github.com/mudbungie/brazen/compare/v0.0.7...v0.0.8) - 2026-09-03

### Changes

- openai-chatgpt has no seat-independent sign-in: implement the Codex device flow (custom, not RFC 8628) and project the device capability as a --list-providers column [bl-6680]

### Changes

- the built-in `openai-chatgpt` row can now be signed in **without a browser**.
  `bz --login --provider openai-chatgpt` (no `--browser`) prints a short code and
  a URL you can open on any device while `bz` polls on the machine you ran it on
  — the flow to use when `bz` runs somewhere you are not sitting. It speaks
  OpenAI's own device-code wire, which is not RFC 8628, so the row declares
  `device = { url = "https://auth.openai.com", style = "codex" }` and the variant
  derives every endpoint from that one base. A workspace with device-code login
  disabled in its security settings is refused by the provider, and brazen prints
  the provider's own refusal verbatim [bl-6680]

- **breaking (config):** `[provider.oauth]`'s `device_url = "…"` is now
  `device = { url = "…", style = "rfc8628" | "codex" }`. `style` defaults to
  `rfc8628`, so an existing endpoint moves by nesting it — the endpoint and the
  wire spoken at it now have one home instead of a URL that silently implied a
  grammar. No built-in row used `device_url` [bl-6680]

- `--list-providers` gains a `device` column (`--json` included) naming the
  headless sign-in a row serves — `rfc8628`, `codex`, or `-` for a row that can
  only be signed in with `--browser`. It carries the flow STYLE rather than a
  bool, because a host above brazen branches its own login on the value [bl-6680]

## [0.0.7](https://github.com/mudbungie/brazen/compare/v0.0.6...v0.0.7) - 2026-09-01

### Changes

- publish per-row effort/priority tuning capability as --list-providers columns [bl-50a5]
- lift service_tier as the fifth canonical knob: priority processing is request shaping, not an extra-valve key [bl-fbb0]

### Changes

- `--list-providers` publishes each row's tuning capability: `effort`/`priority`
  booleans under `--json`, one `tuning` column in the text table, computed from
  the dialect's `Protocol::tuning()` and the row's `unsupported_body_keys` [bl-50a5]

- lift `service_tier` as the fifth canonical knob — `--tier priority|standard`,
  `BRAZEN_TIER`, config `service_tier`; projected per dialect (OpenAI
  `"priority"`/`"default"`, Anthropic `"auto"`/`"standard_only"`, narrowed on
  Google/Ollama/claude-code), declinable via `unsupported_body_keys` [bl-fbb0]

## [0.0.6](https://github.com/mudbungie/brazen/compare/v0.0.5...v0.0.6) - 2026-08-16

### Changes

- bz --login is unreachable on a default install: ship the oauth2 row (auth §10.5's deferred decision, now ruled) [bl-77fa]
- claude-code session misbehaves even with the same provider that works via the API — diagnose protocol gap vs limitation [bl-68ad]
- -f media-detection: attach images/PDFs from the CLI [bl-b8ef]
- live fuzz missing-instructions + missing-store now return 200 — first real run of the un-SKIPped suite [bl-30b0]
- model-discretion cases have no in-code marker — release gate cannot auto-retry them [bl-959b]
- live openai suite provider name is hardcoded — mismatched local cred row makes the whole suite SKIP [bl-365f]
- Wire the live + fuzz suites into a release gate [bl-3dc4]
- openai_chat has no reasoning decode — --thinking is silently always empty [bl-b68b]
- Design an explicit release process — deliverable: specs/release.md [bl-ee5d]
- Split openai_responses/encode.rs — at exactly 300/300, no headroom [bl-2704]
- `-f -` reads stdin as a content-attach part — the portable, conventional spelling for the `-f /dev/stdin` trick that already works [bl-1adb]

## [0.0.5](https://github.com/mudbungie/brazen/compare/v0.0.4...v0.0.5) - 2026-07-28

### Changes

- openai_responses never requests reasoning summary — --thinking shows nothing [bl-f90e]
- expand brazen-head namesake blockquote [bl-e2e3]
- ollama_chat protocol rejects tool_result content — 'user accepts only text content' [bl-fba7]

## [0.0.4](https://github.com/mudbungie/brazen/compare/v0.0.3...v0.0.4) - 2026-07-24

### Added

- **Operator-selectable transport: `[provider.transport]` (bl-a0ea).** A provider row may hand
  its entire HTTP round-trip to a program the operator supplies, so an operator whose upstream
  requires a particular HTTP/TLS wire identity can own the stack while keeping brazen's
  encode → auth → decode pipeline, exit codes and single-shot guarantee. The new spec
  `specs/transport.md` names the two conformance layers this rests on — **application-wire**
  (the `WireRequest`) versus **transport-wire** (what the server observes: generated headers,
  casing/order, framing, ALPN, the TLS ClientHello) — and rules that equality at one never
  implies the other, so "wire-identical" must name a layer.

  - The delegate speaks **HTTP itself over stdio**: one whole HTTP/1.1 request message in
    (absolute-form target, `wire.headers` verbatim, nothing synthesized, body framed by stdin
    EOF), one whole response message out, streamed. Timeouts ride the environment
    (`BZ_TRANSPORT_{CONNECT,RESPONSE,IDLE}_TIMEOUT`); cancellation is the kill brazen already
    performs; credentials never touch argv, env or a temp file.
  - **Not a new transport kind:** `ExecSpec` gains an `envelope` (`Body` = the child is the
    provider, the claude-code path; `Http` = the child is the transport), so `WireRequest` grows
    no second subprocess field and a row can never be both — `exec` alongside
    `[provider.transport]` is a resolve-time config error (78).
  - **One stamp home.** `ResolvedConfig::stamp_transport` replaces the bare timeout stamping
    at every site (the shared generation tail, `--list-models`, `--count-tokens`), so a row's
    transport reaches every request by construction; the silent OAuth refresh inherits it from
    the data request's wire, as it already did the timeouts.
  - **A two-layer conformance harness** (`tests/transport_conformance.rs`,
    `tests/transport_failures.rs`) proves the layers separately against captured references:
    identical application requests through two stacks produce **different** transport wires;
    each stack's observed HTTP head is pinned to a committed capture; and the JA3-form
    ClientHello instrument shows brazen's own rustls hello **is not even stable connection to
    connection** (rustls shuffles extension order), which is why matching a reference client
    in-tree was never possible. Every failure path — spawn, no status line, dead child,
    truncation, silence-budget kill, and a 429 with `retry-after` — is asserted through the real
    binary and exit table. `examples/stdio_transport.rs` is the reference delegate.
  - **Severable:** no shipped row sets it, no vendor identity is compiled in, and deleting the
    block deletes the capability.

### Fixed

- **A bad `[[provider]]` row now names the key it could not place (bl-50af).** The overloaded
  `provider` key (a string selects a provider, an array-of-tables defines rows) was dispatched
  with `serde(untagged)`, which buffers the value and throws away the losing arm's error — so
  *every* row-level problem collapsed to `data did not match any variant of untagged enum
  ProviderField` at line 1 column 1. A valid config parsed by a `bz` too old to model one of
  its keys reported exactly the same text, which read as "your config is broken" rather than
  "upgrade". Dispatch is now a visitor on the value's shape (`visit_str` ⇄ selector,
  `visit_seq` ⇄ rows), so the row's own error survives with its span: ``unknown field
  `bas_url`, expected one of `name`, `base_url`, …`` at the offending line. It also takes
  serde's private `Content` re-encoding out of the config parse path, so the parse no longer
  depends on that internal staying put across a dependency bump — the failure mode that made
  a lockfile-free `cargo install brazen` suspect. Config compatibility is unchanged; only the
  diagnostic is.

- **A killed subprocess child no longer waits on its own grandchildren (bl-a0ea).** The exec
  transport joined the stderr-draining thread on every reap, including the silence-budget kill
  — but a killed child's stderr pipe can still be held open by a process it spawned, so the
  kill blocked until that grandchild exited and the budget bounded nothing. The stderr text is
  read only on the clean-EOF path (the only path that uses it), so the kill path now detaches.

### Removed

- **`[ingress].dialect` config key — deleted (bl-09c6). BREAKING config change.**
  Since ingress wave 3 the `--serve` route path picks the codec (`POST /v1/messages` →
  `anthropic_messages`, `POST /v1/chat/completions` → `openai_chat`), so the field's only
  remaining job was decorating errors on surfaces no path owns (unknown routes, malformed
  HTTP). But a client on an unknown route is unknown *by definition* — a config value
  can't know its dialect, so the field recorded a guess, not a fact, and a required key
  with no real consumer is unneeded surface. The routeless envelope is now **fixed to
  `openai_chat`**, a §8-style narrowing exactly mirroring the `GET /v1/models` one (where
  the path can't signal, pick one shape and document why). The one-shot filter path was
  never affected — it names its dialect with `--in`, not this key. The `[ingress]` table
  is `deny_unknown_fields`, so a stale `dialect = "..."` now fails LOUDLY at parse (a
  config error, the migration signal); drop the line. `--serve` still requires the
  `[ingress]` table itself (the deliberate opt-in) — only the `dialect` requirement is
  gone. Pre-release, so the hard break is accepted and intended.

### Added

- **Generic support for operator-owned direct-HTTP recipes that borrow ambient OAuth state
  (bl-95fa).** Provider rows may now set `generation_query = [[key, value], …]`; the shared
  encoded/raw generation tail percent-encodes it after the protocol-owned path (`?` or `&`),
  with an empty default that leaves all existing requests unchanged. Credential fetch now
  preserves provenance: fresh ambient OAuth credentials may authenticate, but expired borrowed
  credentials return Auth/77 without refresh or persistence; credentials in brazen's own store
  retain silent refresh. A scrubbed Claude Code 2.1.217 first-request fixture locks the generic
  private-recipe composition (`anthropic_messages` + `--raw=in`) at application-wire level only;
  no provider/profile/default row was added, and transport/TLS identity remains out of scope.

- **The `claude-code` provider: the installed Claude Code CLI as a pure model
  pass-through (bl-b0b6, `specs/claude-code.md`).** A new EXEC transport kind —
  `WireRequest.exec: Option<ExecSpec>` routes the native transport to a subprocess
  spawn (body → child stdin, child stdout → the body stream, the silence budget
  kills a stalled child, always reaped) — plus a `claude_code` protocol mapping the
  canonical request onto the pinned `claude -p --output-format stream-json` argv
  (every native behavior suppressed: no settings/CLAUDE.md/hooks/tools/MCP/skills/
  session persistence) and delegating the stream's wrapped Messages SSE payloads to
  the existing `anthropic_messages` decoder. Ships as a keyless defaults row
  (`exec = "claude"` substitutes for `base_url`; the CLI carries its own OAuth), so
  an Anthropic-family generation needs no API key. `Protocol::models_shape` is now
  `Option<ModelsShape>`: `claude_code` declines `--list-models` with a crisp 78
  (learn-on-success fills the cache forward). Golden fixtures are real captured
  streams (claude v2.1.217), including the logged-out run (exit 77, never a hang).

- **Ingress wave 3: the native `POST /v1/messages` route under `bz --serve` (bl-8ec6).**
  Routing + envelope-at-the-edge only — the path IS the dialect signal, no new config:
  `POST /v1/messages` (and any subpath, for the 404) selects the `anthropic_messages`
  codec, `POST /v1/chat/completions` stays `openai_chat`, and one listener now serves
  both ecosystems at once — a real Anthropic SDK points its `base_url` at `bz --serve`
  and works with zero config change (supersedes wave 2's routing narrowing). Dialect
  resolution happens before the bearer gate, so every HTTP-layer error on the native
  surface — 401, 404, decode 400, carried upstream statuses — wears Anthropic's
  `{"type":"error","error":{"type","message"}}` envelope, the precise status riding the
  HTTP status line only (the documented no-numeric-status narrowing). The surface no path
  owns (unknown routes, malformed HTTP) wears a fixed `openai_chat` envelope (see Removed,
  below). `GET /v1/models` stays openai-shaped whatever the client — the anthropic listing
  shares the same path, so the path cannot signal there (narrowing documented in
  ingress.md §8). Acceptance driver: a verbatim-captured anthropic python SDK wire request
  round-tripped at the listener on both shapes, plus envelope goldens for the native-route
  edge rejections.

- **Ingress wave 2: `anthropic_messages` ingress dialect — the codec pair (bl-49bc).**
  A second ingress dialect (`--in anthropic_messages`, and under `--serve` the native
  `POST /v1/messages` route) reusing all of wave 1's §3–§10 machinery (ladder, lossy knob,
  stash, listener, routing) untouched — this ball adds ONLY the codec pair
  (`src/ingress/anthropic_messages/`). `decode_request` inverts the egress `POST
  /v1/messages` projection (dialect body → `CanonicalRequest`): `system` (string|text
  blocks) → `req.system`, a `tool_result`-bearing `"user"` turn → `Role::Tool`, the
  `stop_sequences`→`stop` rename, `disable_parallel_tool_use`→`parallel_tool_calls`,
  the `type`-keyed `Custom`/`Provider` tool split, `output_config`→`output`, thinking/
  redacted/server-tool blocks decoded VERBATIM, unknown keys onto `extra`.
  `encode_response` inverts the egress decode: the anthropic-native SSE event framing
  (`event: <name>` + `data:` for `message_start`/`content_block_start`/`…_delta`/
  `…_stop`/`message_delta`/`message_stop`), the folded non-stream `message` body (§10),
  the `stop_reason` vocabulary (+ refusal `stop_details`), and the `{"type":"error",
  "error":{"type","message"}}` envelope (§9). Anthropic-specific narrowings, all
  documented in ingress.md §12 (never silent): the replay stash is IDLE (the dialect
  carries thinking/redacted/server blocks in-band, so `req.reasoning` stays `None` and
  `thinking_replay` never fires); the error envelope has no numeric status, so a
  precise status coarsens to its `error.type` family in-band (surviving only on the
  HTTP layer); the `system` reverse-hoist and the `thinking`→`reasoning` inverse are
  lossy; `EncryptedReasoningDelta` has no anthropic wire slot; under `--serve` the
  codec is reachable at the wave-1 openai-shaped routes (native `/v1/messages` routing
  is a future ball — routing reused untouched). Goldens both directions + the egress
  `AnthropicMessages` adapter as the real-SDK round-trip driver.

- **`socks-proxy` cargo feature (OFF by default), and documented proxy support
  (bl-44a2).** Verified and specced brazen's proxy stance (architecture.md §10
  "Proxy"). The default build already honors `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/
  `NO_PROXY` for HTTP and HTTPS CONNECT proxies with no flag and no code — ureq's
  `Config::default()` reads them, and `HttpTransport::new()` inherits it — so
  corporate-proxy users already work. SOCKS proxies need ureq's `socks-proxy`
  feature, now exposed as the OFF-by-default `socks-proxy` cargo feature
  (`cargo install brazen --features socks-proxy`, mirroring `native-certs`);
  pure-additive, so the default dependency surface and 100% coverage are unchanged.
  Left off, a `socks5://` `ALL_PROXY` is ignored (direct connect) rather than fatal.

- **Ingress wave 1: `bz --serve` listener + `--in` one-shot filter + pseudo-routes +
  replay-stash wiring (bl-6cb4).** The masquerade's two front doors over one shared
  shell (ingress.md §5, §7–§11). `--serve` is a control-short-circuit flag entering a
  thread-per-connection accept loop (hand-rolled minimal HTTP/1.1: request line +
  headers + `Content-Length` in; `Content-Length` aggregate or chunked SSE out;
  keep-alive serial requests; `std::thread`, no new dependencies) written against new
  injected `Bind`/`Listener`/`ServeConn` seams — `main` wires `TcpListener`, tests
  wire in-memory pairs. Per request: `decode_request` → the ordinary `generate` →
  `encode_response`; nothing inside `generate` learns it is served. Bearer gate when
  `[ingress].token` is set (missing/wrong → the dialect 401; client API keys otherwise
  ignored); malformed HTTP → the dialect 400 and the connection closes; a mid-stream
  client disconnect kills only that connection's upstream; SIGINT/SIGTERM ends the
  loop (default dispositions). Pseudo-routes (§8): `POST /v1/chat/completions` (data),
  `GET /v1/models` (the local model cache UNION every row's `model_aliases` keys —
  cold cache ⇒ aliases only; never lists upstream), anything else the dialect 404.
  `--in DIALECT` (§11) reads ONE dialect request from stdin and writes the dialect
  response to stdout (SSE iff the request says `stream:true`); needs no `[ingress]`
  table (lossy fields honored if present); composes with `--raw=out`; mutually
  exclusive with a positional prompt, `--raw=in`, and `-f` (64). Stash wiring (§5):
  the encoder's `take_stash` pairs are written through the new fail-open
  `ReplayStash`; on decode, prior assistant turns recall by tool-call id (tool-
  bearing) or `content_key` (non-tool) and the opaque payload blocks are re-injected
  (thinking before its tool call, Google `thoughtSignature` restored by id). A miss
  on a reasoning tool-continuation fires the `thinking_replay` adaptation (exposed
  per §4) or rejects when `lossy_for("thinking_replay")` says so. Lib surface:
  `serve`/`ServeIo`/`Bind`/`Listener`/`ServeConn`/`ReplayStash` exported; `Host`
  gains a `stash` seam (the fifth impure seam; `generate` never touches it).

- **Ingress wave 1: `openai_chat` request decoder + `src/ingress/` skeleton
  (bl-54c9).** The input-edge mirror of the egress adapters (ingress.md §2): a new
  `ingress` module with the closed `IngressId` dialect enum (registry-pattern total
  match, never sniffed), the `IngressError` type (always `ParseInput`, projected to
  `CanonicalError`), and `decode_request` — OpenAI `chat/completions` request JSON →
  `CanonicalRequest`. Maps messages (a leading system/developer message → `system`;
  consecutive `role:"tool"` messages re-coalesce into one `Role::Tool` turn), content
  parts (`image_url`/`file` data-URIs lift back to base64 sources), `tool_calls` →
  `ToolUse`, `tools` → `Tool::Custom` (incl. `function.strict`), `tool_choice`,
  `response_format` → `output`, `reasoning_effort` → `reasoning`, both
  `max_tokens`/`max_completion_tokens` spellings, and forwards unknown top-level keys
  via `extra` verbatim; structural impossibilities reject with named `ParseInput`
  messages per the adapt-or-reject ladder (ingress.md §3). Fixture goldens plus the
  §14 round-trip property (`decode_request ∘ encode ≡ id`, modulo the encoder's own
  fabrications) pin the mapping against the egress codec.

- **Ingress wave 1: canonical events → `openai_chat` response encoder
  (bl-d2cc).** The response half of the codec pair (ingress.md §2, §9, §10):
  `encode_response` + the shared `IngressState`, re-encoding the canonical event
  stream as the client's dialect. SSE shape (`stream:true`): `chat.completion.chunk`
  frames real SDKs parse — fabricated-but-well-formed identity (`id`, `created` from
  the injected `Clock`, `model`, `object`) on every chunk, role on the first delta,
  index-carrying tool-call deltas (id + `function.name` only on a call's first
  chunk, pinned against the captured OpenAI transcript), the `finish_reason`
  vocabulary mapped from canonical `Finish` (a text-bearing `Refusal` re-streams
  the `delta.refusal` channel), usage on the final chunk iff the client's
  `stream_options.include_usage` asked, and the `data: [DONE]` sentinel. Aggregate
  shape (`stream:false`/absent): the SAME event fold rendered once at `End` — the
  aggregate IS the stream accumulated, no second code path (§10). Error masquerade
  (§9): the carried `Provider{status}` fact, else the shared `ErrorKind` table read
  in reverse (a new `ErrorKind::http_status` beside `from_http_status` — one table,
  one module); the OpenAI `{"error":{message,type,code}}` envelope carries the
  status as its numeric `code`, the proxy convention the forward decoder already
  reads back; mid-stream = an error chunk then stream end. Lossy-adaptation
  exposure (§4): a top-level `"brazen":{"adaptations":[…]}` field on aggregates, an
  SSE comment line (`: brazen adaptation=<name>`) before the first chunk on
  streams. Stash-write join point (§5): opaque replay payloads (`Thinking`
  signature/`encrypted_content`/item id, `RedactedThinking` data, `ToolUse`
  signature) surface as `(key, canonical-JSON payload)` pairs — every tool-call id
  for tool-bearing turns, the shared `content_key` hash otherwise — for the
  listener to write; the encoder does no IO. Byte goldens for both shapes plus the
  encode→egress-decode round-trip property (the two codecs check each other).

### Fixed

- **`--in` now validates `[ingress].lossy_overrides` names (bl-a302).** A typo'd
  adaptation name (e.g. `thinking_reply`) was silently inert on the one-shot
  `--in` filter — the override neither applied nor errored, leaving the `adapt`
  default in force, while `--serve` refused the same config at startup. Both
  front doors now run the same check: an unknown name is a `Config` error (78,
  in the dialect envelope on `--in`) naming the unknown key and the known
  vocabulary, per ingress.md §4's never-silently-inert rule.

## [0.0.3] — 2026-07-08

### Added

- **`--raw` directional split — `--raw=in` / `--raw=out` (bl-8b56).** `--raw`
  gains a value: bare `--raw` (and `--raw=both`) is unchanged (verbatim request
  in **and** verbatim response out); `--raw=in` sends the stdin body verbatim but
  emits the **canonical** event stream (`--text`/`--json`) out; `--raw=out` builds
  the request from `bz`'s ergonomics (positional prompt, `-f`, config fold, model
  cache, auth) and streams the provider's **exact wire bytes** back — the only
  encode-observability window (there is deliberately no `--debug` flag). The two
  rawness axes toggle independently: the OUTPUT axis is `OutMode == Raw` (the
  `RawSink`, set by `--raw`/`--raw=both`/`--raw=out`); the INPUT axis is `raw_in`
  (set explicitly by `--raw=in`/`--raw=out`, and **derived** `= OutMode == Raw`
  for bare `--raw`). That derivation keeps the split fully backward-compatible
  under the last-wins `OutMode` fold: `--raw --json` stays normalized-json (the
  later `--json` moves `OutMode` off `Raw`, so bare-raw's input rawness lapses),
  while an explicit `--raw=in --json` keeps its input rawness. `--raw=out`
  participates in the `OutMode` last-wins like `--text`/`--json` (so `--raw=out
  --json` ⇒ json, `--json --raw=out` ⇒ raw out); `--raw=in` does not touch
  `OutMode`. `-f` is refused with `--raw`/`--raw=in` (verbatim body, no
  constructor) but composes with `--raw=out`; the raw-4xx/5xx-never-exits-0 rule
  holds in all four combinations. An unknown value (`--raw=foo`) is a usage error
  (64). No existing `--raw` invocation changes meaning. (architecture.md
  §5.4/§5.10.2/§5.10.3, decision §13.14.)

- **Document/PDF content blocks — a canonical `Content::Document` (bl-956c)** — the
  `Image` analogue for PDFs/files, first-class on every major wire but previously
  hard-absent (content blocks had no escape valve). A new `Content::Document{source:
  DocumentSource}` variant with `DocumentSource::{Base64{media_type,data} | Url{url}}`
  mirrors `ImageSource` exactly — one variant, one `kind`-tagged source enum, **additive
  to the request parse** (an old request without documents parses unchanged). Each
  dialect's `encode` projects it, and rejects at encode (`ParseInput`/exit 64) where the
  wire cannot express a source — never a silent drop: **Anthropic** `{type:"document",
  source:{base64|url}}` (both express); **OpenAI Responses** `input_file` (base64
  `file_data` + synthesized `filename`, `url`→`file_url` — both express); **OpenAI Chat**
  `{type:"file", file:{file_data, filename}}` for base64 but **rejects the URL** (chat
  file inputs take no web URL, unlike `image_url`); **Google** base64→`inlineData`,
  **rejects the URL** (the CR-G3 rule, shared with images); **Ollama rejects both** (no
  document slot at all). **Input-only** — no provider returns a `document` block, so there
  is no decode side. Boundary held: this did **not** add a per-block `extra` valve, and
  **AUDIO is deferred with written rationale** (architecture.md §3.1 CR-Audio). `-f`
  PDF-detection stays a separate follow-up (the variant exists; the file-sniffing does
  not). Specs: architecture.md §3.1/§5.5/§11, anthropic-messages.md §2.5,
  openai-chat-mapping.md §2.2/§6 CR-C6, providers.md §3.3/§4.3/§5.4/§9 CR-Doc/CR-O3.

- **Reasoning round-trip on the EVENT surface (bl-61a9)** — a `--json` harness
  running an agentic tool loop with reasoning enabled can now rebuild replayable
  prior-turn transcripts: every dialect's opaque reasoning payload is carried
  through the canonical event vocabulary and re-emitted on encode. The **owner
  ruling (2026-07-08)** — "reasoning replay was probably appropriately punted
  from 0.0.1, it's time now" — formally supersedes the "low urgency" assessments
  of CR-A5 (Anthropic), CR-R3 (Responses), and CR-G2 (Google). One canonical
  vocabulary decision, all **additive under the `v=1` grows-only contract — no
  `EVENT_SCHEMA_VERSION` bump**: two new `Delta` variants
  (`SignatureDelta(String)`, `EncryptedReasoningDelta(String)`), a new
  `ContentKind::Thinking { id }` field, and `ContentKind::RedactedThinking`
  gains `{ data }` (each `Option`/omitted-when-absent so existing NDJSON bytes
  are unchanged; a pinned consumer routes an unknown delta to `Delta::Other` and
  ignores unknown fields). Request-side `Content::Thinking` gains
  `{ id, encrypted_content }` and `Content::ToolUse` gains `{ signature }`.
  Per dialect: **Anthropic** — `signature_delta` decodes to `SignatureDelta`
  (was dropped) folding onto `Thinking.signature`; `redacted_thinking`'s `data`
  is carried inline at `ContentStart` (was dropped); encode's drop-signature-less-
  `Thinking` rule (CR-A2) stays. **Google** — a `functionCall` part's
  `thoughtSignature` (LOAD-BEARING: Gemini 2.5 multi-turn function calling 400s
  without it) decodes as a `SignatureDelta` on the tool block folding onto
  `ToolUse.signature`, and encode re-emits it as the part's `thoughtSignature`
  sibling. **OpenAI Responses** — the reasoning item `id` is captured at open
  (`Thinking.id`) and `encrypted_content` at `output_item.done`
  (`EncryptedReasoningDelta` → `Thinking.encrypted_content`); encode requests
  `include:["reasoning.encrypted_content"]` when `req.reasoning` is set and
  reconstructs a `{type:"reasoning", id?, summary?, encrypted_content}` input
  item for stateless (`store:false`) replay. `SignatureDelta` is ONE grain —
  "the signature for block N" — serving both Anthropic thinking and Google tool
  blocks, so `ContentKind::ToolUse` is unchanged; `encrypted_content` is a Delta
  (not a `ContentStop` field) so the terminator stays a pure uniform `{index}`.
  `decode_full` (non-stream) carries the same facts as the streams. Full
  decode→fold→encode round-trip tested per dialect. Specs: architecture.md
  §3.1/§3.2, anthropic-messages.md §3.4 + CR-A2/CR-A5 resolved, providers.md
  §3.2/§3.3/§3.4 + §4.3/§4.4 + CR-R3/CR-G2 resolved.

- **Structured output — the fourth lifted knob (bl-0333)** — a portable
  `req.output: Option<OutputFormat>` (`Json` | `JsonSchema{name, schema, strict}`)
  each dialect's `encode` projects to its native structured-output wire, exactly as
  `reasoning` lifted the "think harder" intent. Every provider names JSON-mode /
  JSON-schema under an irreconcilable spelling — OpenAI Chat `response_format`,
  OpenAI Responses `text.format` (FLAT, no `json_schema` wrapper — the one shape
  that differs from Chat), Google `generationConfig.responseMimeType`/`responseSchema`,
  Ollama top-level `format`, Anthropic `output_config.format` (GA, no beta header) —
  so `extra` (a flat top-level valve carrying one spelling) cannot express it. The
  typed knob wins over a same-named `body_defaults`/`extra` key through every
  encoder's one fold; `output` joins the `unsupported_body_keys` strip so a backend
  that rejects it opts out via config. **Documented narrowings (CR-R1), never
  silent:** Anthropic has no schemaless JSON mode → `Json` is omitted there; Google/
  Ollama lack `name`/`strict` → those drop. **`Tool::Custom` gains `strict:
  Option<bool>`** — the per-tool strict-function-calling sibling, lifted the same way
  (OpenAI Chat `function.strict`, Responses/Anthropic flat `strict`; Google/Ollama
  narrow it) and closing a prior silent-drop (a wire `strict` on a custom tool was
  discarded by the `Custom` decode). Additive to the canonical request (serde default
  `None`; old requests parse unchanged) — no `EVENT_SCHEMA_VERSION` bump, no CLI flag.
  Specs: architecture.md §3.1, providers.md §6.1, openai-chat-mapping.md §2.5/§2.5.1,
  anthropic-messages.md §2.6/§2.12.

- **`native-certs` cargo feature — opt-in OS trust store, DEFAULT OFF (bl-770f).**
  The default build trusts only the bundled Mozilla `webpki-roots` compiled into the
  binary (a self-contained static binary, no OS trust store — the portability and
  secure-by-default choice). A **private/corporate root CA** or a TLS-inspecting
  proxy's MITM root lives only in the OS store, so such a connection fails the
  handshake by default. Building with `cargo install brazen --features native-certs`
  swaps in ureq's platform-verifier (OS-native cert verification via
  `rustls-platform-verifier`), trusting the OS store. It is a **build property, not
  runtime config** (no flag), kept OFF by default so the shipped binary's trust set
  never silently widens to a host's (owner ruling, "secure defaults"). The feature-
  gated wiring lives entirely in `src/native/transport.rs` (the coverage-excluded
  shim); the pure lib and `tests/purity.rs` are untouched. Docs: README Install,
  architecture.md §10/§12.

- **`--base-url <url>` / `BRAZEN_BASE_URL` host override (bl-1f9e)** — point a run
  at a custom endpoint (local proxy, mock server, vLLM, tenant gateway) with **no
  temp config file**, the flagship embedding-harness case. ONE more top-level scalar
  in the existing fold (flag > env > file), lifted onto the RESOLVED provider row's
  `base_url` at resolve exactly as `--model` overrides the routing model — full
  precedence **flag > env > file-scalar > row**. It does **not** create a row:
  protocol, auth, and routing/alias substitution stay the resolved row's (the common
  case — *same provider, different host*), so it lands before row completion and the
  lifted row is still validated whole. Distinct from a `[[provider]]` row's own
  `base_url` (the two keys never collide; a file may carry both, each round-tripping
  `--dump-config` independently). Applies uniformly through the one `into_resolved`
  fold, so it reaches generation, `--list-models`, `--count-tokens`, and `--login`
  alike; `--dump-config` shows the merged scalar. **Explicitly declines full row
  injection** — no `--protocol`/`--auth` flags: a genuinely new provider is
  config-file territory (a `[[provider]]` row), and reconstructing a row scalar-by-
  scalar on the CLI is the new-flag smell the frozen surface keeps shut. Specs:
  config.md §3.4/§4.5/§8, architecture.md §5.10.3.

- **`bz --count-tokens` control op (bl-24e5)** — provider-accurate input-token
  counting for harness callers (lernie enforces per-role token budgets on
  estimates today). A fifth control short-circuit flag (§5.10.1 family, never a
  verb): reads a canonical request the SAME way the data plane does (positional
  prompt XOR stdin/`--input`, plus `-f` attachments), resolves provider/model
  identically (model seed placed against the per-provider cache), does ONE
  round-trip to the provider's count endpoint, and emits `{"input_tokens": N}`
  under `--json` else the bare number `N`. No retry, no cache write. Mutually
  exclusive with `--login`/`--list-models`/`--dump-config` (combination → 64);
  `--help`/`--version` probes still win. Endpoint knowledge is DATA on the
  protocol (`Protocol::count_tokens`, sibling of `models_shape()`), reusing each
  dialect's own `encode` projection: **Anthropic** (`POST
  /v1/messages/count_tokens`, key `input_tokens`) and **Google**
  (`models/{model}:countTokens`, key `totalTokens`) are live; OpenAI-chat,
  OpenAI-responses, and Ollama have no count endpoint and **DECLINE** with a
  `Config` error (exit 78) — a fabricated estimate is a lie, so the caller's own
  estimate stays its fallback. Specs: architecture.md §5.10.1/§8,
  anthropic-messages.md §2.11, providers.md §10.1.

- **`Retry-After` carried on `CanonicalError` (`retry_after_seconds: Option<u32>`)**
  — a caller-owned retry loop pacing a 429/529 now gets the provider's authoritative
  pacing hint, an HTTP **response header** the parsed error `provider_detail` (the
  body) never holds. Populated only from the non-2xx handshake header, in whole
  seconds; both wire forms parse — a bare `delay-seconds` integer, and an `HTTP-date`
  (IMF-fixdate) whose delay is `date - now` against the injected `Clock` seam (never a
  wall-clock read; obsolete rfc850/asctime date forms are a documented narrowing).
  `None` where the header is absent/unparseable (empty-set rule) and inherently on a
  mid-stream 2xx-stream error. The header is captured on `TransportResponse.retry_after`
  (the one impure seam) and stamped onto the whole-body error in `run` (the sibling of
  the 404-hint enrichment), never on the `Frame` and never in the clockless
  `from_http_status`. Additive under the `v=1` grows-only tolerance:
  `#[serde(default, skip_serializing_if = "Option::is_none")]`, so old error lines stay
  byte-identical and a `v=1` consumer already ignores the unknown key — no
  `EVENT_SCHEMA_VERSION` bump. `MockTransport::with_retry_after` mirrors the seam for
  tests. Specs: architecture.md §3.3/§8/§11, sse-decoder.md §9, providers.md.

- **Provider-reported model metadata in `--list-models`** — `Model` gains three
  additive, `Option`-shaped fields lifted from the provider's OWN list GET (no new
  flags, no second round-trip): `context_window` (input token limit),
  `max_output_tokens` (output limit), `display_name`. Google's `models.list`
  serves all three (`inputTokenLimit`/`outputTokenLimit`/`displayName`), Anthropic
  only `display_name`; OpenAI/Ollama serve none, so those stay `None` — the
  empty-set rule (a harness derives what a provider serves, hand-configures only
  what it does not). CARRIED, never fabricated: absent metadata is `None` (the
  Usage zero-vs-unknown principle). The `--json` object `{"models":[…]}` gains the
  optional keys (omitted when unreported via `skip_serializing_if`); text mode
  (ids one per line) is UNCHANGED. The per-provider cache schema extends
  grows-only — a cache an older `bz` wrote (id + default only) reads clean to
  `None`, no version bump. The `ModelsShape` DATA table grows a `ModelKeys`
  projection (the metadata key paths per protocol) and the `[provider.models]`
  row override may NAME them (e.g. `context_key = "context_window"` lifts the
  Codex slug shape's own field). Specs: model-discovery §2/§3/§3.1/§3.2/§5.1/§8,
  config §4.4. [bl-1421]

- **First-class Anthropic server-tool support (CR-4 resolved)** — opaque
  `ServerToolUse`/`ServerToolResult` passthrough on request replay and response
  decode (the open-set `*_tool_result` family round-trips by tag suffix with zero
  per-tool knowledge; web_search golden fixtures), plus typed enablement via the
  new two-variant `Tool` (`Custom` | `Provider{kind,name,config}` — hand-rolled
  serde keyed on the presence of the wire `type` key). BREAKING: `Tool` is now an
  enum (wire-compatible for custom tools). Additive `v=1` event kinds — no
  `EVENT_SCHEMA_VERSION` bump. No WebSearch/citation normalization; the
  `usage.server_tool_use.*` counter stays deferred (rides `provider_detail`).
  Non-Anthropic dialects fail fast: `Tool::Provider` → exit 64 at encode
  (openai/google/ollama/responses); `Content::ServerTool*` → exit 64
  (openai/ollama/responses) or dropped (google).

- **Automatic prompt caching (Anthropic)** — the Anthropic encoder now places
  `cache_control:{"type":"ephemeral"}` markers by itself, from the request's own
  shape: a head mark always (last `system` block, else last `tools` object, else
  none), a rolling mark on the last eligible block of the last non-assistant
  message when the request is an ongoing conversation (a lone trailing-assistant
  prefill never triggers), and one intermediate mark 20 eligible blocks behind
  the rolling mark on long transcripts. Never more than 3 marks; `thinking` /
  `redacted_thinking` blocks are skipped; TTL is never emitted (the renewing
  5-minute default). Every other dialect caches by prompt prefix on the provider
  side — nothing to declare, zero code. Cache effect stays observable through
  `Usage.cache_read_tokens`/`cache_write_tokens`; `--raw` bypasses the policy
  (e.g. for non-recurring replays that should not pay the cache-write premium).

### Changed

- **BREAKING: the three transport-timeout knobs collapse to one `--timeout` (bl-f6ec).**
  `--timeout-connect` / `--timeout-response` / `--timeout-idle` (env
  `BRAZEN_TIMEOUT_CONNECT` / `BRAZEN_TIMEOUT_RESPONSE` / `BRAZEN_TIMEOUT_IDLE`,
  config keys `timeout_connect` / `timeout_response` / `timeout_idle`, defaults
  30 / 120 / 300) — all of which shipped in 0.0.1/0.0.2 — are **removed** and
  replaced by a single `--timeout <s>` (env `BRAZEN_TIMEOUT`, config `timeout`,
  default **120** in `data/defaults.toml`). Passing a removed flag is now an
  unknown-flag usage error (exit 64); a removed env var or config key is silently
  ignored (the config `extra` valve / no env arm), so the new default applies.
  `--timeout` is the **silence budget** — abort when the upstream makes no
  progress (sends no bytes) for `s` seconds, applied per phase (connecting,
  awaiting the response headers, and between body chunks). It is **not** a
  wall-clock total: a long-but-live stream never trips it (the timer resets on
  every byte), and a total-duration knob stays deliberately rejected. Internally
  the one value fans onto ureq's connect + response-header + inter-chunk-idle
  budgets, so errors stay phase-diagnosable and every timeout is still
  `Transport` → exit 69. **Owner ruling (2026-07-08):** the three are one fact —
  "if it's not sending, it's not sending." Behavior deltas vs 30/120/300: a
  silent connect black-hole now waits 120s (was 30s), and one value serves both
  the connect and inter-token timescales. (architecture.md §5.10.3 / §13.15,
  config.md §4.3.)

### Removed

- **BREAKING — the `req.cache` breakpoint surface** (`cache` field,
  `CacheBreakpoint`/`CacheAnchor`/`CacheTtl` types, and their exit-64
  validations), which landed on `main` after 0.0.2 and never shipped in a
  release. Caching is brazen-owned policy with zero canonical surface — no
  field, no flag, no config key. A piped request still carrying the old
  `"cache": [...]` key is no longer understood: it falls into `extra`
  (fail-open) and rides to the wire, where the provider rejects the unknown
  key. No compat shim — pre-0.1 the type break is sanctioned.

### Fixed

- **Terminal-event guarantees — two failure-path holes (bl-7847).** Both are
  **additive** contract strengthenings (they add events on failure paths, growing
  the vocabulary's guarantees without removing any), so `EVENT_SCHEMA_VERSION`
  does **not** bump.
  - **Open content blocks are now closed on error termination.** A premature
    upstream EOF or a mid-stream transport drop that struck while a content block
    was still open emitted `ContentStart … Error, End` with **no `ContentStop`** —
    an embedder finalizing per-block state on `ContentStop` leaked or hung on every
    truncated stream. Now, before it injects the `Error{Transport}`, `run` drains
    `DecodeState.open` and emits a `ContentStop` for each still-open index in
    ascending order, so the sequence is `… ContentStart, ContentDelta*, ContentStop,
    Error, End` and the "every `ContentStart` is eventually stopped" invariant holds
    on failure exactly as on a clean stream. `decode` stays pure (it closes blocks
    only on a decoded terminal marker); `run` owns the failure-path injection, as it
    owns the unconditional `End`.
  - **A finish-less non-stream aggregate is no longer a silent success.** An empty
    or malformed 200 body on the non-stream path (`{}`, `{"choices":[]}`) folded
    through `choices[0]`-Null tolerance to `MessageStart` + `End` only — **no
    `Finish`, no `Error`, exit 0** — a silently-empty successful turn. Now `run`
    checks the folded events for a terminal verdict and, when a `decode_full` yields
    **neither** a `Finish` nor an `Error`, appends an in-band `Error{Transport}`
    (exit 69, "non-stream response carried no completion"). `Transport`, not
    `ParseInput`: the request earned a `200`, so the fault is the response — the
    mirror of the streaming fold's own premature-EOF error. A dialect with a native
    in-body terminator (`openai-responses`' `response.completed`) still folds an
    empty `{}` to a `Finish{Stop}`, so its degenerate-empty turn stays a success.

- **Transport errors surface the full cause chain, not a bare top line (bl-770f).**
  The native `HttpTransport` collapsed every `ureq` failure (DNS, connect, TLS
  handshake, cert rejection, timeout, reset) into one `ErrorKind::Transport` whose
  message was `e.to_string()`. It now walks `std::error::Error::source()` and joins
  the chain with `": "`, so a deeper root cause survives into the message — behind a
  TLS-inspecting corporate proxy, `HTTP transport: io: invalid peer certificate:
  UnknownIssuer` is now distinguishable from a host-down `... failed to lookup
  address information`. **One `ErrorKind::Transport` stays** — no taxonomy change, no
  new exit code (still 69); message quality only. (`ureq`'s own `Error` exposes no
  `source()` and already folds its wrapped io/rustls error into `Display`, so the
  visible message is unchanged for it today; the walk is the general, forward-
  compatible mechanism for any error that *does* chain.) Specs: architecture.md §12.

- **SSE decoder robustness — three defects (bl-b8a0).**
  - **Non-SSE 200 body is diagnosed, not discarded.** A `200` that selects the
    streaming path but whose body is not SSE (a gateway HTML page, a JSON error
    served with `200`) frames zero frames, so `terminated` stays false and the
    premature-EOF path fired a **bare** `Transport`/69 while throwing away the
    upstream error text. Now, when the stream drains with `!terminated` **and the
    framer emitted zero frames**, the accumulated body head (bounded, 8 KiB) rides
    the error's `provider_detail` — parsed JSON verbatim when it parses, else the
    bytes as a string — the streaming sibling of the non-2xx path's verbatim body
    preservation. A stream that framed ≥1 frame keeps the bare error (its content
    already surfaced). "Frames ever decoded" is a `run`-driver-local fact, not
    stored on the framer or on `DecodeState`.
  - **Leading UTF-8 BOM stripped (WHATWG SSE).** A stream-start `EF BB BF` was
    never stripped; it corrupted the first field name, and in the OpenAI dialect
    (first block is a bare `data:`) dropped the ENTIRE first frame. Now stripped
    once at stream start, split-safe under one-byte rechunking. Later `EF BB BF`
    bytes are ordinary data.
  - **`find_frame_end` no longer rescans from 0 (O(n²) → O(n)).** The blank-line
    search now resumes from a remembered offset (backing up 3 bytes for a
    `\r\n\r\n` straddling a chunk boundary), so a frame that never terminates is
    scanned once as it arrives, not re-scanned from the front on every push. Pure
    performance change, byte-identical framing (the rechunking determinism suite is
    the witness). The frame buffer is deliberately **left uncapped** — a cap would
    spuriously fail a legitimate giant frame; the residual never-terminating-frame
    memory exposure (the idle timeout never trips while bytes flow) is documented
    honestly in sse-decoder.md §6.2.
  - Specs: sse-decoder.md §6.1/§6.2/§9.1, architecture.md §5.6.

- **OpenAI chat decoder swallowed mid-stream `{"error":…}` frames and cried
  premature-EOF on a `[DONE]`-less finish (bl-296d).** Two related defects, the
  openai chat decoder being the only one of five without an in-band error branch.
  (1) A `data: {"error":…}` frame on a 200 stream — routine from the compat class
  this one row serves (Azure / OpenRouter / LiteLLM / vLLM / Mistral) — produced
  **zero events**: `chunk()` read only `choices[0]`/`usage`, so the real provider
  error was discarded and the run mis-ended as a generic premature-EOF
  `Transport`/69, or silently **exited 0** when a `[DONE]` followed. The decoder
  now surfaces it as `Event::Error`, mirroring the Google/Ollama/Anthropic
  siblings, with `kind` decoded from the BODY (CR-10, no governing status on a 2xx
  stream): a numeric `error.code` is an HTTP status (the OpenRouter/proxy
  convention → shared `from_http_status`), else the string `type`/`code` buckets
  like the anthropic mid-stream table — rate-limit-ish → `Provider{429}`,
  server/overloaded-ish → `Provider{500}`, else retryable `Transport`. The inner
  `error` object rides `provider_detail` verbatim; `retry_after_seconds` is `None`
  (a mid-stream 2xx error has no governing header). (2) `state.terminated` was set
  **only** on `[DONE]`, so an OpenAI-compatible server that closes right after the
  `finish_reason` chunk with no `[DONE]` got a **spurious premature-EOF/69 on a
  clean completion**. A non-null `finish_reason` chunk is now a terminal marker
  too — the field-on-chunk precedent Google (`finishReason`) and Ollama
  (`{"done":true}`) already set, and one architecture.md §5.6 already blesses ("a
  `finishReason`-bearing final chunk"); it loses nothing, since the finish→`[DONE]`
  window carries no model output and a truncated turn still has no `finish_reason`.
  Non-stream folds now report `terminated` too, consistent with the Google/Ollama
  folds. New golden fixtures (mid-stream error + `[DONE]`, mid-stream error + EOF,
  finish + EOF-no-`[DONE]`) run through the rechunking determinism harness. Specs:
  openai-chat-mapping §3.6/§4.3/§5/§6 (corrects the §6 misconception that Chat
  Completions never emits in-band 2xx-stream errors). [bl-296d]

- **Encoder param-fidelity sweep (bl-a9e2) — three defects.**
  - **Reasoning × sampling on the OpenAI dialects.** `openai_chat` and
    `openai_responses` emitted `temperature`/`top_p` even when `reasoning` was set,
    which 400s the exact models that accept `reasoning` (o-series/gpt-5) — the
    Anthropic encoder already dropped them, an asymmetry with no rationale. Both
    dialects now OMIT `temperature`/`top_p` when `reasoning` is set (the params stay
    on the canonical request for every other protocol). Additionally, `openai_chat`
    now emits `max_completion_tokens` instead of the deprecated `max_tokens` when
    `reasoning` is set — `req.reasoning` IS the explicit reasoning-model signal (no
    model-name sniffing), so a reasoning request riding a row whose `body_defaults`
    fills `max_tokens` no longer 400s. Responses is unaffected (always
    `max_output_tokens`). Specs: openai-chat-mapping.md §2.1/§2.7, providers.md §3.2.
  - **Responses silently dropped typed `parallel_tool_calls`.** The wire supports a
    top-level `parallel_tool_calls`, but the Responses encoder emitted nothing — a
    silent drop of a supported typed field. It now rides top-level exactly as Chat
    Completions. Specs: providers.md §3.2, §9 CR-R1; the genuine empty-set drops on
    Google/Ollama (neither wire has the knob) are now documented (providers.md §4.2/§5.3).
  - **Anthropic folded `disable_parallel_tool_use` onto every `tool_choice`.** With
    `parallel_tool_calls: false` the encoder added `disable_parallel_tool_use:true` to
    ALL non-empty tool_choice objects, including `{type:"none"}` and `{type:"tool"}`
    where the field is undocumented/nonsensical. The fold is now RESTRICTED to
    `auto`/`any`; with `none`/`tool` the `false` intent is inexpressible and drops.
    Spec: anthropic-messages.md §2.7.

- **Anthropic silently dropped mid-transcript `Role::System` messages.** The
  encoder did a bare `continue` on `Role::System` in its `messages[]` loop, so an
  in-band system turn a caller re-fed vanished from the wire — a silent content
  loss. It now **hoists** into the one top-level `system` array, matching
  architecture.md §3.1 ("Anthropic hoists either to its top-level `system`") and
  the already-correct Google adapter: `req.system` blocks first, then each
  `Role::System` message's blocks in transcript order. The slot stays text-only —
  a non-`Text` block in a hoisted `Role::System` message rejects with exit 64,
  the same rule `req.system` already followed. No dialect drops `Role::System`
  now: openai-chat / ollama / openai-responses pass it through in position (native
  system role), Google hoists like Anthropic.

- **Google `Image{Url}` implied support it did not have.** The encoder mapped a
  canonical `Image{Url{url}}` to `{fileData:{fileUri:url}}`, but Gemini's
  `fileData.fileUri` references only files uploaded to the Google Files API (or a
  Vertex `gs://` GCS URI) — it **cannot fetch an ordinary `https://…png`** and
  generally wants a `mimeType` sibling brazen cannot infer from a URL — so a
  normal web-URL image silently produced a request the provider rejected with a
  confusing 400. It now **rejects at encode** with `Error{ParseInput}` (exit 64),
  a message naming the limitation and the remedy (download and re-send as base64 →
  `inlineData`; brazen never adds the round-trip), matching architecture.md §3.1
  (a wire slot that cannot express the content rejects, never mistranslates) and
  the sibling Ollama base64-only-slot rule (providers.md §5.4 CR-O2). A total
  reject, not prefix-sniffing on Google-file/GCS URIs (the mimeType gap and the
  URL-namespace coupling sink the narrowing — providers.md §4.3, §9 CR-G3).

### Documentation

- **Process-per-call economics + the sanctioned lib-embed path (bl-4db7)** — doc-only,
  no mechanism. architecture.md §12 now inventories the fixed per-call cost every `bz`
  invocation pays (process spawn + fresh `ureq::Agent` + first-connection TLS handshake +
  embedded-defaults re-parse + config-file read + model-cache read), argues its magnitude
  (noise against a multi-second generation; it only bites at high call frequency with short
  completions), and states the doctrine (the harness owns process lifecycle; N-concurrency =
  N processes, §2). The sanctioned path to cheaper mechanics is written down as the **typed
  library surface**, not a daemon: the lone `ureq::Agent` lives on `HttpTransport`, so an
  embedder that holds one `HttpTransport` across `generate` calls gets connection reuse (plus
  the parsed config and warm model cache) for free — a **different compile target using the
  crate as a library**, with the daemon/`serve`-mode door documented shut. README gains an
  "Embedding" section contrasting shelling out vs. linking for harness authors.

## [0.0.2] — 2026-06-29

### Added

- **Request-time reasoning — `--reasoning low|medium|high`** — a portable effort
  knob mapped to each provider's native shape: OpenAI `reasoning.effort` /
  `reasoning_effort`, Anthropic extended thinking (`thinking.budget_tokens`, with
  `max_tokens` auto-raised to satisfy `max_tokens > budget_tokens` and
  `temperature`/`top_p` dropped as that API requires), Google
  `thinkingConfig.thinkingBudget`, and Ollama `think`. `--thinking` stays
  display-only — it *shows* reasoning, it does not *request* it. Provider-exact
  shapes remain available via a row's `body_defaults`, and `unsupported_body_keys
  = ["reasoning"]` opts a backend out.

- **Model cache learns from success** — a generation that names a model the cache
  cannot place and comes back `2xx` now appends that one model to the provider's
  cache. So a single `bz --provider X --model some-model "hi"` seeds the cache and
  the next bare `bz "…"` defaults to it — making zero-config "just work" even for a
  provider whose `--list-models` endpoint is broken or never run. It records only
  the model you chose and the provider accepted; it never lists behind your back.

## [0.0.1] — 2026-06-29

First published release. The core vertical slice — one canonical request and
`Event` stream, normalized across five provider protocols — is in and tested
end-to-end.

### Added

- **Protocols** — OpenAI `chat/completions`, OpenAI `responses` (ChatGPT/Codex),
  Anthropic `messages`, Google `generative-ai`, and Ollama (NDJSON), all
  normalized to one canonical request + `Event` stream. An executable
  single-source-of-truth test proves all five basic fixtures decode to the same
  `Vec<Event>`.
- **Providers** — OpenAI, Anthropic, Mistral, Google, and local Ollama, added as
  config rows. Mistral is the severability floor: one row, zero Rust (it reuses
  the OpenAI dialect verbatim).
- **Auth** — API key (`x-api-key` or `Authorization: Bearer`, chosen by row
  data), keyless (`none`, for local Ollama), and OAuth2 / SSO with silent
  refresh, including Sign in with ChatGPT via `bz --login`.
- **Routing** — a model owns its provider by an exact alias or a prefix family
  (`claude-`, `gpt-`, …), so `--provider` is droppable for an unambiguous model;
  ambiguity and missing/unknown providers surface as a clean config error.
- **Output** — streamed text (default), `--thinking`, `--json` (canonical NDJSON
  events), and `--raw` (lossless passthrough). A full sysexits-style exit table
  (0 / 64 / 66 / 69 / 70 / 77 / 78) and `BrokenPipe` → 141.
- **Config** — one schema folded flags > env > file > built-in defaults;
  `--dump-config` prints the merged config with secrets redacted.
- **Model discovery** — `bz --list-models` over a lazy live-probe cache.
- **Transport** — a blocking, rustls-backed `ureq` client (no OpenSSL, no async
  runtime) with config-driven connect / response / idle timeouts.

The pure library is held at 100% line coverage; the data plane is smoke-tested
live against Anthropic and OpenAI.

[Unreleased]: https://github.com/mudbungie/brazen/compare/v0.0.3...HEAD
[0.0.3]: https://github.com/mudbungie/brazen/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/mudbungie/brazen/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/mudbungie/brazen/releases/tag/v0.0.1
