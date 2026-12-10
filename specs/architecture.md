# Architecture & I/O Contract

> **Living document.** Edited like code. Per-protocol/-provider/-auth specs derive from this one and must not contradict it; if they need to, this spec changes first.

---

## 1. Purpose & Scope

`brazen` (binary `bz`) is **one small, stateless Rust binary** that adapts every LLM provider (OpenAI, Anthropic, Mistral, Google, local Ollama, …) and every wire protocol (OpenAI `chat/completions`, OpenAI `responses`, Anthropic `messages`, Google `generative-ai`) behind a single pipe contract:

```
stdin (canonical request) → bz → stdout (canonical event stream, streamed until one End token)
```

It is a **low-level building block for agents**, not an agent. Its **generation data plane does exactly one network round-trip per generation** — one per process in one-shot mode; `bz --serve` (ingress.md §7) is a loop of generations, each individually holding the invariant — normalizes the provider's stream into one canonical event vocabulary, and exits with a POSIX-correct code. Two qualifications, neither agentic: (a) two **control operations** — `bz --login` (auth, §7) and `bz --list-models` (one GET, model-discovery.md) — are distinct from the data plane (control-short-circuit flags, not verbs — §5.10.1, §13.13); (b) a generation request resolves its model against a **per-provider model cache** (a local file read, offline — written *only* by `bz list-models`, never by the data plane) before its one generation round-trip, falling back to attempting the model string **verbatim** on a cache miss. **brazen never lists automatically** — the generation path never makes a model-list GET, never retries, never spawns (§2); a cold or stale cache is the caller's to refresh with `bz list-models`. Every generation is one round-trip. It handles all auth models (API key, bearer, OAuth/SSO with browser launch). It is published as a crate so the pure pipeline can be embedded directly.

This spec is the authoritative **architecture and I/O contract**: the spine, the canonical model, the adapter abstraction, the I/O/streaming/POSIX behavior, config/credentials/auth, the error model, and the testability/portability constraints. It is decisive: where a choice exists, this document makes it.

### The spine (the whole binary in one signature)

```rust
fn run(
    args:      Args,            // injected argv + env snapshot + stdin-isatty (the lib never reads std::env or probes the tty)
    stdin:     &mut dyn Read,
    stdout:    &mut dyn Write,
    stderr:    &mut dyn Write,  // pre-sink fatals + --text in-band Event::Error (§5.9)
    transport: &dyn Transport,
    store:     &dyn CredStore,
    cache:     &dyn ModelCache, // per-provider model list; read on generation + learn-on-success append (§5.4), wholesale-written by list-models (model-discovery.md §5)
    clock:     &dyn Clock,
) -> u8                          // the numeric exit; the bz shim materializes process::ExitCode (§8)
```

**`run` is the byte adapter over a typed core.** The canonical model (§3) is the contract; the NDJSON/JSON on the wire is one *serialization* of it. So the pure pipeline is exposed twice: a **typed** entry point a library embedder calls directly, and the **byte** `run` the CLI is built from.

```rust
fn generate(
    request: CanonicalRequest,   // the typed input — a parsed canonical request
    config:  ResolvedConfig,     // the resolved provider row + model + knobs (config §7)
    host:    &Host,              // the four data-plane seams (Transport/CredStore/ModelCache/Clock)
) -> impl Iterator<Item = Event> // the typed output — a lazy event stream, terminated by one End
```

`generate` IS the generation pipeline (model-cache resolve → encode → auth → send → frame → decode), yielding canonical `Event`s lazily and surfacing every failure **in-band** as an `Event::Error` (so the call is total — never a `Result` the caller threads). `run` wraps it: parse stdin bytes → `CanonicalRequest`, fold config → `ResolvedConfig`, then `pump` the events through the mode's sink (the byte adapter, §5.1) and return the exit. `--raw` is the one path NOT typed — it never decodes, so it stays a byte passthrough (`serve_raw`) outside `generate`. An embedder gets the typed events without the byte round-trip; the CLI gets exactly the same behavior, serialized (§9.8).

`stderr` is a third injected writer, not just `stdout`: the §5.9 errors that must reach the user but have no stdout home — the pre-sink fatals (flag parse 64, input-open 66, malformed config 78) and, under `--text`/`--thinking`, the in-band `Event::Error` the text projection suppresses from stdout — go there, so they stay testable (captured into a `Vec<u8>`) instead of the process's real stderr. `run` returns the numeric `u8` (the single-source-of-truth exit, §8); `main()` materializes the `process::ExitCode`.

`main()` is the ~12-line shim that restores SIGPIPE, snapshots real argv/env into `Args`, wires the real impls (`HttpTransport`, the XDG `CredStore`, the XDG-cache `ModelCache`, `SystemClock`), calls `run`, and maps its `u8` to `process::ExitCode`. **`main` is the only uncovered surface in the codebase**; everything testable lives behind `run`. The pipeline is `Iterator<Item = io::Result<Bytes>>` end to end — **blocking, never async**, no tokio, no `impl Stream`, no lifetime-parameterized stream types. A blocking, rustls-backed HTTP client streams chunk-by-chunk via `into_reader()`, so the pipeline is genuinely incremental without async color.

---

## 2. Non-Goals

- **Not an agent.** No multi-turn loop, no tool-execution loop, no retry/backoff. brazen *exposes* `retryable` but never acts on it; the caller orchestrates. This includes a **stale-cache 404** on the generation path: it fails with a hint to re-run `bz --list-models`, never an auto-refetch-and-retry (model-discovery.md §5.3).
- **Not stateful** beyond the sanctioned exceptions: XDG config, credential/token storage, a **regenerable per-provider model-list cache** (`$XDG_CACHE_HOME`, written *wholesale* by `bz --list-models` and appended-to by the generation path's learn-on-success of one id — model-discovery.md §5, §5.4; the generation path never *lists*), and the **fail-open ingress replay stash** (`$XDG_CACHE_HOME/brazen/replay/`, ingress.md §5 — opaque reasoning-replay payloads a masquerade client's dialect cannot carry; absence degrades fidelity, never correctness, so no state is ever *required*). No history, no session files; both caches are derived-data stores whose deletion only degrades (a rebuild, a re-thought turn), never breaks.
- **No in-process fan-out — in the data plane.** One request per *pipeline* (blocking transport); the pipeline never spawns concurrent upstream requests. A caller that wants N concurrent requests spawns N `bz` — or opens N connections to the `--serve` shell, which runs N independent, unchanged pipelines on N threads (ingress.md §7).
- **No input-dialect sniffing.** Input is canonical-by-default; a non-canonical input dialect exists only where a flag or config names it **explicitly** — `--in DIALECT` / the `[ingress]` table (ingress.md) — never by structural sniffing, which stays forbidden. (This supersedes the former "no `--in-format`" absolute: the ingress capability adds explicit dialects; the no-sniffing rule is unchanged.) `--raw` on input means "these bytes are already provider-native." A **positional prompt** (`bz "…"`, §5.5) is an *explicit* alternate input channel (argv, not stdin) selected by its presence — never by sniffing stdin. When present it **wins and stdin is not read at all** (the POSIX filter idiom: read input only when needed; an unread pipe is the writer's concern via `SIGPIPE`), so there is no two-inputs error and no tty probe.
- **No secrets-backend abstraction** (keychain/vault). Secrets are a 0600 JSON file; to use a vault, point an env var / config at an externally-injected value.
- **No verbosity/`--debug` flag.** Diagnostics ride the in-band error's `provider_detail`.
- **No lossless coverage of provider-unique features** in the canonical model. Logprobs, citations, safety settings ride `extra` in / `provider_detail`+`Raw` out, or require `--raw` (losing normalization). `--raw` is the one place "single representation" is knowingly bent. (Prompt-cache PLACEMENT is not such a feature and has no canonical surface: it is adapter-internal policy — the Anthropic encoder places `cache_control` marks automatically from the request's shape (anthropic-messages.md §2.10); every other dialect caches by prompt prefix with zero code. Prompt-cache ROUTING does have one, and exactly one: `cache_key` (§3.1), the opaque branch id the OpenAI family's replica pool routes by, because a stateless resend cannot reach the replica holding its own prefix without naming the branch — providers.md §7.1. The caller observes the outcome through the response-side `cache_read_tokens`/`cache_write_tokens` in §3.2; the escape from the placement policy is `--raw`.)

---

## 3. The Canonical Model (single source of truth)

ONE request type and ONE event vocabulary are authoritative. OpenAI-chat, OpenAI-responses, Anthropic-messages, Google-genai, and Ollama are all **lossy projections** onto them and back. **The core never matches on a vendor name.** Three rules govern every decision and dissolve the hard cases without per-provider branches:

1. **A field is stored only if it cannot be computed.** `retryable`, "is this a non-stream response", "is the stream over" are queries, not fields.
2. **The empty set is not a special case.** `Thinking` exists canonically even on providers that lack it; `tools: []` is the no-tools path; usage fields are `Option` (`None`, never a fabricated `0`).
3. **One end token.** Every provider's terminator normalizes to exactly one `Event::End`. Refusal is a `Finish`, not an `Error`. Error is its own event.

### 3.1 The canonical Request

```rust
#[derive(Clone, Debug, Default, serde::Serialize, serde::Deserialize)]
pub struct CanonicalRequest {
    pub model: String,                  // canonical alias; the Provider row resolves it (computed, not a 2nd table)
    pub system: Option<Vec<Content>>,   // None = no system; Some(vec![]) is the same path, not special
    pub messages: Vec<Message>,
    pub tools: Vec<Tool>,               // empty = no tools; never Option
    pub tool_choice: ToolChoice,        // defaults to Auto
    pub parallel_tool_calls: Option<bool>, // lifted known knob; None = provider default. OpenAI top-level; Anthropic nests it in tool_choice
    pub max_tokens: Option<u32>,        // None; a provider row's body_defaults.max_tokens fills it at lowest precedence (§4.2), omitted when None and not required
    pub temperature: Option<f32>,
    pub top_p: Option<f32>,
    pub reasoning: Option<ReasoningEffort>, // portable effort intent (low|medium|high); a LIFTED known knob (like parallel_tool_calls), NOT an extra key — the point is the canonical→per-protocol mapping each encode owns. None = no reasoning requested. Exact provider budgets/objects stay in the row's body_defaults (the escape hatch, §5.3)
    pub stop: Vec<String>,              // empty = no stop sequences
    pub stream: Option<bool>,           // gen field, a tri-state HONORED end to end (§3.2/§4.4): fill_absent folds request > flag/env/file > row body_defaults > brazen's stream-native global default true. serve reads the resolved bool and carries the streaming intent to drive — never silently reverts it. stream:true wire-streams (framed decode); stream:false sends a single-JSON body folded whole by decode_full (config §4.2). The field is typed (not left to `extra`) to intercept the key so the resolved tri-state, not a passthrough false, decides the path. NOT how we detect stream-over (that's Event::End)
    pub output: Option<OutputFormat>,   // portable STRUCTURED-OUTPUT intent; the FOURTH lifted known knob (like reasoning), NOT an extra key — every dialect names JSON-mode/JSON-schema under an irreconcilable spelling each encode owns. None = plain text (the empty-set path). Exact provider structured-output objects stay in the row's body_defaults (the escape hatch, §5.3)
    pub cache_key: Option<String>,      // opaque BRANCH id for the provider's prompt cache; the SIXTH lifted known knob. OpenAI's automatic prefix cache is a replica POOL routed by prompt_cache_key, and a stateless adapter that resends the whole grown transcript lands on whichever replica takes it without one (measured: cache_read 0 on steps 3-4 of a byte-identical append-only ladder). None = absent, the key omitted and the wire byte-for-byte the pre-cache_key shape. Anthropic needs no equivalent (its encoder PLACES cache_control marks itself, anthropic-messages.md §2.10); Google/Ollama have no slot — providers.md §7.1. NO flag/env/file rung, deliberately: the value is per-BRANCH identity, and a config constant would collapse every conversation onto one key
    pub service_tier: Option<ServiceTier>, // portable processing-LANE intent (priority|standard); the FIFTH lifted known knob. Priority processing is request SHAPING, and the two families that have it spell the same lanes differently (OpenAI service_tier:"priority"|"default", Anthropic "auto"|"standard_only" — the asymmetry is providers.md §6.2). None = absent, the key omitted and the provider's default lane taken. Exact vendor lanes (flex/scale) stay in the row's body_defaults (the escape hatch, §5.3)
    pub image: Option<bool>,            // portable IMAGE-OUTPUT intent: "the reply may include an image"; the SEVENTH lifted known knob (bl-842b). One intent, two wire spellings — Google generationConfig.responseModalities:["TEXT","IMAGE"], OpenAI Responses an appended {type:"image_generation"} tool — and a loud ParseInput/64 on the dialects that return no images (providers.md §6.3). None/Some(false) = absent, nothing on the wire. The MODEL stays the caller's (-m): no model-name sniffing
    #[serde(flatten)]
    pub extra: Map<String, Value>,      // adaptive-thinking objects, safetySettings, the exact-budget reasoning escape hatch, … (the long-tail valve only)
}

#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
pub struct Message { pub role: Role, pub content: Vec<Content> }  // ALWAYS a vec; a bare string decodes to vec![Text(..)]

#[derive(Clone, Copy, Debug, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Role { System, User, Assistant, Tool }

// CR-4: NO serde(tag="type"). The request parser needs a custom string-or-object decode for
// Text — a bare wire string ("hi") becomes Content::Text("hi"), an object decodes by its "type"
// discriminant — so Content uses that custom representation (not plain internal tagging, which
// cannot express a bare string and cannot serialize the Text(String) newtype). Content::Text(String)
// stays expressible both ways. This keeps the documented bytes (a bare string, or {"type":"text",…})
// and the type definition in agreement.
#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
pub enum Content {
    Text(String),
    Image { source: ImageSource },
    Document { source: DocumentSource },  // PDFs/files, INPUT-ONLY; mirrors Image exactly (one variant + one source enum). No provider RETURNS a document block → no decode side. Per-dialect reject at encode when the wire lacks a source (providers.md §9 CR-Doc)
    ToolUse { id: String, name: String, input: Value, signature: Option<String> },  // signature = Google thoughtSignature (LOAD-BEARING for Gemini multi-turn function calling); None for dialects without it
    ToolResult { tool_use_id: String, content: Vec<Content>, is_error: bool },
    Thinking { text: String, signature: Option<String>, id: Option<String>, encrypted_content: Option<String> },  // signature = Anthropic thinking signature; id/encrypted_content = OpenAI Responses reasoning-item replay — all LOAD-BEARING, all None for dialects without them
    RedactedThinking { data: String },  // opaque, round-tripped verbatim (CR); the API 400s if altered/reordered/dropped
    ServerToolUse { id: String, name: String, input: Value },  // opaque server-tool invocation (CR-4 resolved); verbatim replay, never folded into ToolUse
    ServerToolResult { kind: String, tool_use_id: String, content: Value },  // opaque server-tool RESULT; `kind` IS the wire tag (open set, suffix-matched at decode), re-emitted verbatim; content = the untouched provider payload (array or error object)
}

#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum ImageSource {
    Base64 { media_type: String, data: String },
    Url { url: String },
}

// DocumentSource is the Image analogue for PDFs/files — the SAME two-variant, `kind`-tagged
// shape, so a Document{Base64|Url} decodes/encodes exactly like an image. A dialect whose
// wire cannot express a given source rejects at encode (ParseInput/64), documented per
// dialect (providers.md §9 CR-Doc) — never a silent drop, never a mistranslation.
#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum DocumentSource {
    Base64 { media_type: String, data: String },
    Url { url: String },
}

// Tools are an OPEN SET — brazen enumerates none, registers none (Registry is for the closed
// sets brazen ships: protocols/auth modes; tools and models are the open sets). The enum
// distinguishes only NORMALIZE vs CARRY, and the harness declares which by the shape it hands
// over. Serde is HAND-ROLLED, keyed on the PRESENCE of the "type" key (NOT serde(untagged) —
// unusable errors): no `type` ⇄ Custom (wire-compatible with the pre-enum struct), a `type`
// ⇄ Provider whose `config` captures EVERY key except type/name, so unknown provider config
// (max_uses, allowed_domains, user_location, …) survives verbatim. Custom is PROJECTED across
// dialects (Anthropic input_schema vs OpenAI function.parameters — that projection is the whole
// value); Provider is CARRIED verbatim to the routed provider only (kind = the wire `type`,
// e.g. web_search_20250305 — brazen has no opinion; a bad kind is the provider's 400).
#[derive(Clone, Debug)]   // hand-rolled Serialize + Deserialize (request_de_tool.rs)
pub enum Tool {
    Custom { name: String, description: Option<String>, input_schema: Value, strict: Option<bool> },  // strict = OpenAI-style strict function calling (structured-output's per-tool sibling); nested in the per-tool object each dialect spells differently (chat function.strict, Responses/Anthropic flat strict), so extra can't reach it; Google/Ollama LACK it → narrowed. None = provider default; omitted from the wire (byte-stable with the pre-knob Custom)
    Provider { kind: String, name: String, config: Map<String, Value> },
}

#[derive(Clone, Debug, Default, serde::Serialize, serde::Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum ToolChoice {
    #[default] Auto,            // OpenAI "auto", Anthropic {"type":"auto"}
    Any,                       // OpenAI "required", Anthropic {"type":"any"}
    Tool { name: String },     // must call this one
    None,                      // tools visible but forbidden
}

// A PORTABLE reasoning-effort intent — one canonical knob every reasoning-capable
// dialect spells differently, lifted out of `extra` precisely so each adapter owns its
// projection (the same rule as ToolChoice / parallel_tool_calls). serde lowercase, so
// "low"/"medium"/"high" on the wire and in config. `budget()` is the SHARED effort→
// thinking-token table for the budget dialects (Anthropic thinking.budget_tokens,
// Google thinkingBudget); `as_str()` feeds the string dialects (OpenAI reasoning effort).
// `floor()` = budget() + REASONING_HEADROOM (4096): the least output cap a budget dialect
// can carry the effort under — read ONCE, by the funnel's couple_budget (config §4.1.2).
#[derive(Clone, Copy, Debug, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "lowercase")]
#[non_exhaustive]
pub enum ReasoningEffort { Low, Medium, High }   // budget(): Low=1024 (Anthropic min), Medium=8192, High=24576

// A PORTABLE processing-LANE intent — one canonical knob, two wire spellings and two
// narrowings (providers.md §6.2). An ENUM, not a bool: "which lane" is a value, and a
// bool would be its lossy is-this-present projection (AGENTS.md). #[non_exhaustive], so
// a further rung (Flex) is additive. `openai()` = "priority"|"default"; `anthropic()` =
// "auto"|"standard_only" — Anthropic has no request-side priority DEMAND (priority is org
// provisioning), so the priority intent is "auto" and the projection is NOT injective.
#[derive(Clone, Copy, Debug, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "lowercase")]
#[non_exhaustive]
pub enum ServiceTier { Priority, Standard }

// A PORTABLE structured-output intent — one canonical knob every structured-output-capable
// dialect spells differently, lifted out of `extra` (same rule as ToolChoice / reasoning).
// Internally tagged on `type` ({"type":"json"} / {"type":"json_schema",…}) so it rides the
// wire and config the same way. `name`/`strict` feed only the dialects whose wire has them
// (OpenAI); Anthropic/Google/Ollama read only `schema` (providers.md §6). Json = JSON mode
// (no schema); Anthropic has no schemaless mode → Json is a documented narrowing there.
#[derive(Clone, Debug, PartialEq, serde::Serialize, serde::Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
#[non_exhaustive]
pub enum OutputFormat {
    Json,
    JsonSchema { name: Option<String>, schema: Value, strict: Option<bool> },  // name/strict skip_serializing_if None
}
```

**Reframes that dissolve branches:**

- **`content` is always `Vec<Content>`.** OpenAI's `"content":"hi"` and Anthropic's `"content":[{"type":"text",…}]` look like two shapes; they are one — a string is `vec![Content::Text(s)]`. The parser dissolves the distinction at decode time; nothing downstream branches on string-vs-list. `ToolResult.content` is likewise `Vec<Content>` (Anthropic allows text+image results; OpenAI sends a string) — same reframe.
- **`Role::Tool` exists even though Anthropic has no tool role.** Anthropic carries tool results inside a `user` message; OpenAI/Mistral use `role:"tool"`. Canonically there is ONE truth: `Role::Tool`. Each adapter owns its own projection — the core never branches on "which provider uses which tool convention."
- **`req.system` and `Role::System` are two *different* facts, not two homes for one.** `req.system` is the **leading, config-/flag-/file-sourced** system prompt (the ergonomic "data transported by bz", §5.5); `Role::System` is a system message at a **specific position** in a transcript a caller re-feeds verbatim. Each adapter projects both deterministically (Anthropic hoists either to its top-level `system`; OpenAI emits both in array order — see the mapping specs), so there is no dedup branch and no drift: the position *is* the distinguishing data. The empty case (`req.system: None`, no `Role::System` message) is the no-system path, not a special case. An auth mode may **mandate** that `req.system` lead with a preamble (a Claude-Code-scoped OAuth token rejects a request whose system does not begin with the Claude-Code line); that is auth-row data prepended to `req.system` in resolution — a body fact, so it cannot ride header-only `Auth::apply` (auth §4.1) — leaving `req.system` still the one leading-system home, now with a mandated lead.
- **`Thinking.signature` is `Option<String>` and must round-trip verbatim.** Anthropic thinking blocks carry an opaque `signature`; the API rejects modified/absent signatures on multi-turn replay. brazen is stateless, but the **caller round-trips** thinking blocks across turns through brazen, so the canonical model must carry the signature unmodified or it destroys the caller's ability to continue. `None` covers providers without the concept (the empty-set rule). Adapters never fabricate a signature — copy through or leave `None`.
- **Reasoning replay is the marquee agent-loop path, so every dialect's opaque reasoning payload has a canonical home (bl-61a9, superseding CR-A2/CR-A5/CR-R3/CR-G2's "low urgency" deferrals).** A `--json` harness running a tool loop with reasoning enabled must rebuild a replayable prior-turn transcript, which requires carrying each provider's opaque blob unmodified: (a) **Anthropic** thinking `signature` (already on `Thinking`) and `redacted_thinking` `data` (on `RedactedThinking`); (b) **Google** `thoughtSignature` — the wire attaches it to `functionCall` parts, and Gemini 2.5 multi-turn function calling **400s** if it is dropped, so it rides `ToolUse.signature` (NOT `Thinking` — it belongs to the tool call it accompanies) and Google's `encode` re-emits it on the `functionCall` part; (c) **OpenAI Responses** reasoning items — the item `id` (`rs_…`) and, when `include:["reasoning.encrypted_content"]` is requested, the `encrypted_content` blob (both on `Thinking`) — so `encode` reconstructs a `{"type":"reasoning",id,summary,encrypted_content}` input item for stateless (`store:false`) replay. Each new field is `Option`, `None` under the empty-set rule for the dialects that lack it; each adapter reads only its own field and never fabricates one. The event-surface carriage of these same facts is §3.2.
- **`Image` and `Document` are the first-class INPUT media, and `Document` mirrors `Image` exactly.** A document/PDF is a first-class content block on every major wire (Anthropic `{type:"document", source:{…}}`; OpenAI chat `{type:"file", file:{…}}` and Responses `input_file`; Gemini `inlineData`/`fileData` with `application/pdf`), so it earns a canonical variant rather than an escape hatch. `Content::Document{DocumentSource}` reuses the `Image` shape: one variant, one `kind`-tagged source enum `Base64{media_type,data}|Url{url}` — additive to the request parse (an old request without documents parses unchanged), one new decode arm, one new encode arm per dialect. **INPUT-ONLY:** no provider RETURNS a document block (documents are prompt inputs, not model outputs), so there is **no decode side** — the empty-set rule covers the response direction. Where a dialect's wire cannot express a given source, the adapter **rejects at encode** with `ParseInput`/64 (the §3.1 unrepresentable-slot rule), documented per dialect — OpenAI Chat rejects `Document{Url}` (its file inputs take no web URL, unlike `image_url`), Google rejects `Document{Url}` (the CR-G3 rule, shared with images), Ollama rejects both (no document slot at all); Anthropic and OpenAI Responses express both. The per-dialect table is providers.md §9 CR-Doc + the mapping specs. **`Image` has since grown a DECODE side (bl-0987, §3.2):** Gemini image models and the OpenAI Responses `image_generation` tool RETURN images, so `ContentKind::Image` is the response mirror of this input variant; `Document` remains input-only. **Boundary held (the ball's own scope note):** documents earn a variant, but this did NOT open a per-**block** `extra` valve — that is a bigger door (it is also where per-message name/metadata pressure would go), so it stays closed until a design pass justifies it; the top-level-request `extra` remains the only long-tail valve. **AUDIO is DEFERRED, with rationale (CR-Audio, not silence):** audio input is a real wire feature (OpenAI `input_audio`, Gemini audio `inlineData`), so an `Audio` variant is the obvious next media block — but it is **not** built here because (i) no consumer needs it yet (the empty-set rule: an unbuilt variant is the honest state, not a gap), (ii) audio carries knobs documents do not (format/sample-rate, transcription-vs-understanding intent) that want their own design pass rather than a reflexive `Image` copy, and (iii) adding it later is **additive** exactly as `Document` was (one variant + one source enum, old requests parse unchanged), so deferring costs nothing. The rationale is written so the empty set is a decision, not an oversight.
- **`RedactedThinking { data }` is opaque and round-trips verbatim**, exactly like a signature. Anthropic emits `redacted_thinking` blocks whose `data` is an encrypted payload; the API 400s if `thinking`/`redacted_thinking` blocks are altered, reordered, or dropped on multi-turn replay, so the caller must round-trip them through brazen untouched. It is its own variant (not a lossy hack folded into `Thinking`) so the bytes are carried verbatim. Adapters without the concept simply never produce it (the empty-set rule).
- **`ServerToolUse`/`ServerToolResult` are opaque and round-trip verbatim (CR-4 resolved)** — the `RedactedThinking` rule applied to provider-executed tool blocks. brazen executes nothing: server tools ran on the provider before the bytes arrived; brazen's three jobs at this boundary are TRANSLATE (project declarations), CLASSIFY (a server result is done, never pending — folding `server_tool_use` into `ToolUse`, or dropping the result, makes the API demand a nonexistent client `tool_result` and 400 on replay), and ROUND-TRIP (verbatim). The result's wire tag is an **OPEN SET carried as data** — `kind` holds it (`web_search_tool_result`, `code_execution_tool_result`, …), decode matches the `_tool_result` SUFFIX (excluding the client `tool_result`), encode re-emits it untouched — the `model` open-set rule applied to result blocks, so the whole family round-trips with zero per-tool knowledge. No `WebSearch`/citation normalization; betas are the caller's row `beta_headers` data. Only the Anthropic adapter produces/replays these; the empty-set rule covers the rest (google drops them; openai/ollama/responses reject a transcript carrying them — providers.md §9).
- **`req.system` (`Option<Vec<Content>>`) and `ToolResult.content` (`Vec<Content>`) stay permissive** — the canonical model is the single source of truth and holds any `Content`. An adapter targeting a **text-only wire slot** (e.g. a provider whose system field or tool-result field accepts only text) that receives non-`Text` content **rejects at `encode`** with `ErrorKind::ParseInput` (exit 64) — a documented runtime degradation, not a type change. The permissive type stays one truth; the narrowing is the adapter's, surfaced as an error rather than a silent drop.
- **`ToolChoice` is a typed enum, not an `extra` knob** — all providers express the same four intents under different spellings ("lift known knobs explicitly"). The same rule lifts **`parallel_tool_calls: Option<bool>`**: OpenAI spells it as a top-level field, Anthropic as `tool_choice.disable_parallel_tool_use` — one canonical knob, each adapter owning its projection. It is *not* an `extra` key precisely because Anthropic nests it, which the top-level `extra` valve cannot reach.
- **`reasoning: Option<ReasoningEffort>` is the third lifted knob, and the cleanest case for it.** Every reasoning-capable dialect names the same idea — "think harder" — under an irreconcilable spelling: OpenAI Responses `reasoning:{effort}`, OpenAI Chat `reasoning_effort`, Anthropic `thinking:{type:"enabled",budget_tokens:N,display:"summarized"}`, Google `thinkingConfig:{thinkingBudget:N,includeThoughts:true}`, Ollama `think:true`. The `extra` valve could carry exactly ONE of these spellings; routing the same intent to whichever dialect is in play is precisely the canonical→per-protocol mapping, so it is a TYPED field each `encode` projects (effort→budget via the shared `ReasoningEffort::budget()` for the budget dialects, `as_str()` for the string ones), not a passthrough. The escape hatch for a value brazen's enum can't express (an exact budget, an adaptive object, a per-effort override) stays the row's `body_defaults` (§5.3): a provider-shaped reasoning object pinned there rides `req.extra` to the wire verbatim, and the typed knob wins on a same-named key through every encoder's one `extra` fold (so `--reasoning high` overrides a `body_defaults` object, never silently both). A backend that rejects reasoning lists the canonical key `reasoning` in `unsupported_body_keys`, stripped pre-encode like any forbidden param (config §4.1.1). `--thinking` is the unrelated DISPLAY projection (§5.3) — it never reaches the body.
- **`output: Option<OutputFormat>` is the FOURTH lifted knob** (the same case as `reasoning`). Every structured-output-capable dialect names the same two ideas — "reply with JSON" and "reply matching THIS schema" — under an irreconcilable spelling: OpenAI Chat `response_format:{type:"json_schema",json_schema:{name,schema,strict}}` / `{type:"json_object"}`, OpenAI Responses `text:{format:{type:"json_schema",name,schema,strict}}` (FLAT under `format`, no `json_schema` wrapper — the one shape that differs from Chat, providers §6) / `{type:"json_object"}`, Google `generationConfig.responseMimeType:"application/json"` (+ `responseSchema` for the schema variant), Ollama top-level `format:"json"` / `<schema object>`, Anthropic `output_config:{format:{type:"json_schema",schema}}` (GA, no beta header; SCHEMA-ONLY — no schemaless JSON mode). The `extra` valve could carry exactly ONE of these spellings and the Google/Ollama ones nest or rename, so it is a TYPED field each `encode` projects, not a passthrough. `OutputFormat::JsonSchema{name,strict}` carry the OpenAI-only fields (`name` defaults to `"response"` where the dialect requires it; the schema-only dialects read just `schema`); `OutputFormat::Json` is schemaless JSON mode. **The narrowings, documented not silent (CR-R1):** Anthropic's wire LACKS a schemaless JSON mode, so `Json` is OMITTED there (like `stop` on Responses), and Google/Ollama LACK `name`/`strict`, so those fields drop. The escape hatch for a value the enum can't express stays the row's `body_defaults` (a provider-shaped `response_format`/`responseSchema`/`output_config` object rides `req.extra` verbatim), and the typed knob WINS on a same-named key through every encoder's one `extra` fold. A backend that rejects structured output lists the canonical key `output` in `unsupported_body_keys`, stripped pre-encode (config §4.1.1). **`Tool::Custom.strict` is the per-tool sibling**, lifted the same way (it too nests inside the per-tool object `extra` cannot reach): OpenAI Chat `function.strict`, Responses/Anthropic flat `strict`; Google/Ollama LACK it → narrowed. Before it was lifted a wire `strict` on a custom tool was silently dropped by the `Custom` decode — exactly the anti-pattern lifting a known knob dissolves.
- **`image: Option<bool>` is the SEVENTH lifted knob** (providers.md §6.3, bl-842b). "The reply may include an image" is ONE intent that the two image-producing dialects spell irreconcilably — Google as a generation-config modality (`generationConfig.responseModalities:["TEXT","IMAGE"]`), OpenAI Responses as a native typed tool appended to `tools` (`{"type":"image_generation"}`) — exactly the `reasoning` case (a token budget on one wire, an effort string on another). An `extra` key could carry only one of those spellings; a caller had to hand-build the request body to reach either. A **bool**, not an enum: the fact has no value beyond present/absent (the modality list and the tool's own config stay reachable verbatim through `body_defaults`/`extra` and `Tool::Provider`, and a caller-declared `image_generation` tool is never duplicated). Anthropic, OpenAI chat, Ollama and `claude_code` return no images, so `Some(true)` REJECTS there (`ParseInput`/64) — the §3.1 loud-narrowing rule, never a silent drop. `--image` never picks the model: an image-capable model is the caller's `-m`, because inferring it from a model name is the structural sniffing §2 forbids.
- **`cache_key: Option<String>` is the SIXTH lifted knob** (providers.md §7.1). Prompt-cache ROUTING is request shaping, and only the OpenAI family spells it (`prompt_cache_key`, Chat and Responses alike), so an `extra` key would carry that one spelling to whatever dialect the request was re-routed to. A `String` and not a structured id: the value is OPAQUE — brazen neither generates nor inspects it, and the provider is the authority on what it accepts. `None` = absent, the empty-set path, byte-identical to the pre-knob wire. Anthropic is a narrowing with a REASON rather than a gap: its cache is addressed by the marked prefix this adapter places itself (anthropic-messages.md §2.10), so there is no caller id to send; Google/Ollama/claude_code have no slot at all. Unlike every other lifted knob it takes **no config rung** (§5.10.3's frozen flag surface gains nothing, and `PartialConfig` no field): branch identity is per-request by definition, so a `--cache-key` flag or a file key would collapse every conversation on the box onto one key — the mis-routing the knob exists to fix. The row-level decline is the usual one (`unsupported_body_keys = ["cache_key"]`, config §4.1.1).

- **`service_tier: Option<ServiceTier>` is the FIFTH lifted knob** (providers.md §6.2). Priority processing is request SHAPING, not an extra-valve key: the two families that have it spell the same two lanes irreconcilably — OpenAI `service_tier:"priority"|"default"` (Chat and Responses alike), Anthropic `service_tier:"auto"|"standard_only"` — and `extra` could carry exactly ONE of them, so it is a TYPED field each `encode` projects. It is an ENUM, not a `priority: bool`: "which lane" is a value, and the bool would be its lossy is-this-present projection (the AGENTS.md "widen it to carry the value" rule); `#[non_exhaustive]` keeps a further rung (`Flex`) additive. **The Anthropic asymmetry, recorded not silent:** Anthropic has no request-side priority DEMAND — priority capacity is org provisioning — so the priority intent projects to `"auto"` (spend it if provisioned, else standard), which is ALSO Anthropic's default, making the projection non-injective; the ingress inverse therefore lifts only the unambiguous `"standard_only"` and leaves `"auto"` on the valve. Google/Ollama/claude_code have no lane field at all → documented narrowings (omit). A vendor lane the enum cannot spell (OpenAI `flex`/`scale`) stays the row's `body_defaults` escape hatch, and the typed knob wins on a same-named key through every encoder's one `extra` fold; a backend that rejects the key lists `service_tier` in `unsupported_body_keys` (config §4.1.1). The response-side ECHO of the served tier stays dropped — that is a `Usage`/event-vocabulary question, not this knob's.
- **Prompt caching is adapter-internal POLICY, not canonical surface.** There is no `cache` field, no flag, and no config key — the harness knows only brazen, never a provider's cache dialect, so nothing on the canonical request may name anchors, TTLs, or marker caps. The Anthropic encoder places `cache_control` marks AUTOMATICALLY from the request's own shape (the full policy — head/rolling/intermediate marks, eligibility, TTL-omit — is anthropic-messages.md §2.10; the cross-provider view is providers.md §7); OpenAI Responses/Chat, Google, and Ollama cache by prompt PREFIX automatically, with zero code and nothing declared. Placement is mechanism, tunable later with no interface change. The caller observes the outcome through the response-side `cache_read_tokens`/`cache_write_tokens` (§3.2 Usage); the escape from the policy (e.g. a non-recurring replay that must not pay the write premium) is `--raw`. A typed opt-out/intent field is ADDITIVE later if real usage demonstrates the need.
- **Unknown top-level request keys are *forwarded*, not rejected.** `#[serde(flatten)] extra` is the long-tail valve (`reasoning_effort`, `safetySettings`, …): a key brazen doesn't model lands in `extra` and is passed to the provider verbatim. The cost, owned: a **misspelled** canonical field (`temperatue`) silently becomes a passthrough knob and surfaces as an upstream 4xx, not a local exit 64 — brazen does not validate the long tail.
- **The canonical request carries NO version handshake — it grows only additively (the §3.2 `v=1` contract, request-side).** Unlike the event stream, `CanonicalRequest` has no `v` field, and it needs none: a request is data a caller writes, brazen decodes the fields it models and forwards the rest through `extra` (above), so the request vocabulary grows exactly the way the event vocabulary does — a new capability is a new **typed field** (`reasoning`, `output`, `Content::Document`, `Tool::Custom.strict`, `Thinking.{id, encrypted_content}`, `ToolUse.signature`, …), added `#[serde(default)]`/`Option` so every prior request still parses byte-for-byte unchanged and no consumer that omits it is affected. There is nothing to version because nothing is removed or re-typed silently: a removal, rename, or semantic change to an existing field is the only breaking move, and — like an event `v` bump — it is held for the 0.1.0 freeze. Additive typed growth is the discipline; the handshake the event stream needs (a consumer parses bytes brazen produced) has no request analogue (brazen parses bytes a caller produced, tolerantly).

### 3.2 The canonical streaming Response (the Event taxonomy)

**Output is a STREAM, always — even when the wire is not.** brazen's canonical output is a blocking incremental `Iterator` of `Event`s whatever the wire shape: a `stream:true` 2xx is a framed SSE/NDJSON stream, a `stream:false` 2xx is a single aggregate JSON body. The `stream` field is a tri-state HONORED end to end (§3.1, §4.4, config §4.2): `serve` reads the resolved bool — request > flag/env/file > row `body_defaults` > brazen's stream-native global default `true` — and CARRIES the streaming intent to `drive`, which routes the 2xx body through the matching fold. It is never silently reverted: a flag is either honored or errored, never ignored-and-overridden. The whole-body fold is the single-source mechanism here: a non-stream response IS the aggregate the stream emits, so each protocol's `decode_full` reconstructs the synthetic event sequence the stream would have produced and REPLAYS it through the SAME `decode`-internal helpers (explode→replay — no second parser). That fold — non-stream-response-IS-the-stream, the same `Event` vocabulary, the response stored once — is shared by every provider for BOTH the **non-2xx error body** (§3.4, §8: framed as one whole-body `Frame` carrying the status, decoded once via `decode`) AND the **non-stream 2xx body** (drained whole, decoded once via `decode_full`). Exact non-stream wire bytes — bypassing encode entirely — remain `--raw`'s territory (§5.4). **A non-stream fold MUST yield a terminal verdict.** An empty or finish-less 200 aggregate (`{}`, `{"choices":[]}`) folds through `choices[0]`-Null tolerance to a bare `MessageStart` — no `Finish`, no `Error` — which would exit 0 as a **silently-empty successful turn**. So after `decode_full`, `run` checks the folded events for a terminal verdict (a `Finish` OR an `Error`); a fold that carries **neither** is a malformed aggregate and `run` appends an in-band **`Error{Transport}`** (exit 69, "no completion"). `Transport`, not `ParseInput`/64: the request was well-formed — it earned a `200` — so the fault is the *response*, the response-side malformed default the decoders already use ("safe default: retryable, exit 69") and the non-stream mirror of the streaming fold's own premature-EOF `Transport` error (§5.6); `ParseInput` is the OUR-input kind (a bad stdin request / an unrepresentable encode), never a provider body. A dialect with a **native in-body terminator** (`openai_responses`' `response.completed`) always folds to a `Finish`, so its empty aggregate is a degenerate *success* the guard leaves untouched — the guard fires only on a genuinely verdict-less body. This is an **additive** guarantee (an `Error` on a path that previously exited 0 silently) — no `EVENT_SCHEMA_VERSION` bump.

```rust
// CR-4: Event KEEPS serde(tag="type"). All its variants are struct/unit, and Usage/Error are
// newtype-of-STRUCT, which internal tagging handles. Event::Raw(Vec<u8>) is NEVER serde-serialized
// (raw mode writes bytes verbatim via RawSink, §5.4) — it is marked serde(skip) so it imposes no
// serde constraint on the tagged enum. Every open enum below is #[non_exhaustive] and carries an
// `Other` catch-all so the v=1 forward-compat contract (below) holds on BOTH surfaces — a new Rust
// variant never breaks a match, a new wire value never breaks a decode.
#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
#[non_exhaustive]
pub enum Event {
    MessageStart { v: u8, id: Option<String>, model: Option<String>, role: Role },  // v = event-schema version (currently 1)
    ContentStart { index: u32, kind: ContentKind },
    ContentDelta { index: u32, delta: Delta },
    ContentStop  { index: u32 },
    Usage(Usage),
    Finish { reason: FinishReason },
    Error(CanonicalError),
    #[serde(skip)]
    Raw(Vec<u8>),   // only under --raw; written verbatim by RawSink, never serde-serialized
    End,            // THE provider-agnostic terminator
    #[serde(other)]
    Other,          // an unknown event `type` decodes here (internal tagging's skip path), never an error
}

// CR-4: ContentKind uses EXTERNAL tagging, rendering "kind":{"text":{}} / {"tool_use":{…}} exactly
// as the §5.2 sample shows (internal tagging could not). Serialize/Deserialize are HAND-ROLLED (not
// derived): external tagging's derive has no #[serde(other)], so the forward-compat `Other(Value)`
// catch-all — which carries an unknown kind's whole {tag: body} object verbatim for passthrough — is
// dispatched by hand. The known variants render byte-identically to the former derive.
#[derive(Clone, Debug)]   // hand-rolled Serialize + Deserialize (event_serde.rs)
#[non_exhaustive]
pub enum ContentKind {
    Text {},
    ToolUse { id: String, name: String },
    Thinking { id: Option<String> },   // id = OpenAI Responses reasoning-item id (rs_…), surfaced at block open; None for Anthropic/Google (bl-61a9). Serializes {"thinking":{}} when None (byte-compatible)
    RedactedThinking { data: String },   // Anthropic opaque blob, present AT block open (mirrors ServerToolResult's inline-content-at-start); the data is now CARRIED through the stream (bl-61a9, was empty)
    Image { media_type: String },   // a model-RETURNED image (bl-0987): the media type at block open (identity before content); the bytes follow as ImageDelta base64 fragments. Gemini image models and the OpenAI Responses image_generation tool produce it; every other dialect is the empty set
    ServerToolUse { id: String, name: String },   // opaque server-tool invocation (CR-4 resolved); streams start+json_delta+stop like ToolUse
    ServerToolResult { kind: String, tool_use_id: String, content: Value },   // opaque server-tool RESULT; `kind` is the DYNAMIC wire tag (open set, suffix-matched), serialized as the one-entry map keyed by it: "kind":{"web_search_tool_result":{…}}; full content INLINE at ContentStart, no deltas
    Other(serde_json::Value),   // unknown kind, verbatim {tag: body} — never an error (the v=1 contract)
}

// CR-4: Delta uses EXTERNAL tagging so a newtype variant serializes as "delta":{"text_delta":"Hel"}.
// Like ContentKind it hand-rolls Serialize/Deserialize to add the `Other(Value)` forward-compat catch-all.
#[derive(Clone, Debug)]   // hand-rolled Serialize + Deserialize
#[non_exhaustive]
pub enum Delta {
    TextDelta(String),
    JsonDelta(String),       // tool-call argument fragments (string, NOT a parsed Value)
    ThinkingDelta(String),
    SignatureDelta(String),  // opaque signature for the block at this index (bl-61a9): Anthropic thinking `signature_delta` (folds to Thinking.signature) AND Google `thoughtSignature` on a functionCall part (folds to ToolUse.signature) — ONE grain: "the signature for block N". Wire-arrival order preserved (arrives just before the block's stop)
    EncryptedReasoningDelta(String),  // OpenAI Responses reasoning `encrypted_content` (bl-61a9): a close-adjacent opaque blob folding to Thinking.encrypted_content, emitted just before the reasoning block's stop (the wire reveals it on the output_item.done). A Delta, not a ContentStop field — the terminator stays a pure, uniform `{index}` for every block kind
    ImageDelta(String),      // standard-alphabet base64 TEXT fragments of an Image block's bytes (bl-0987): concatenate, then decode once — the json_delta assemble-then-parse discipline, never a parsed byte vector on the event
    Other(serde_json::Value),   // unknown delta, verbatim {tag: body} — never an error
}

// Token counts; names are token-explicit (Anthropic input_tokens/output_tokens/cache_*_input_tokens,
// OpenAI prompt_tokens/completion_tokens) — frozen with the rest of the v=1 vocabulary.
// #[non_exhaustive]: a future counter is additive (out-of-crate: Usage::default() + field set).
#[derive(Clone, Debug, Default, serde::Serialize, serde::Deserialize)]
#[non_exhaustive]
pub struct Usage {
    pub input_tokens: Option<u32>,
    pub output_tokens: Option<u32>,
    pub cache_read_tokens: Option<u32>,
    pub cache_write_tokens: Option<u32>,
    // The call's WHOLE prompt, cached slices included — the one counter whose meaning
    // does not depend on which provider answered (the containment rule below). Derived
    // by the decoder that knows the shape; None exactly when input_tokens is.
    pub input_total_tokens: Option<u32>,
    // Reasoning tokens, where the provider serves the split (Google thoughtsTokenCount,
    // OpenAI *_tokens_details.reasoning_tokens); output_tokens then EXCLUDES them. None
    // (omitted) where no split is served (Anthropic, Ollama): unknown, never 0.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub thinking_tokens: Option<u32>,
    // The counters' DENOMINATOR, not a counter: the resolved model row's context window
    // (model-discovery §3, §5.5), carried in-band so a consumer needs no --list-models
    // call. No provider serves it on a generation response — decoders leave it None and
    // run::drive stamps it from the cache row. serde(default) + skip_serializing_if:
    // omitted, never null, when the row states none (grows-only, byte-identical).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub context_window: Option<u32>,
}

// No serde derive: FinishReason HAND-ROLLS Serialize/Deserialize into a FLAT map
// keyed on `reason` (not a `#[serde(tag)]` derive — a derived adjacently/internally
// tagged enum cannot emit the bare unit-as-string + sibling fields the wire needs).
// `Event::Finish` carries it `#[serde(flatten)]`, so the on-wire shape is
//   {"type":"finish","reason":"stop"}                         // every unit variant
//   {"type":"finish","reason":"refusal","category":"…","explanation":null}  // Refusal's two fields, flat siblings
//   {"type":"finish","reason":"<unknown>"}                    // Other(String): the literal string in `reason`
#[non_exhaustive]
pub enum FinishReason {
    Stop,                                                   // end_turn / "stop" / STOP / done
    Length,                                                 // max_tokens / "length" / MAX_TOKENS
    ToolUse,                                                // tool_use / "tool_calls"
    StopSequence,                                           // stop_sequence
    Refusal { category: String, explanation: Option<String> },  // arrives as HTTP 200, exit 0; category+explanation are flat sibling keys
    Pause,                                                  // Anthropic pause_turn (resumable agentic flow)
    Other(String),                                          // unknown reason — string passes through `reason` verbatim, never panics
}
// Serialize: serialize_map → "reason":"<variant>", plus "category"/"explanation" for Refusal.
// Deserialize: read {reason, category?, explanation?}, match `reason` → variant, unknown → Other(reason).
```

- **`MessageStart.v` is the event-schema version** — the one handshake a harness pins to. It is the first field of the first event on every non-`--raw`, non-error stream (currently `1`); a backward-incompatible change to the `Event` vocabulary bumps it, so a consumer can refuse a version it doesn't understand instead of mis-parsing. A stream that errors before any `MessageStart` carries no `v` — a consumer that gets `Error` first needs no version to act. `v` is stamped from a single `EVENT_SCHEMA_VERSION` const by the `Event::message_start` constructor — adapters build `MessageStart` through it and never retype the number, so it stays one source (the mapping specs map only `id`/`model`/`role`).
- **`ContentStart` and `ContentDelta` are deliberately separate** — block-open is not folded into the first delta. Anthropic streams `content_block_start` (carrying tool id/name *before* any argument bytes); OpenAI reveals `tool_calls[i].id`+`.function.name` on the first chunk. Keeping them separate lets the OpenAI adapter *synthesize* a `ContentStart{ToolUse{id,name}}` the first time an index appears, so **identity always precedes content for every block on every provider** — the consumer never needs a "did I see the id yet?" branch.
- **`Usage` fields are `Option`, never fabricated `0`.** A provider that never reports `cache_read_tokens` leaves it `None`; `0` would be a lie ("zero cache hits" vs "unknown"). Cumulative; emitted whenever a provider reveals it. The four fields are **token-explicit** (`input_tokens`/`output_tokens`/`cache_read_tokens`/`cache_write_tokens`) — they count tokens (mapping from Anthropic `input_tokens`/`output_tokens`/`cache_read_input_tokens`/`cache_creation_input_tokens` and OpenAI `prompt_tokens`/`completion_tokens`), so the names say so. The `{"type":"usage",…}` NDJSON line carries those exact keys (§5.2). **`context_window` rides the same struct but is NOT a counter** — it is the counters' denominator, the resolved model row's input token limit (model-discovery §5.5), carried in-band from the cache read `serve` already performs so a consumer that never lists still computes context fullness. No provider reports it on a generation response, so it has ONE stamp site (`run::drive::canonical_events`, the carry-the-fact rule that already governs the 404 hint and `Retry-After`), and a row that states no window leaves the key OFF the wire — `skip_serializing_if`, not `null`, so a window-less stream stays byte-identical to the pre-window shape.

  **The four counters are each provider's own number, and the providers disagree about what the prompt counter contains** (bl-d192). Anthropic's `input_tokens` is documented as "the number of input tokens which were not read from or used to create a cache", so `cache_read_input_tokens` and `cache_creation_input_tokens` sit BESIDE it — "mutually exclusive segments", and Anthropic's own docs give `total_input_tokens = cache_read + cache_creation + input_tokens`. OpenAI chat (`prompt_tokens` ⊇ `prompt_tokens_details.cached_tokens`), OpenAI Responses (`input_tokens` ⊇ `input_tokens_details.cached_tokens`) and Google (`promptTokenCount`, documented as "still the total effective prompt size meaning this includes the number of tokens in the cached content") all CONTAIN theirs; Ollama reports no cache counter at all. So `input + output + cache_read + cache_write` — the obvious total — is right on Anthropic and bills the cached slice TWICE on the other three, with the inflation growing with the hit rate: a measured 93,556-token prompt billed as 185,336, +25% over one agent tree, enough to trip a declared 2,000,000-token ceiling one model call from the answer.

  **So the decoder answers it: `input_total_tokens` is the canonical prompt total**, computed where the containment fact lives (`Usage::with_input_total`, one home, called by all five decoders) — the carry-the-fact rule that already governs the 404 hint and `Retry-After`. The consumer's rule is protocol-free: **this call consumed `input_total_tokens + output_tokens + thinking_tokens`** (absent `thinking_tokens` adds nothing; under `usage_fold_thinking` it is already inside `output_tokens`), and context fullness is `input_total_tokens / context_window`. The four provider counters are left byte-identical, so each still checks against that provider's own dashboard, and `cache_read`/`cache_write` still answer "how much of it was cached" — the question they exist for. On three protocols the total EQUALS `input_tokens`; that is those providers' accounting coinciding with the definition, not the field being a copy. Usage events are partial (Anthropic's `message_start` carries the prompt, its `message_delta` only the output), so a consumer merges a stream's usage events **per field, last wins**, then adds — never sums a per-event total.

  **Thinking is its own counter (bl-2042), the same containment disagreement on the output side.** Google's `candidatesTokenCount` EXCLUDES reasoning (served beside it as `thoughtsTokenCount`); OpenAI chat `completion_tokens` and Responses `output_tokens` CONTAIN it (sliced out as `*_tokens_details.reasoning_tokens`); Anthropic `output_tokens` and Ollama `eval_count` contain it with no slice served. Folding thinking into `output_tokens` makes one counter shadow another and forces the consumer to learn each provider's internals, so the decoder answers once (`Usage::with_thinking`, the sibling of `with_input_total`): `thinking_tokens` carries the served split, and `output_tokens` is the ANSWER wherever that split is known — Google's number as served, OpenAI's total minus `reasoning_tokens` (a derivation from two served facts). Where no split is served, `thinking_tokens` is `None` (unknown, never `0`) and `output_tokens` stays the provider's number, thinking included — nothing can separate it. `thinking_tokens` is `skip_serializing_if` like `context_window`, so a split-less stream is byte-identical to the prior shape. **The industry convention (thinking inside output) is a KNOB, not a row datum**: `usage_fold_thinking` (config §2, default off) is the consumer's accounting preference, applied at the one stamp site beside the context window (`run::drive::canonical_events`, `Usage::fold_thinking`) — `output_tokens += thinking_tokens` where both are known, `thinking_tokens` still reported. The ingress masquerades force it on: their clients read OpenAI/Anthropic usage, whose `completion_tokens`/`output_tokens` contain reasoning (ingress.md §3). On the two OpenAI dialects this changes the default meaning of `output_tokens` (it no longer contains reasoning) — a semantic change the `v=1` rule below would send to a bump, taken instead by operator ruling (2026-09-29) because the old value was the shadowing bug itself and the knob restores it exactly: a consumer wanting the served total sets `usage_fold_thinking`.

  **Why additive and not a re-definition.** Two other shapes were weighed. Normalizing the three contained decoders DOWN (subtracting the cached slice out of `input_tokens`) makes the four counters disjoint slices whose sum is the consumption — one meaning, no new field — and normalizing Anthropic UP does the same in the other direction; both are cleaner end states. Both are also a **semantic change to an existing `v=1` value**, which this section's own bump rule ("`v` bumps ONLY for a removal, rename, or semantic change") sends to `EVENT_SCHEMA_VERSION = 2` and a migration for every pinned consumer. An added counter is the additive change `v=1` explicitly permits, needs no coordination, and does not foreclose either: **deferred to the `v=2` cut** — if the vocabulary is ever versioned up, fold the total into a disjoint `input_tokens` and delete this field. Documenting the per-protocol shape WITHOUT surfacing it was rejected outright: the protocol is not on the event, so a consumer could not act on the documentation.
- **Refusal is a `Finish`, NEVER an `Error`.** A refusal arrives as HTTP 200 with `stop_reason:"refusal"`. Modeling it as an error would invent a second representation of "the request succeeded" and force a non-zero exit on a 200. `category` is `String` (open, growing set per the API) and `Other(String)` defends the top-level reason field — neither panics on an unknown value.
- **`ContentKind::RedactedThinking { data }` mirrors the request-side `Content::RedactedThinking`.** Streamed redacted-thinking blocks open with this kind carrying the opaque `data` INLINE at `ContentStart` (the wire delivers it on the block open, exactly like `ServerToolResult`'s inline content — no streamed delta follows), so a `--json` harness can rebuild the block for replay (bl-61a9; the data was previously dropped). Adapters without the concept never emit it (the empty-set rule).
- **A model-RETURNED image is `ContentKind::Image{media_type}` + `Delta::ImageDelta` base64 fragments + `ContentStop` (bl-0987) — the response mirror of the request-side `Content::Image{Base64}`, and the fix for a silent drop.** Two dialects return images — Gemini image models (`parts[].inlineData{mimeType,data}` in the candidate, requested by `generationConfig.responseModalities:["TEXT","IMAGE"]`) and the OpenAI Responses `image_generation` tool (an `image_generation_call` output item whose `result` is the base64) — and until this ball BOTH decoders dropped them under the unknown-provider-block rule below (Google's part loop had no `inlineData` arm; Responses' `item_added` returns `[]` on an unknown item type), which violated the §3.1 loud-never-silent media rule in the one direction it did not cover. Design points: **(1) Grain.** The bytes ride as base64 *text* fragments, not an inline `Vec<u8>` at `ContentStart` — a PNG is megabytes, base64 is what both wires carry, and the fragment grain keeps each event bounded by the provider's own chunking; identity (`media_type`) is at block open, per the identity-before-content rule. Both known wires deliver the whole image in one frame, so today each block is one delta — the grain is chosen for the vocabulary, not the current chunking. **(2) Progressive renders are ignored.** Responses `partial_image` events are complete intermediate images, not appendable fragments, so they have no place in an append-only delta stream; only the final `result` decodes, and `--raw` reaches the partials. **(3) The request side IS a lifted knob — `image` (bl-842b, reversing the original ruling).** bl-0987 first held that the two wires reach image output by different MECHANISMS (a modality on Google, a tool on Responses) and so left both on existing signals; in use that forced every caller to hand-build a request body, and the reasoning was wrong by this spec's own standard — `reasoning` is also one intent with mechanically different spellings. `--image` / the typed `image` field now projects per dialect (providers.md §6.3); the raw spellings stay reachable. **(4) Replay is a user turn.** The fold recipe (canonical-protocol §3.3) rebuilds `Content::Image{Base64}`; a caller replays it as USER input (`-f bz-<hash>.png`), the stateless editing pattern each producing dialect documents — no dialect's assistant slot is promised to carry it, and none is changed here. **(5) No `id`.** The Responses item id (`ig_…`) is a stored-state handle (`store:true` multi-turn reference); brazen's replay is stateless, so the variant carries none — additive if a consumer ever needs it, exactly as `Thinking.id` was. **Additive under `v=1`** — one kind, one delta; a pinned consumer routes both to `Other`. `Document` stays input-only (no wire returns one). Text-mode rendering is §5.3.
- **Reasoning-replay payloads ride the event surface so a `--json` harness can rebuild replayable transcripts (bl-61a9, the §3.1 request-side facts carried on the stream).** Three opaque provider blobs travel by the grain that matches their wire arrival: (1) an **opaque signature** for a block arrives as `Delta::SignatureDelta(String)` — Anthropic emits it as the `signature_delta` just before a thinking block's stop; Google's `functionCall` `thoughtSignature` (a block-open part property) is surfaced as this same delta on the tool block. A sink folds it onto the open block's signature slot (`Content::Thinking.signature` or `Content::ToolUse.signature`) — ONE grain for "the signature for block N", so `ContentKind::ToolUse` is unchanged. (2) The **OpenAI Responses reasoning-item id** rides `ContentKind::Thinking { id }` (identity known at block open, like `ToolUse.id`). (3) The **Responses `encrypted_content`** rides `Delta::EncryptedReasoningDelta(String)`, emitted just before the reasoning block's stop (the wire reveals it on `output_item.done`); it folds onto `Content::Thinking.encrypted_content`. Carriage decision (§3.2 grain): `encrypted_content` is a Delta, **not** an optional `ContentStop` field, so the terminator stays a pure uniform `{index}` for every block kind. **All additive under the `v=1` contract** — two new `Delta` variants and two new struct-variant fields (each `Option`, omitted-when-`None` so existing bytes are unchanged); no `EVENT_SCHEMA_VERSION` bump (a pinned consumer routes an unknown delta to `Delta::Other` and ignores an unknown field).
- **The `v=1` forward-compat contract — the vocabulary only GROWS within a `v`.** A consumer pinned to `v=1` **MUST ignore** an unknown event `type`, content `kind`, or `delta` variant — and unknown object fields — rather than erroring. So **adding** a new event/kind/delta (or a field on an existing one) is *additive*: it does not bump `v`. `v` bumps **only** for a removal, a rename, or a semantic change to an existing value. The types honor this on both surfaces: every open enum is `#[non_exhaustive]` (a new Rust variant never breaks a downstream `match`) and carries an `Other` catch-all so an unknown wire value **decodes** to `Other` instead of failing. The `Usage` struct is `#[non_exhaustive]` too — a new token counter is additive (a downstream reader keeps compiling; out-of-crate construction is `Usage::default()` + field assignment, since the struct literal is in-crate-only) — `Event::Other` (the `#[serde(other)]` skip path) drops the unknown payload; `ContentKind::Other`/`Delta::Other` carry it verbatim for passthrough; `FinishReason::Other` carries the unknown reason string; `ErrorKind::Other` carries the unknown error-kind tag. This dissolves what used to be a `FinishReason`-only tolerance into the general rule (`Other` is the general path; the named variants are its known cases), and serde already ignores unknown object fields by default. **The error event has no version gate, so it is tolerant by construction — NOT frozen.** `CanonicalError`/`ErrorKind` carry no `v` (an error-first stream emits no `MessageStart`, §3.3) — a consumer that gets `Error` first has no version to read. A shipped binary cannot be made tolerant retroactively, so the tolerance must ship *before* the 0.1.0 freeze: `ErrorKind` is `#[non_exhaustive]` **and** carries an `Other` catch-all (its hand-rolled serde routes any unrecognized snake_case `kind` to `Other`, verbatim), so the error schema grows *additively* under the very same `v=1` rule as the rest of the vocabulary — a future kind decodes to `Other`, never errors. Only a removal/rename/semantic change is forbidden (with no `v` to refuse it, it would silently break a pinned consumer, and is unfixable after ship).
- **An unknown PROVIDER block is silently DROPPED on decode — the forward-compat tolerance turned toward the wire, deliberately and with no diagnostic channel.** The `v=1` `Other` tolerance above is the *consumer* edge (an unknown value in brazen's OWN NDJSON). The *provider* edge is its mirror: when a `Protocol::decode` state machine meets a native content-block type it does not model, it leaves the block **untracked** — emits no `ContentStart`, so the block's later deltas and stop fall through to `[]` — rather than inventing a `ContentKind::Other` or raising an error. This is intentional: a provider that adds a new native block type must never break a decode, and brazen has no faithful canonical rendering of a block it has never seen (unlike its own vocabulary, where `Other` carries the verbatim `{tag: body}`). The owned cost, stated plainly: the drop is **invisible** — no event, no warning, no counter, no `provider_detail` note — so a genuinely meaningful new block is lost without a signal until brazen learns it; the escape for a caller who needs the exact bytes is `--raw` (§5.4). It is the OPPOSITE of the request edge, where an unmodeled content-block `type` is a hard `ParseInput`/64 (our own input is validated; a provider's output is tolerated), and it is the drop the sse-decoder spec's decisions list also owns (sse-decoder §12).
- **Server-tool BLOCKS are RESOLVED (CR-4); only the usage COUNTER stays deferred.** Anthropic's `server_tool_use` and the open `*_tool_result` block family now have canonical kinds — `ContentKind::ServerToolUse{id,name}` / `ContentKind::ServerToolResult{kind,tool_use_id,content}` above, mirroring the request-side `Content` variants (§3.1) — as **opaque verbatim passthrough**, no normalization. The addition happened exactly as this bullet predicted: the empty-set rule run forward, purely **additive under the `v=1` contract** (unmapped kinds already rode `ContentKind::Other`; the new variants ride `#[non_exhaustive]`), so **no `EVENT_SCHEMA_VERSION` bump**. The result tag is dynamic (suffix-matched, serialized as the one-entry map keyed by `kind`). **Still deferred:** the `usage.server_tool_use.*` counters have no canonical `Usage` field — they ride `provider_detail` (a future counter remains an additive `v=1` change).

### 3.3 Error — its own event, `retryable` computed

```rust
#[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
pub struct CanonicalError {
    pub kind: ErrorKind,
    pub message: String,
    pub provider_detail: Option<Value>,   // parsed upstream error body, verbatim
    pub retry_after_seconds: Option<u32>, // the Retry-After response HEADER, in whole seconds — #[serde(default, skip_serializing_if = "Option::is_none")]
    // NOTE: no `retryable` field — it is computed.
}

#[derive(Clone, Debug, PartialEq, Eq)]   // hand-rolled tolerant serde, NOT derived (see below)
#[non_exhaustive]
pub enum ErrorKind { Usage, ParseInput, Config, Auth, Provider { status: u16 }, Transport, Interrupted, Other(String) }
// Serialize: unit variants → snake_case string; Provider → {"provider":{"status":N}}; Other → its tag verbatim.
// Deserialize: known tag → variant; any unrecognized snake_case `kind` → Other(tag), never an error (§3.2 v=1 contract).

impl CanonicalError {
    /// retryable is a QUERY over kind, never a stored field that could drift.
    pub fn retryable(&self) -> bool {
        matches!(self.kind, ErrorKind::Transport)
            || matches!(self.kind, ErrorKind::Provider { status } if status == 429 || status >= 500)
    }
    pub fn exit_code(&self) -> u8 { /* sysexits mapping, see §8 */ }
}
```

Errors travel **in-band through the same Sink** as every other event — `MessageStart, ContentDelta, …, Error` is fully representable (partial response then mid-stream failure). There is no separate "error mode." `Error` is **never folded into `Finish`**: a response either finished (with some reason, possibly refusal) or it errored — two distinct truths, two distinct events.

**`retry_after_seconds` — the one transport fact the body never holds.** A caller-owned retry loop (§2: brazen *exposes* `retryable` but never acts on it) pacing a 429/529 wants the provider's `Retry-After` — an HTTP **response header**, transport knowledge the caller cannot recover: `provider_detail` carries only the parsed error *body*, and the header is not in the body. So the transport captures it and it is threaded through to the error — the same **carry-the-fact** rule that put `frame.status` on the whole-body frame (CR-10: a component that already knows a fact threads it, rather than forcing a downstream re-derivation from a stand-in). It is populated **only from the non-2xx handshake header**, in whole seconds; both wire forms are parsed — a bare `delay-seconds` integer, and an `HTTP-date` (IMF-fixdate) whose delay is `date - now` against the injected `Clock` seam (**never** a wall-clock read — the pure lib reads no ambient time; the obsolete rfc850/asctime date forms are a documented narrowing no live provider emits). `None` where the header is absent or unparseable (empty-set rule — never fabricated) and, inherently, on a **mid-stream in-band error** (a 2xx stream has no governing handshake header). It is **distinct from `provider_detail`**: the body verbatim is diagnostics; `retry_after_seconds` is the carried transport-level fact. **Additive under the §3.2 `v=1` grows-only tolerance**: `#[serde(default, skip_serializing_if = "Option::is_none")]` so a `None` error line stays byte-identical to a pre-field golden, and `default` reads an old line back as `None`; a `v=1` consumer already ignores the unknown key. **Where it is stamped:** the header rides `TransportResponse.retry_after` (the one impure seam captures it, minimal — the one header verbatim, not a header map; widening is additive), and it is parsed + stamped onto the whole-body error in `response_events` — the **sibling of the model-discovery.md §5.3 404-hint enrichment**, another response-level fact stamped after `decode` — NOT on the `Frame` (which exists to feed `decode`, which never consults it) and NOT inside the clockless `ErrorKind::from_http_status` (sse-decoder §9).

### 3.4 The one terminator

`Event::End` is the single source of truth for "stream over" across **every mode except genuine `--raw` passthrough**. Every native terminator normalizes to exactly one `End`:

| Provider / protocol | Native terminator | → |
|---|---|---|
| Anthropic messages | `event: message_stop` | `End` |
| OpenAI chat/completions | `data: [DONE]` | `End` |
| OpenAI responses | `response.completed` | `End` |
| Google generative-ai | last chunk carrying `finishReason` | `End` |
| Ollama | `{"done": true}` (NDJSON) | `End` |
| Claude Code CLI (stream-json) | inner `message_stop` / the trailing `result` line | `End` |

### 3.5 Derived vs stored (the single-source-of-truth ledger)

| Fact | Representation | Why |
|---|---|---|
| "stream is over" | **computed** — `DecodeState.terminated`, set when decode consumes the provider terminal marker (`[DONE]`/`message_stop`/…), NOT bare EOF | a clean stream and a premature drop both end in EOF; only the decoded terminal marker means "done" (CR-9) |
| "is this a non-stream response" | **carried, not guessed** — `serve` resolves the `stream` tri-state to a bool and threads the streaming intent into `drive` (§3.2, §4.4); `drive` folds a `!streamed` 2xx body whole via `decode_full`, a `streamed` one via the framed stream | carry-the-fact, not re-derive from the body shape; one decode vocabulary, response stored once |
| `retryable` | **computed** — `CanonicalError::retryable()` | two reps would drift |
| exit code | **computed** — `exit_code()` over `kind`/`io` | policy derives from `kind` |
| refusal-vs-success | **stored once** — `Finish{Refusal}` | inventing an Error duplicates "the 200 succeeded" |
| `Usage` zero vs unknown | **stored** as `Option` | `0` and `None` are different facts |
| model→provider routing | **computed** — alias resolved on the row | a second routing table would drift |
| `Thinking.signature` | **stored verbatim** | opaque, API-rejected if modified |
| tool-call `input` | **streamed** as `JsonDelta`; parsed to `Value` only when folding | the fragments are the source |
| block identity (id/name) | **stored once** in `ContentStart`; deltas carry only `index` | identity stated once |

Everything in a "computed" row is a method, not a field — so it cannot fall out of sync with its source.

### 3.6 How tool-calls and streaming reconcile without per-provider special cases

The core never asks "is this OpenAI or Anthropic?" Each `Protocol::decode` is a pure state machine translating its own dialect into the shared vocabulary:

- **Argument deltas are always `JsonDelta(String)`, never a parsed `Value`.** Both providers stream tool arguments as JSON *text fragments* valid only when concatenated; escaping differs across models, so parse with `JSON.parse()` after assembly — never string-match the serialized form. brazen carries fragments; assembly+parse is the consumer's job (or brazen's, only when folding to `Content::ToolUse{input: Value}`).
- **Indices unify positional and named blocks.** Anthropic gives the index; OpenAI gives a position in `tool_calls[]` plus a text slot. The adapter assigns one `index` space to both; downstream a `(ContentStart, ContentDelta*, ContentStop)` triple is identical regardless of origin.
- **`ContentStart`-before-deltas is an invariant both can satisfy** (Anthropic native, OpenAI synthesized).

**The executable single-source-of-truth check** (see §10): an OpenAI fixture and an Anthropic fixture for the *same logical response* decode to the *same* `Vec<Event>` (modulo provider-inherent identity and `Option` fields a provider genuinely doesn't supply). This is what proves the canonical model is one model, not two wearing a trenchcoat.

---

## 4. The Adapter Abstraction (Provider / Protocol / Auth + severability)

**Thesis:** a provider is a **row of data**; a protocol/auth is a **trait impl keyed by an enum id**; the pipeline **dispatches through a registry lookup, never a `match` on a vendor name.**

### 4.1 Three narrow, dyn-safe traits

All are object-safe — the pipeline holds `&dyn`. No generic methods, no `-> impl Trait`, no associated types in the call path.

```rust
/// Owns the wire dialect. Pure: no IO, no clock, no creds. Seven methods.
pub trait Protocol: Send + Sync {
    fn encode(&self, req: &CanonicalRequest, ctx: &ProviderCtx) -> Result<WireRequest, Error>;
    /// The request path appended to `base_url` (e.g. `/responses`) — DATA. `encode`
    /// builds its `wire.url` from this SAME path; `--raw`, which skips `encode`, calls
    /// it to fill `wire.url` (the path string has one home).
    fn path(&self, ctx: &ProviderCtx) -> String;
    /// The wire body's `Content-Type` — DATA, like `path`. `serve` stamps it for BOTH
    /// the encoded and the `--raw` path, so neither hardcodes the string.
    fn content_type(&self) -> &str;
    /// Consume ONE already-parsed frame -> zero or more canonical events.
    /// Statefulness (open-block indices, cumulative usage) is caller-owned `DecodeState`,
    /// so the impl is a pure fn of (frame, state) and shareable as &'static dyn.
    fn decode(&self, frame: Frame, state: &mut DecodeState) -> Result<Vec<Event>, Error>;
    /// Decode a COMPLETE non-stream 2xx body -> the SAME events the stream yields
    /// (honors `stream:false`, config §4.2): not a second parser — it replays the
    /// aggregate through `decode`'s own helpers (§3.2).
    fn decode_full(&self, body: &[u8], state: &mut DecodeState) -> Result<Vec<Event>, Error>;
    /// Which transport framing this protocol uses. DATA, not behaviour.
    fn framing(&self) -> Framing;   // Sse | Ndjson | Identity
    /// The dialect's models-discovery DEFAULTS as DATA, like `path` (model-discovery
    /// §3.1): the GET `path` appended to `base_url`, the top-level `collection`
    /// (an `Array` with its per-entry `id_key`, or a `Map` keyed by id), and Google's leading-`models/` `strip`. There is no
    /// per-protocol `decode_models` method — the `list-models` verb feeds these
    /// defaults (OVERRIDDEN per row by `[provider.models]`, §3.2) to the ONE generic
    /// `decode_models`, which projects the body onto an ORDER-PRESERVING `Vec<Model>`.
    /// `None` = this dialect HAS no models listing (the count_tokens decline shape):
    /// the verb fails with a `Config` error naming the next move (claude-code.md §7.2).
    fn models_shape(&self) -> Option<ModelsShape>;
    /// The dialect's subprocess target as DATA (claude-code.md §3.1) — the exec
    /// sibling of `path`. `Some` = this dialect rides the exec transport; the `--raw`
    /// spine (which skips `encode`) stamps `wire.exec` from it exactly as it fills
    /// `wire.url` from `path`. Default `None`: every HTTP dialect needs zero code.
    fn exec_spec(&self, ctx: &ProviderCtx) -> Option<ExecSpec> { let _ = ctx; None }
}

/// The ONLY consumer of CredStore. The stateless boundary is drawn exactly here.
pub trait Auth: Send + Sync {
    fn apply(
        &self,
        wire: &mut WireRequest,
        ctx: &ProviderCtx,           // shared capabilities (base_url, model, beta_headers) — also handed to encode
        auth: &AuthCtx,              // auth-private: store key + inline secret + api_header + OAuth row data — NEVER handed to encode
        store: &dyn CredStore,
        clock: &dyn Clock,
        transport: &dyn Transport,   // for silent OAuth refresh — same seam, no new IO surface
    ) -> Result<(), Error>;
}

/// The ONLY impure seam. Real HttpTransport (which routes an exec-declaring wire to
/// the subprocess spawn, claude-code.md §3), test MockTransport.
pub trait Transport: Send + Sync {
    fn send(&self, wire: WireRequest) -> Result<TransportResponse, Error>;
}

pub struct TransportResponse {
    pub status: u16,                                          // peeked even under --raw, for exit-code correctness
    pub body: Box<dyn Iterator<Item = io::Result<Bytes>>>,   // blocking, incremental
}

// A WireRequest may name a SUBPROCESS target instead of an HTTP one (claude-code.md §3):
// `wire.exec: Option<ExecSpec>` — None = HTTP (every prior dialect, byte-identical);
// Some = the native transport spawns `program args…`, body → child stdin, child stdout →
// the body iterator. One seam, one new MODE on the one crossing struct — like
// `method`/`timeouts`. `envelope` says what the child's PIPES carry, which is the only
// thing the two subprocess uses differ in (transport.md §4.1), so a row can never be both:
//   Body — the child IS the provider: the dialect's own body/stream, status 200 at spawn.
//   Http — the child IS the transport: one whole HTTP/1.1 request message in, one whole
//          response message out; the parsed status and `retry-after` are the child's.
pub struct ExecSpec { pub program: String, pub args: Vec<String>, pub envelope: Envelope }
pub enum Envelope { Body, Http }
```

`ProviderCtx` is the **read-only projection of the resolved row + flags** handed to encode/auth — the *entire* interface between "which provider" and "how to talk to it":

```rust
pub struct ProviderCtx<'a> {
    pub base_url: &'a str,
    pub model: &'a str,                          // already alias-resolved — encode never resolves aliases
    pub beta_headers: &'a [(&'a str, &'a str)],  // provider-level STATIC betas (e.g. anthropic-version)
}
```

The body-passthrough valve does **not** ride `ProviderCtx`. Config-level passthrough (the top-level `extra` map and a row's non-gen `body_defaults`, config §4.1) is folded into `req.extra` by `fill_absent` and reaches the wire through the one `req.extra` fold every encoder already runs — sharing the request's own valve rather than a second, encoder-unread `ctx.extra` (which earlier existed and was dead — config §9).

`ProviderCtx` carries **no `name`, no `ProtocolId`, no `AuthId`, no secret, and no `api_header`** — by the time encode/decode/auth run, the vendor identity has been spent on the registry lookup, and the auth header is auth's concern (it rides `AuthCtx`). The impls are vendor-blind; they see only capabilities.

`Auth::apply` needs four facts a vendor-blind `ProviderCtx` deliberately withholds: the **credential-store key**, the **auth header** to write, the **ambient discovery source** consulted on a store miss (auth §5.5), and, for OAuth, the **auth-row endpoints**. These ride a **second, auth-private projection**, `AuthCtx`, handed *only* to `apply` — never to `Protocol::encode`. The split is a **security boundary**: `ProviderCtx` is shared with `encode`, so a live credential placed there would be visible to the protocol layer; keeping the inline secret on `AuthCtx` makes "`Auth::apply` is the ONLY data-plane function permitted to touch credentials" (§6.5) a *type-level* fact rather than a convention. The `api_header` lives here for the same reason it is auth-only: `encode` has no business with it.

```rust
pub struct AuthCtx<'a> {
    pub store_key:  &'a str,                  // the provider name, used ONLY as a CredStore key — never matched on
    pub inline_key: Option<&'a Secret>,       // the §6.5 inline-key bypass; absent => store.get(store_key)
    pub api_header: Option<&'a HeaderSpec>,   // x-api-key | Authorization:Bearer | x-goog-api-key — DATA; Some iff a keyed row (None for AuthId::None)
    pub oauth:      Option<&'a OAuthConfig>,   // resolved auth-row data (§7); Some iff AuthId::OAuth2 (a resolve invariant)
    pub ambient:    Option<&'a AmbientSpec>,   // the row's ambient discovery source (auth §5.5); Some iff the row carries an `ambient` block — consulted on a store miss
}
```

`store_key` is a **key, not an identity** — the resolved provider name used solely to index `CredStore`, never a `match` on a vendor (the no-dispatch-on-name invariant of §4.4 holds). `api_header` is `Some` for every keyed row and `None` exactly for `AuthId::None`; `oauth` is `Some` exactly when the resolved row is `AuthId::OAuth2`; `ambient` is `Some` exactly when the row carries an `ambient` block (auth §5.5). Resolution pairs each keyed/OAuth field with its auth mode or errors (78), the same surfaced-contradiction rule as the rest of resolution (§8) — so `NoAuth` reads neither, `ApiKey`/`Bearer` read only `api_header`, and all four `Auth` impls stay stateless unit structs shareable as `&'static dyn`. Both contexts are projections of `ResolvedConfig` (`ProviderCtx::from(&cfg)` / `AuthCtx::from(&cfg)`).

### 4.2 Provider is DATA, not a trait

```rust
#[derive(Deserialize, Clone)]
pub struct Provider {
    pub name: String,            // table key only — never matched on in the pipeline
    pub base_url: String,
    pub protocol: ProtocolId,    // OpenAiChat | AnthropicMessages | OpenAiResponses | GoogleGenAi | OllamaChat | ClaudeCode
    pub auth: AuthId,            // ApiKey | Bearer | OAuth2 | None
    // exec: Option<String> — the subprocess program for an exec-transport dialect
    // (claude-code.md §7.1). Substitutes for base_url: a row carrying `exec` may omit
    // `base_url` (completed as ""); unread on HTTP-dialect rows (like `ambient`).
    #[serde(default)] pub api_header: Option<HeaderSpec>,  // { name:"x-api-key", scheme:Raw } | { name:"Authorization", scheme:Bearer } | None (auth = "none")
    #[serde(default)] pub beta_headers: Vec<(String, String)>,
    #[serde(default)] pub generation_query: Vec<(String, String)>, // generation POST query pairs; config §4.3.1
    #[serde(default)] pub model_aliases: Map<String, String>,  // alias -> wire model id (computed lookup)
    #[serde(default)] pub model_prefixes: Vec<String>,         // owned model-id families for routing (§4.3): authored, consumed at route, not retained
    // the row's request-body defaults (config §4.1): gen params (max_tokens, stream, …) +
    // non-gen passthrough (store, …), the lowest-precedence operand in the fold. AUTHORED on the
    // row; CONSUMED into `ResolvedConfig` at resolve (gen scalars fold into the typed fields, the
    // rest into `extra`), so the resolved `Provider` need not retain it — config §4.1, §9.
    #[serde(default)] pub body_defaults: Map<String, Value>,
    // canonical fields the backend REJECTS (config §4.1.1): the inverse of body_defaults,
    // RETAINED on the resolved row (unlike body_defaults) because `strip_unsupported` reads it
    // at fill time to drop each from the request after `fill_absent`. Empty for standard rows.
    #[serde(default)] pub unsupported_body_keys: Vec<String>,
}
```

`ProtocolId`/`AuthId` are small closed enums but the pipeline never `match`es them — they are **registry keys**. The enum exists so config can name a protocol/auth in TOML with a typo-checked vocabulary; it is not a dispatch site. The built-in table is an embedded TOML string parsed through the **same** `resolve` path as user config — no bootstrap special case:

```toml
[[provider]]
name = "anthropic"
base_url = "https://api.anthropic.com"
protocol = "anthropic_messages"
auth = "api_key"
api_header = { name = "x-api-key", scheme = "raw" }
beta_headers = [["anthropic-version", "2023-06-01"]]
body_defaults = { max_tokens = 4096 }   # Anthropic requires max_tokens; the row's sane default (override via config/flag), config §4.1

[[provider]]
name = "openai"
base_url = "https://api.openai.com/v1"
protocol = "openai_chat"
auth = "bearer"
# no api_header: a bearer token rides `Authorization: Bearer …`, supplied at resolve (auth.md §3.1, bl-6feb)

[[provider]]
name = "mistral"          # the ENTIRE Mistral diff. No code.
base_url = "https://api.mistral.ai/v1"
protocol = "openai_chat"  # Mistral speaks OpenAI chat/completions verbatim
auth = "bearer"
# no api_header: a bearer token rides `Authorization: Bearer …`, supplied at resolve (auth.md §3.1, bl-6feb)
```

### 4.3 Single source of truth: model→provider resolution

There is **no model→provider routing table** (a second home would drift). Resolution is a **query over the rows**, computed once during config resolution: the user names a provider explicitly (`--provider anthropic`) **or** brazen takes the **first row, in priority order, that owns** the model. A row owns the model on either of **two tiers**: it **claims** the model — its `model_aliases` spell it (substitution shorthand) **or** one of its `model_prefixes` claims its family (e.g. anthropic owns `claude-`, openai owns `gpt-`/`o1`/`o3`/`o4`/`chatgpt-`) — or, when *no* row claims it, its **observed model list places it** (§4.3.2). Within a tier either kind of match is enough, and all of it feeds the one query. Alias→wire-id substitution happens **in resolution**, so `ProviderCtx.model` is already the wire id and `encode` has no model logic.

**The config is a priority list, and routing is a greedy first match over it.** Rows are ordered by **declaration** — config-file order, top to bottom, a user file's rows ahead of the built-in defaults (§4.3.1) — and the first owner wins. Several rows *may* own one model; that is not an error and needs no tiebreak, because a total order always has a first element. So an exact `model_aliases` spelling on an earlier row beats a later row's `model_prefixes` family claim, and this is what makes the one-line masquerade work: aliasing `gpt-4o` on the first-declared `anthropic` row diverts that one id to Claude while `openai` keeps serving every other `gpt-…` by prefix ([ingress.md](ingress.md) §6). The rule is uniform — it never asks *which kind* of claim matched, only *which row came first*.

This **retires the former `AmbiguousModel` error** (two owners → 78, "never a silent pick"). That rule bought less than it cost: the only way to break a tie without an order is to refuse, and refusing forced the masquerade recipe to *disarm a whole vendor's family routing* (`model_prefixes = []` on `openai`) to divert a single id — collateral far worse than the ambiguity. Two owners is now the operator's own list saying which they meant.

**This is not a new stance — the same shape of rule already governs one layer down.** Model *selection* faced its own many-candidates question and ruled this way: "**List order is authoritative.** Providers return newest-first (Anthropic) or creation order (OpenAI); the *first* match is 'the suggested version.' **No ambiguity error — the order IS the tiebreak**" ([model-discovery.md](model-discovery.md) §4). Routing was the outlier, refusing where selection picked; both now say *an ordered list needs no ambiguity error*.

The **rhyme is real, the questions are not identical**, and the difference is the interesting part: selection's order is the **provider's** (newest-first — an authority claim about versions, inside one vendor), while routing's is the **operator's** (an authorship claim about intent, across vendors — and so across *credentials*, which is why [auth.md](auth.md) §5.2 must warn that an account-scoped row claims nothing and selection needs no such warning). Whose list it is decides what the order means. The layer boundary itself is unmoved: order tiebreaks *within* each step, and a partial model still cannot pick a provider (below). **This is the one place a config-order-dependent outcome is deliberate**; everywhere else order is discarded precisely so it cannot matter.

**The honest cost: the pick itself is not surfaced.** Under `AmbiguousModel` an overlap announced itself; now the earlier row wins in silence. `--dump-config` shows the **order** — it does not show *which row won for model X*, which still means reading the ownership rule across the list yourself, and brazen adds no `--why-this-row` to tell you — §2 is explicit ("**No verbosity/`--debug` flag.** Diagnostics ride the in-band error's `provider_detail`"), and a routing-explainer verb is exactly the mechanism this ruling exists to avoid. We take that cost knowingly, the way §3.2 takes the silent unknown-block drop: the mitigation is `--provider`, which overrides routing outright for anyone who does not want to reason about priority at all.

#### 4.3.1 Priority order is declaration order — and the row table *is* the list

Ownership needs a **total order over rows**, and the honest one is the order the operator wrote. Priority is: **each layer's `[[provider]]` rows in file order, the higher-precedence layer's ahead of the lower's** — so a user file's rows outrank the embedded defaults', and within a file the top row wins. This is not a new rule; it is the *general* form of the one §4.3's zero-config default already used ("whatever you find first, reading the config from the top," a user file's first row outranking the built-ins'). That rule only ever materialized the order's **head**; routing now uses the whole list.

So the order is not stored beside the rows — **the rows are stored in it**. `PartialConfig.providers` is an ordered `Vec<(String, PartialProvider)>`, not a name-keyed map, and every part of this ruling is then a plain read of that list: greedy-first routing is `.find(row_owns)`, the zero-config default is `.first()`. The old **`default_provider` field dissolves** (it stored the head of a list that now exists) — computed, not stored, the §10 rule. One fact, one home, and no second structure to fall out of agreement with it (config.md §2.2 carries the full argument, including why an `IndexMap` and an order-vec-beside-a-map were both rejected).

The request's `model`, when set, is **request data** and wins for routing; only when the request omits it does `getConfigValue("model")` supply it (flag → env → config file, §6.1) — the request is not folded into config. **Alias substitution is `model_aliases.get(model).unwrap_or(model)`** — an unaliased string passes through *verbatim* (the user typed the real wire id), so alias tables are pure optional shorthand and may ship empty.

**Prefix ownership is what makes `--provider` droppable for an unmistakable id** (`bz -m claude-haiku-4-5-20251001 "q"` routes to anthropic with no flag): a versioned wire id no alias table could ever enumerate is routed by the *family* its row claims. Ownership covers *routing* only, distinct from alias *substitution* — a model no row owns **on either tier** (no alias, no prefix, and no cached list that can place it) still requires an explicit `--provider`. Two rows that serve the same family stay opt-in: `openai-responses` ships **no** `model_prefixes` precisely because it serves the same OpenAI ids as `openai` over a second protocol — were it to claim them, greedy-first (§4.3) would resolve every `gpt-…` by the *defaults' own declaration order*, silently picking a protocol the operator never chose. A shipped default must not encode an accidental priority between two rows serving one id set; claiming nothing keeps the second protocol reached the one honest way, by explicit `--provider`. (`ollama`'s local model names have no stable family, so it too stays explicit.) Greedy-first makes overlap *legal*, not *free* — it is a tool for an operator ordering their own list, not a licence for the defaults to guess.

**Imprecise models resolve against the model cache (no probe).** Ownership answers *routing* — which row to send to. It no longer also decides *is this a full wire id?*: every model string (full, partial, or absent) is resolved in `serve` against the provider's **cache** by the total `select_model` (model-discovery.md §4–§5) — an exact match, else a partial (first listed id containing it), else the **default** (absent model → first listed), else the string **verbatim** (cache miss/no match → attempt it literally). This is a **local file read, not a round-trip**; there is no probe and no `ResolvedConfig.probe`. **It relaxes routing exactly as far as the cache already reaches** — §4.3.2, which narrows a prior ruling stated here. That ruling read: "*a given partial still cannot pick a provider (that would be a vendor-name table or an N-provider fan-out, both forbidden), so `bz -m opus "q"` with no `--provider` and no configured `provider` is still `NoProvider` (78)*." The *forbidden* half stands untouched — brazen still has no model→vendor table and still fans out to nobody — but the conclusion drawn from it was too wide, and §4.3.2 argues why. Full mechanics: [model-discovery.md](model-discovery.md).

**With NO model and NO provider, resolution defaults to the first DECLARED row of the TABLE.** Every scan in this section — the zero-config head and both ownership tiers — reads the **routing table**, not the whole merged list: the rows the operator named plus the built-in presets a credential resolves for (config.md §3.2, bl-6feb). An untouched preset is catalog, reachable by `--provider` alone, so a fresh install with nothing held is `NoProvider` naming the acts that fill the table, never a 77 on a row nobody chose. The zero-config `bz "q"` (no `--provider`, no `--model`/`BRAZEN_MODEL`) with a non-empty table is *not* `NoProvider`: routing falls back to the **first table row in config-file order** — "whatever you find first, reading the config from the top" — and the empty model seed walks `select_model`'s ladder (model-discovery.md §4.1: the model that row **last used**, else its **first cached model**) — a *model*-selection rung only; provider routing has no last-used and stays config order + filtering. Crucially this is *declaration* order, **not** the alphabetically-first name — it is simply the **head of the priority list** routing already runs on (§4.3.1), i.e. `providers.first()`, not a second fact. A **user file's rows outrank the built-in defaults'** — so a config that declares `chatgpt` first defaults to `chatgpt`, never the built-in `anthropic` it sits beside in the merged table. Symmetric defaults: "no specification" → (first declared provider, that provider's model ladder), the empty-input dissolve of the routing special case. This is distinct from `bz -m opus "q"` above — a *given* model no row owns on either tier still cannot pick a provider, because *guessing* one for a named model would need the forbidden vendor table; with *no* model there is nothing to guess against, so the first declared row is the honest default. **An empty model string is absence, not a seed** — `--model ""` / `model = ""` resolves here, not to `NoProvider`, the same empty-input dissolve `cfg.model = ""` already spells downstream. The lone residue of `NoProvider` on the no-model path is a config with **no provider rows at all** (an empty priority list has no head to fall back to). **`--login` is the exception** — a credential write must name its target, so it requires an explicit `--provider`/configured `provider` (the *selector*, not this default) and never takes it ([auth.md](auth.md) §7.1).

#### 4.3.2 The second ownership tier: a row also owns what its cache has *observed*

**Tier 1 is what a row CLAIMS; tier 2 is what a row has been OBSERVED to serve.** When no row claims the routing model, routing reads the list a second time and the first row whose **cached model list can place the seed** — under `select_model`'s own rule, exact id else first case-insensitive substring ([model-discovery.md](model-discovery.md) §4) — owns it. So with `anthropic` declared above `openai`, `bz --model 5.5 "q"` routes to **openai**: no row claims `5.5`, anthropic's list cannot place it (`5.5`, with a dot, is not a substring of `claude-sonnet-5-5`), openai's can (`gpt-5.5`). Before this it was `NoProvider` (78) with both providers configured and one of them plainly serving the model.

**Why this is not the forbidden vendor-name table.** The prohibition in §4.3 is against a *central model→vendor mapping* — a second home for a fact, which would drift — and against *fanning out* a request to N providers to see who answers. The cache is neither:

- **It is per-row and first-hand, not central and authored.** There is still no table anywhere that says "`gpt-…` means OpenAI". What exists is, per row, the list *that row's own endpoint returned* to `bz --list-models` under that row's credentials. The provider is the source of truth about its own catalogue; brazen stores an observation, not an opinion. Delete the row and its knowledge goes with it — there is no leftover mapping to fall out of agreement with anything. A vendor table is a fact brazen would have to *author and maintain*; this is a fact brazen was *told*.
- **It never fans out.** Routing performs **zero** network operations. Tier 2 is a local file read per row, short-circuited by the same greedy `find` — one more pass over one list, then exactly one request to exactly one row, as before.
- **It adds no mechanism to remove.** No flag, no config key, no verb, no new matching rule. Severability is total in the strongest form: `rm -rf $XDG_CACHE_HOME/brazen/models` and behaviour degrades *precisely* to the tier-1-only rule this section narrows.

**And the honest framing: this subtracts a disagreement rather than adding a capability.** Routing and selection were already answering the *same question* about the *same string* against the *same rows* — and disagreeing. Selection said `opus` means `claude-opus-4-1`; routing said `opus` means nothing at all, so 78. The seam between the two stages was the only reason a seed could be *placeable* and *unroutable* at once. Tier 2 is that seam removed: one rule about what a model string means, applied once for the row and again for the wire id.

**Tier precedence is whole-list, not row-at-a-time: every row's claim before any row's cache.** A claim is the operator's declaration; a cache entry is an observation, and observations can be stale or incidental. In particular `generate` **learns on success** ([model-discovery.md](model-discovery.md) §5.4): a 2xx on a model the cache could not place appends that id to the routed row's list. Were the tiers interleaved, one `bz --provider anthropic --model gpt-5.5` that happened to succeed (against a gateway row, say) would append `gpt-5.5` to a row declared *above* `openai` — and silently divert the entire `gpt-` family from the row that **claims** it, permanently and with no diagnostic. Walking tier 1 across all rows first makes that unreachable: **a learned or stale entry can only ever win a model that no row claims at all**, which is exactly the gap the tier exists to fill. Within each tier the greedy first-match of §4.3 is unchanged, and §4.3.1's declaration order is still the only tiebreak.

**The cost, stated plainly: a cold row cannot win tier 2, and routing will not probe to fix that.** A provider brazen has never listed has no observed models, so fall-through past it is invisible until `bz --list-models` has run for it. Probing would put network I/O — latency, auth, and failure — inside config resolution, which §4.3 keeps a pure local computation; that trade is refused. The `NoProvider` message names the remedy (run `bz --list-models`), and `--provider` remains the unconditional override. This also inherits §4.3's known cost: the pick still is not surfaced, and brazen adds no `--why-this-row` to explain it.

### 4.4 Dispatch with NO match-on-provider

```rust
pub struct Registry;   // zero-field handle; the two methods ARE the dispatch tables
impl Registry {
    pub fn builtin() -> Self { Registry }

    // A TOTAL match over the closed key-enum — exhaustiveness is the registration
    // guarantee. Returns the impl directly: no Option, no .expect(), no "unregistered
    // id" arm to panic on (a missing variant fails to COMPILE here, not at runtime).
    pub fn protocol(&self, id: ProtocolId) -> &'static dyn Protocol {
        match id {
            ProtocolId::OpenAiChat        => &OpenAiChat,
            ProtocolId::AnthropicMessages => &AnthropicMessages,
            ProtocolId::OpenAiResponses   => &OpenAiResponses,
            ProtocolId::GoogleGenAi       => &GoogleGenAi,
            ProtocolId::OllamaChat        => &OllamaChat,
            ProtocolId::ClaudeCode        => &ClaudeCode,     // subprocess pass-through (claude-code.md)
            // adding a protocol = ONE match arm + ONE enum arm + ONE module. Nothing else.
        }
    }
    pub fn auth(&self, id: AuthId) -> &'static dyn Auth {
        match id {
            AuthId::ApiKey | AuthId::Bearer => &StaticSecretAuth, // one impl, two intent-naming ids (auth.md §3)
            AuthId::OAuth2                  => &OAuth2Auth,        // silent refresh + bz --login (§7); endpoints ride AuthCtx.oauth
            AuthId::None                    => &NoAuth,            // keyless (local Ollama): no cred, no header
        }
    }
}
```

The data flow through `run` — **no vendor name appears**:

The spine is the **byte adapter** `run/mod.rs` over the **typed core** `run/generate.rs`
(§1). `run/mod.rs` owns the **pre-sink** phase (flags → config fold → input → build the
sink), then for a canonical request `pump`s `generate`'s events into the sink; `generate`
owns the **request** half (cache lookup → encode → auth → send) and yields the response as
a lazy `Iterator<Event>` from `run/events.rs` (status→exit-carrying errors, frame→decode).
`--raw` is the one path outside the typed core: `run/serve.rs`'s `serve_raw` streams bytes
verbatim (it never decodes). The walk-through below shows that shared request-half logic;
on the canonical path it lives in `generate`, on `--raw` in `serve_raw`.

```rust
// ---- run/mod.rs: pre-sink (fatal, stderr-only). output mode is body-independent, so it's resolved FIRST. ----
let merged = flags.config.or(env_partial).or(file).or(defaults());  // the fold; NOT a layer: the request
let output = merged.output.unwrap_or(OutMode::Text);                // --text | --json(Ndjson) | --raw
let raw    = output == OutMode::Raw;
let reader = open(&flags.input)?;                                   // --input FILE (66 on open-fail) else the injected stdin
let mut sink = sink_for(output, thinking, stdout, stderr);         // the Sink exists from here: every later failure is in-band (§8)
if raw { return serve_raw(reader, merged, &mut *sink, host); }      // --raw: the byte passthrough (run/serve.rs)
let request = match read_request(prompt, reader) { Ok(r) => r, Err(e) => return fail_inband(sink, e) };
let cfg = merged.into_resolved(req_model(&request))?;              // 78 → fail_inband; else hand the typed core the request
pump(generate(request, cfg, host), &mut *sink)                    // the byte adapter: serialize generate's events, fold the exit

// ---- run/generate.rs: generate — the typed core's request half. Every error is an in-band Event::Error. ----
let input = if raw { Input::Raw(read_to_vec(reader)?) }            // --raw: stdin bytes verbatim, no parse
            else    { Input::Canonical(read_request(prompt, reader)?) };  // positional prompt wins; else stdin
let req_model = match &input { Input::Canonical(r) if !r.model.is_empty() => Some(r.model.clone()), _ => None };
let mut cfg = merged.into_resolved(req_model.as_deref())?;         // routes the row, substitutes the alias (no probe — model-discovery §5)

// Model resolution against the CACHE (model-discovery §5.2): every model string — full, partial, or
// absent — is resolved against the provider's cached list. A hit (exact/partial/default) gives the wire
// id; a miss/no-match falls through to the seed VERBATIM. A local FILE READ, not a round-trip; the only
// error is empty-seed + empty-cache (Config 78). --raw skips it (encode bypassed, the model is never read).
if !raw {
    let models = cache.get(&cfg.provider.name).unwrap_or_default();   // miss → empty list
    let (wire, prov) = select_model(&models, &cfg.model)?;            // §4: Cached | Verbatim
    cfg.model = wire;
    cfg.model_from_cache = matches!(prov, Provenance::Cached);        // carried for the 404 hint (model-discovery.md §5.3)
}

let proto = registry.protocol(cfg.provider.protocol);   // total match on the closed key-enum, never a vendor name
let auth  = registry.auth(cfg.provider.auth);           // infallible: returns the impl directly, no Option
let ctx   = ProviderCtx { base_url, model: &cfg.model, beta_headers };   // shared, secret-free (also given to encode)
let authc = AuthCtx  { store_key, inline_key, api_header, oauth, ambient };  // auth-private

// `streamed` is the wire's streaming intent, CARRIED to drive so it folds the 2xx body by the shape the
// request ASKED for, not by guessing it back (carry-the-fact, §3.5). --raw has no parsed body → stays true.
let mut streamed = true;
let mut wire = match input {
    Input::Raw(bytes)   => WireRequest::new(format!("{}{}", ctx.base_url, proto.path(&ctx)), bytes), // SAME target encode builds
    Input::Canonical(mut req) => {
        fill_absent(&mut req, &cfg);          // config fills ONLY fields the request omits
        lead_with_preamble(&mut req, &cfg);   // an auth mode may mandate a leading system preamble (auth §4.1)
        strip_unsupported(&mut req, &cfg);    // drop fields the routed backend can't accept (config §4.1.1)
        streamed = req.stream.unwrap_or(true);  // the resolved tri-state → concrete bool; brazen's stream-native default
        proto.encode(&req, &ctx)?
    }
};
// One shared normalized/raw tail: the protocol has already supplied the authoritative path;
// the row may append encoded generation-only query DATA without replacing that path.
append_query(&mut wire.url, &cfg.provider.generation_query); // empty = byte-identical; existing `?` gets `&`
wire.set_header("content-type", proto.content_type());  // the dialect's media type — ONE home (Protocol::content_type), stamped for BOTH paths; --raw needs it or a JSON-body provider can't parse the verbatim body (bl-da81)
for (k, v) in ctx.beta_headers { wire.set_header(k, v); }  // the row's STATIC betas (e.g. anthropic-version) — ONE home, stamped for BOTH paths; --raw needs them or Anthropic 400s on the missing version header (bl-3e2f)
wire.timeouts = cfg.timeouts();             // stamp resolved transport timeouts (both paths), BEFORE auth's own token POST inherits them
auth.apply(&mut wire, &ctx, &authc, store, clock, transport)?;  // the one cred seam
let resp = transport.send(wire)?;                              // the one IO seam
response_events(proto, resp, streamed, hint).chain(once(Event::End))  // generate's typed output; pump (run/mod.rs) serializes it

// ---- run/events.rs: response_events — the response as a LAZY Iterator<Event> (no sink; the exit rides the errors). ----
let mut state = DecodeState::default();      // carries `terminated: bool`, set when decode consumes the terminal marker
if !is_2xx(status) {
    whole_body(...)                  // non-2xx: drain the WHOLE body as ONE error Frame (frame.status: Some), decode → Event::Error carrying the status's exit (sse §9, §4.3)
} else if !streamed {
    decode_full(...)                 // non-stream 2xx: drain whole, hand to proto.decode_full — the explode→replay of the streamed sequence (no framing, no EOF check)
} else {
    StreamEvents::new(...)           // streamed 2xx: a PULL iterator — each next() pulls a chunk through the framer; clean EOF with no terminal marker yields premature-EOF (CR-9, 69)
}
// No status seed: a non-2xx ALWAYS decodes to an Event::Error carrying its exit, so `pump`'s last-error-wins fold
// (§8) over the events yields the right code. `--raw` is the exception (it decodes no error) — `serve_raw` seeds
// the exit from the status (§5.4). `generate` chains the single trailing `End`; `pump` writes it and returns the exit.
exit
```

The only enums the core touches are **registry keys**, dispatched by a total match over the *closed `ProtocolId`/`AuthId` key-enum* (compiler-enforced completeness — strictly more in the spirit of "no match-on-name" than a partial runtime map, since a missing impl can't compile, let alone panic), never a vendor name; the branches in the spine itself are on `Input` being raw-or-parsed and, in `drive`, on the response's *shape* (`raw`, 2xx, the carried `streamed`) — *modes*, never a vendor. Exactly one place knows specific providers: `Registry`, the severable seam itself.

**Output mode gates input.** The output projection (`--text`/`--json`/`--raw`) appears only in flags/config, **never in the request**, so it is body-independent and resolved *first* — it decides whether stdin is parsed as a canonical request or passed through verbatim under `--raw`. The request itself is never a config layer — it contributes only its own data (below).

**The pipe is clean data; config fills gaps.** `model`, `max_tokens`, `temperature`, `top_p`, and `stop` are *request* fields. A field the request **sets is used as-is** — the body is never a config-precedence layer an invoker must reason about. For a field the request **omits**, `fill_absent` supplies `getConfigValue(field)` = **flag → env → config file → app/row default** (`--config` only changes *which* file, §6.3; a direct flag still beats that file). So per field the effective order is **request > flag > env > config > default**, expressed as two mechanisms — the request, and config-fills-the-rest — never one fold the caller must learn. **`stream` follows the same fill, with brazen's stream-native global default `true` as its lowest operand** (`req.stream.or(cfg.stream).or(Some(true))`, config §4.2): the resolved bool is HONORED, never force-reverted — `serve` carries the streaming intent to `drive` so a `stream:false` body is folded whole by `decode_full` (§3.2). A provider that works better non-streamed pins `body_defaults = { stream = false }` (policy in the row, not core; `--raw` still bypasses encode for exact wire bytes). `encode` then reads every gen param off `req` and the resolved wire `model` off `ctx`; `req.system` is filled the same way; structural payload (`messages`, `tools`) is the request's alone. `req.extra` is the request's own long-tail valve, but `fill_absent` seeds config passthrough (top-level `extra` + a row's non-gen `body_defaults`) beneath it at lowest precedence — a request `extra` key still wins (config §4.1).

### 4.5 Auth-mode-dependent headers live on the Auth impl, not the row

The Anthropic `anthropic-beta: oauth-2025-04-20` header differs **by auth mode on the same provider** (api-key vs OAuth on `api.anthropic.com`). A per-provider-only field cannot express "this header only under OAuth" without a core branch. So:

- **Provider row** carries auth-mode-*independent* headers (`anthropic-version`) — always sent.
- **`OAuth2Auth::apply`** adds `Authorization: Bearer …` **and** the auth row's `beta_headers` — **DATA, not a literal**: it iterates `AuthCtx.oauth.beta_headers` (`e.g. anthropic-beta: oauth-2025-04-20`, §4.1), it does not hardcode the string — and performs the silent refresh. OAuth knowledge is fully contained in one `Auth` impl; the beta header *value* lives once, on the row.

### 4.6 Severability proof (the grading rubric)

- **Add Mistral** (new provider, existing protocol+auth): **one `[[provider]]` row, zero Rust.** Delete the row → gone.
- **Add OpenAI "responses"** (new dialect): `mod openai_responses` (`impl Protocol`, pure, fixture-tested) + one `ProtocolId` arm + one `Registry::protocol` match arm. **Nothing in `run`, `resolve`, `parse`, the Sink, the canonical model, or the other Protocol impls changes** — `response.completed` normalizes to the same `Event::End`. Delete module+arm → gone; the registry match then fails to compile until the dead `ProtocolId` arm is removed too (the exhaustiveness guarantee, run in reverse), and rows that referenced it fail at resolve with a `Config` error.
- **Add Google's `x-goog-api-key`**: already expressible as `HeaderSpec { name:"x-goog-api-key", scheme:Raw }` on the row; `StaticSecretAuth` reads `auth.api_header` by data — no branch, no new impl.
- **Add a keyless provider** (local Ollama): `auth = "none"` and no `api_header` on the row — `NoAuth` reads no credential and writes no header. No `--api-key`, no `bz --login`; a stray `--api-key` is ignored. The keyless dual of the keyed rows' "missing key → 77".

The invariant that holds it all: **the core's only knowledge of a provider is `cfg.provider.protocol` / `cfg.provider.auth` as map keys.** `name` never reaches a dispatch site.

---

## 5. I/O & Streaming & POSIX Contract

brazen is a **strict unix filter**: deterministic, line-oriented, unbuffered-per-event, signal-correct. The request arrives two ways — a **positional prompt** (`bz "what is 2+2"`) or a **stdin** canonical request (§5.5) — and output is a **projection** chosen by flag: `--text` (default, human-readable), `--thinking`, `--json` (the full NDJSON event stream harnesses consume), or `--raw` (§5.1–5.4). So `bz "what is 2+2"` → `4`; `bz "what is 2+2" --json` → the event stream.

### 5.1 The single output seam

```rust
/// The one output surface. `write` is called once per Event, in order.
/// Implementors MUST flush before returning — no event is buffered across calls.
trait Sink { fn write(&mut self, ev: &Event) -> io::Result<()>; }
enum OutMode { Text, Ndjson, Raw }   // default = Text (human-ergonomic); --json -> Ndjson, --raw -> Raw
```

The byte adapter `pump` (the production driver loop, §10) drives `generate`'s typed event stream through the sink: mode-agnostic, computing the exit as it writes each event (last-error-wins); `Event::Error` does **not** stop the loop (errors are in-band; partial-response-then-error is representable). A sink write failure maps through the single-source `ExitClass::from_io` (`BrokenPipe` → 141, §5.8). The `--raw` and pre-stream-fatal paths push to the sink via `write_event`/`fail_inband` instead of `pump`, but share that SAME `from_io` mapping — the BrokenPipe→141 fact has one home.

### 5.2 stdout framing — NDJSON (`--json`)

**One canonical `Event` per line, `\n`-terminated, flushed immediately after each line.** NDJSON is `serde`'s direct serialization of the `Event` enum — no second schema, no hand-written framing grammar; a new variant needs zero framing change. The frame boundary is `\n`; serde escapes embedded newlines inside strings, so a line break is always a frame boundary. UTF-8 only. Each line is serialized to a `Vec<u8>`, `\n` appended, written with one `write_all`, then `flush()` — never a partial line on the wire.

```rust
impl Sink for NdjsonSink {
    fn write(&mut self, ev: &Event) -> io::Result<()> {
        let mut buf = serde_json::to_vec(ev).expect("Event is infallibly serializable");
        buf.push(b'\n');
        self.w.write_all(&buf)?;
        self.w.flush()
    }
}
```

(The `expect` is on our own owned `Event`, not external input — the one permitted internal infallibility, consistent with the `unwrap_used` deny on the data path.)

Sample wire shape (the **fixture bytes** the §10 tests assert against are byte-identical to this):

```
{"type":"message_start","v":1,"id":"msg_01…","model":"claude-3-5-sonnet","role":"assistant"}
{"type":"content_start","index":0,"kind":{"text":{}}}
{"type":"content_delta","index":0,"delta":{"text_delta":"Hel"}}
{"type":"content_delta","index":0,"delta":{"text_delta":"lo"}}
{"type":"content_stop","index":0}
{"type":"usage","input_tokens":12,"output_tokens":2,"cache_read_tokens":null,"cache_write_tokens":null,"input_total_tokens":12}
{"type":"finish","reason":"stop"}
{"type":"end"}
```

The `"kind":{"text":{}}` and `"delta":{"text_delta":"Hel"}` shapes are **externally tagged** — this is the resolution of **CR-4** flagged by both mapping specs: `ContentKind` and `Delta` drop internal tagging (`serde(tag=…)`) precisely so the type definitions (§3.2), this sample, and the committed fixture bytes all agree. `Event` keeps `"type"` internal tagging (its outer envelope above), and `Event::Raw` is `serde(skip)` so it never appears here.

### 5.3 Output projections — `--text` (default), `--thinking`, `--json`

**`--text` (default).** Human/REPL mode: emit only `ContentDelta::TextDelta` bytes, concatenated, no framing, no injected trailing newline. Thinking/tool/usage/start events drop. `Finish`/`End` produce no stdout bytes (they still set the exit code). **`Event::Error` is written to stderr** (its `message`, one line) so a mid-stream provider failure is never silent — text mode suppresses event lines from *stdout*, not from the user; the exit code still derives from it. Flush per delta. Terminator is **EOF on stdout** (an in-band `end` line would corrupt human output) — one of the two modes where `Event::End` is not the on-wire terminator.

**`--thinking`.** As `--text`, but `ContentDelta::ThinkingDelta` text is also emitted, *before* the answer, followed by a single `\n` separator at the first non-thinking content: `bz "2+2" --thinking` → `…reasoning…\n4`. This is the lone place text mode injects a separator; any finer structure lives in `--json`.

**An `Image` block in text mode is a FILE, never stdout bytes (bl-0987).** Binary on stdout would corrupt every filter the §5.3 contract exists for (`bz "q" | tool`, `$(bz "q")`, `> file`), and handing the bytes to a system opener (`xdg-open`) would be an impure side effect the lib cannot test and a fork of the unix-filter model. So the sink accumulates the block's `ImageDelta` fragments and, at its `ContentStop`, decodes the base64 once and writes the bytes to **`<dir>/bz-<sha256 hex[..12]>.<ext>`**, then prints that path as one line on **stderr** (the curl idiom: body on stdout, meta on stderr; the same channel `Event::Error` already uses in text mode). stdout is untouched — the model's words, if any, still stream there byte-identically. **The name is content-addressed**, which dissolves every alternative: no clock (impure), no counter (state), no `--out` flag (a new flag is a smell, and `--json | jq` already reaches the base64 for a caller who wants to name it), no `create_new` refusal (the same image is idempotent, a different image never collides), no message id (Google streams none). `<ext>` derives from the media type through the ONE extension↔media-type table `-f` already owns (input.rs `MEDIA_TYPES`, read in both directions — one fact, no second table; a type with two spellings takes its first row, so `image/jpeg` → `jpg`); an unmapped type is `bin`. **`<dir>` is the seam:** the sink takes a directory; `run` passes `"."` (the OS resolves it — the lib never reads the working directory), tests pass a tempdir, so the write is covered without touching the crate tree. The write is mode-invariant within text mode (PLAIN and pretty both write; the file is the answer, not chrome — interactive-output §5) and absent from `--json` (base64 inline) and `--raw` (provider bytes). A failed write is an `io::Error` like any stdout write failure and maps through `pump` unchanged.

**`--tier <priority|standard>` is the processing-LANE request knob** (§3.1's fifth lifted knob, providers.md §6.2): it resolves into the canonical typed `req.service_tier` and is projected per-protocol at `encode` (OpenAI `service_tier:"priority"|"default"`, Anthropic `"auto"|"standard_only"`; Google/Ollama/claude_code narrow it away). It folds like any gen knob — request > `--tier` flag > `BRAZEN_TIER` > config-file `service_tier = "priority"` — and the flag/env use the operator's short word while the field, the file key and every wire spelling use `service_tier`.

**`--image` is the IMAGE-OUTPUT request knob** (§3.1's seventh lifted knob, providers.md §6.3): a bool resolving into the typed `req.image`, folded like `--tier` (request > `--image` > `BRAZEN_IMAGE` > config-file `image = true`) and projected per protocol at `encode`. What comes back is an `Image` block, which `--text` writes to a file (below) and `--json` carries inline.

**`--thinking` is a display projection only — not a request knob; `--reasoning <effort>` is the separate REQUEST knob.** The two are deliberately orthogonal and must not be conflated:

- **`--thinking`** gates whether reasoning reaches *stdout* (inert outside `--text`/`--thinking`; `--json` always carries it); it is **never** added to the outbound body and does **not** enable or budget reasoning at the provider. It is the OUTPUT projection of reasoning that the model already chose to emit.
- **`--reasoning low|medium|high`** is the request-time enablement knob: a portable EFFORT intent that resolves into the canonical typed `req.reasoning: Option<ReasoningEffort>` (§3.1, the third lifted knob) and is projected per-protocol at `encode` — Anthropic `thinking:{type:"enabled",budget_tokens:N,display:"summarized"}`, OpenAI Responses `reasoning:{effort}`, OpenAI Chat `reasoning_effort`, Google `thinkingConfig:{thinkingBudget:N,includeThoughts:true}`, Ollama `think:true` (providers.md §6). It folds like any gen knob (request > `--reasoning` flag > `BRAZEN_REASONING` > config-file `reasoning = "high"`).

This supersedes the prior bl-839c "no flag" decision (which the user reopened — reasoning is table-stakes), but does **not** contradict its core: `body_defaults` remains the **exact-budget / exact-shape escape hatch**, now sitting *below* the portable enum rather than being the only signal. When brazen's three-rung `low|medium|high` is too coarse — an exact `budget_tokens`, an adaptive `{type:"adaptive"}` object, a per-effort override — the routed row's `body_defaults` carries the provider-shaped object verbatim (e.g. `body_defaults = { thinking = { type = "enabled", budget_tokens = 4096 } }`): a non-gen `body_defaults` key resolves into `cfg.extra`, `fill_absent` seeds it into `req.extra`, and every encoder's one `req.extra` fold lands it on the wire (config §4.1, §4.4). The typed `--reasoning` knob WINS over a `body_defaults` reasoning object on a same-named key (the encoder writes the typed projection before folding `extra`, §3.1), so the two never silently combine. A backend that rejects reasoning lists the canonical key `reasoning` in `unsupported_body_keys` (config §4.1.1). The flag is single-source (one typed field) and severable (`unsupported_body_keys` opts a row out without a code edit); `body_defaults` is no longer a *second* home for the common case, only the long-tail escape hatch.

**Pretty text on a tty (interactive skin).** On an interactive terminal the default `--text` mode gains a strictly-additive pretty skin: the **answer on stdout stays byte-identical and unstyled** (the building-block contract above), while human chrome — tool-call lines, a finish/usage footer, styled errors — goes to **stderr**, and `--thinking` reasoning stays on stdout merely wrapped in dim SGR. The lib stays tty-blind: the **stdout**-isatty fact rides `Args.stdout_tty` (the sibling of the `Args.tty` stdin probe, §5.5), and a pure `Style::resolve(stdout_tty, env)` owns the activation predicate (`stdout_tty ∧ Text ∧ NO_COLOR unset ∧ TERM≠dumb`) and every glyph. `--json`/`--raw` are never prettified. See [interactive-output.md](interactive-output.md).

**`--json`.** The full NDJSON event stream of §5.2 — the contract harnesses build on (tool-call `JsonDelta` fragments, `Usage`, block ids, `MessageStart.v`). Everything the text projections drop is here, losslessly, and errors stay in-band on stdout as `Event::Error`.

### 5.4 `--raw` passthrough

The single, knowingly-bent place where normalization is skipped:

- **Decode is identity.** Transport bytes become `Event::Raw(Bytes)` chunks; `RawSink` writes them verbatim, flushing per chunk.
- **The provider's own terminator stands.** brazen does **not** append `{"type":"end"}`.
- **`--raw` is symmetric on input**: stdin bytes are already provider-native and go to transport verbatim (no `parse`, no `encode`). The encode/auth/transport middle is byte-identical to the normalized path — raw is "skip the two translators," not a parallel pipeline. The **body** is verbatim, but the **wire-level headers still ride**: skipping `encode` skips neither the URL, the auth headers, the content-type, nor the row's **static `beta_headers`**. The URL still starts from `{base_url}{path}` (`Protocol::path`) and the shared tail appends only the row's optional `generation_query`; `Auth::apply` still adds the auth headers; and `serve` stamps both `Protocol::content_type()` — the dialect's media type — and the row's `ctx.beta_headers` (e.g. Anthropic's mandatory `anthropic-version`), each ONE home read by both paths — so a verbatim JSON body is parsed by a JSON-body provider (without the content-type openai `chat/completions` 400s the content-type-less POST, bl-da81; without the version header every Anthropic raw request 400s, bl-3e2f). Each of these is the SAME single home the encoded path reads; raw inherits them, it does not send a bare bodyless wire. (Auth-mode-DEPENDENT betas — e.g. an OAuth row's `anthropic-beta` — ride `Auth::apply`, not this static set.)
- **The two halves toggle independently** — the directional split (`--raw=in` / `--raw=out`, bare `--raw` = both; the full grammar + the four combinations are in §5.10.2, settled in §13.14). *Raw in* skips `parse`+`encode` (the verbatim stdin body reaches transport, the positional prompt and `-f` unused); *raw out* skips `decode`/normalize (the `RawSink` byte path above, the provider's terminator standing). The **encode/auth/transport middle and the status peek are shared by every combination**: `--raw=in` still frames+decodes the response into canonical events with the one `End` (§5.6) under whatever `--text`/`--json` projection is set; `--raw=out` still runs the ergonomic constructor and `encode`, but streams the response bytes verbatim — the only encode-observability window, since there is deliberately no `--debug` flag (§2). The framing of a `--raw=in` response reads the **same single fact** the normalized path reads — the request's `stream` — but from the verbatim bytes (a read-only peek; the bytes still reach the wire unchanged), defaulting to a streamed (SSE) frame.
- **HTTP status is still peeked**: a raw 4xx/5xx sets the exit code per §8 even though the body streams raw and no `Event::Error` line is emitted. **A raw 4xx/5xx MUST NOT exit 0** — the one rule `--raw` does not bend, and it holds in **all four combinations**: the exit is SEEDED from the peeked status on a raw-out stream, and DERIVED from the in-band `Event::Error` a non-2xx decodes to on a canonical-out stream.

### 5.5 Input: real pipe vs `--input FILE` (identical path)

The file-vs-pipe distinction **dies at construction** and never becomes a branch:

```rust
fn open_input(flags: &Flags) -> io::Result<Box<dyn Read>> {
    Ok(match &flags.input {
        Some(path) => Box::new(File::open(path)?),  // "simulated pipe"
        None        => Box::new(io::stdin().lock()),
    })
}
```

A file's EOF and a closed pipe's EOF are the same `Ok(0)`. **Parity is a test invariant** (§10). `--input -` is **not** special-cased (no second name for stdin). A missing/unreadable `--input FILE` is exit **66** (`EX_NOINPUT`), distinct from malformed *content* (64).

**`--input` is a single canonical-request document — deliberately not an extensible list.** It is a stdin *replacement* (`open_input` above, `flags.input: Option<PathBuf>` last-wins), so the input model stays **one request**: a positional prompt XOR one stdin/file (below), the clean XOR a file-list would muddy (of N files, which wins the top-level fields? does stdin join the list?). Multi-part composition — multiple turns, system + user + tool-result messages — already has one well-defined home: the **`messages` array inside the one canonical request** the caller assembles. "A list of inputs" has **no single merge semantics** (concatenate the message arrays? merge top-level fields last-wins?), and an ambiguous one would drift (single source of truth). So composition lives in the request body, not a CLI file-list, and brazen adds **no** repeated-`--input` / value-list flag — the existing single document is the right narrow interface.

**`-f` / `--file <path>` — repeatable content-attach (the constructor's file ingredient).** The `--input`-as-list door above stays shut, but it pointed at a real need it was the *wrong shape* for: meeting a caller who simply has **a couple of files to feed in as context**. The right shape is **not** "a list of canonical-request documents" (no single merge, above) but **content-attach**: `-f path` is **repeatable** (`flags.files: Vec<PathBuf>`, **accumulating** — *not* last-wins, the one place this differs from `--input`), and each named file's whole contents become **one content part** — `Content::Text`, or a media part when the extension is in the closed table below. The parts are **context preceding the prompt, in one user message**: the constructed user turn is `[file₁ part, …, fileₙ part, positional-prompt text]` — files first (argv order), the prompt last. So `bz -f notes.md -f data.csv "summarize these"` sends one user message of three text parts, and `bz -f photo.png "what is this?"` an image part plus the prompt. `-f` is a **constructor ingredient**, exactly like the positional prompt — `read_request` assembles the one `CanonicalRequest` from `(files, prompt)` and config/flags fill `system`/`model`/gen-params via `fill_absent`. It is **distinct from `--input`** and reconciles with it, never contradicts: `--input` *replaces* the whole request document ("the caller assembled the request"); `-f` *builds* the one user message ("the caller has files and maybe a prompt; brazen assembles the request"). This is the clean reframe the `--input`-as-list decision pointed to — content-attach was the answer, a request-document list was not.

**`-f -` names stdin — the portable spelling of a capability that already existed.** A `-f` path of `-` reads **stdin** into the same one `Content::Text` part a named file yields, so `bz "name one dish" | bz -f - "how do I make this?"` chains two runs. This is deliberately **not a new capability**: `-f` takes a path, `/dev/stdin` *is* a path, and `open_input`'s file-vs-pipe parity meant `-f /dev/stdin` already worked — but only on POSIX, and brazen ships `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc`, where no such path exists. `-` is the portable, conventional spelling (`cat -`, `tar -f -`, `sort -`), and it is an explicit value **naming** stdin, exactly like a filename — *not* an absent value with a fallback, which is why it composes with the repeatable form under no extra rule. It reads the process's real stdin, never the `--input FILE` reader: `--input` redirects the *request channel*, `-` names the *stream*. Reading it **exhausts** it, so a subsequent canonical parse sees `Ok(0)` — the caller who asked for stdin as text got it as text, and the `-f`-plus-piped-request refusal below cannot fire on bytes already claimed. **No special cases:** `-f - -f -` reads stdin once and the second `-` hits EOF, yielding the empty part `-f empty.txt` already yields; an interactive tty is the shim's `io::empty()` (below), so `bz -f - "q"` at a terminal is an empty part, never a hang; and a non-UTF-8 or unreadable stdin folds into the same exit **66** as a bad file, reported against the `-` path. Crucially this is **opt-in**, so `bz "q"` still never reads stdin — brazen does not join the set of commands that eat a `while read` loop's input (the `ssh`-needs-`-n` hazard). Making a bare positional prompt consume stdin implicitly was considered and **deferred**: it would reverse the positional-wins ruling below and introduce exactly that footgun, whereas `-f -` stays valid and harmless if the implicit default is ever adopted.

**The composition, exhaustively** (`prompt` = a positional prompt; a *request* = a canonical request on stdin/`--input`):

- **prompt + files** → one user message, `[files…, Text(prompt)]`. The positional wins (below), so **stdin is not read** (the existing XOR; any piped/`--input` request is silently ignored, the `head` idiom).
- **files only** (no prompt, empty stdin) → one user message, `[files…]` — the attachments *are* the message. On an interactive tty the shim injects an empty stdin (below), so `bz -f a.txt` at a shell is this case (not a hang), and the bare-invocation hint is suppressed because `-f` is itself a request source.
- **files + a piped request** (no prompt, **non-empty** stdin) → **refused**, exit **64**: `cannot combine --file with a canonical request on stdin`. A pre-assembled request already owns its `messages`; there is **no single merge** of loose file parts into an arbitrary (possibly multi-turn, system/tool-bearing) request — the *same* ambiguity that keeps `--input` one document and not a list (above). The two clean choices stay clean: put the file text in the request's own `messages`, **or** drop the pipe/`--input` and use `-f` + a positional prompt. (Emptiness is whitespace-tolerant: an all-whitespace or absent stdin is "no request" → files-only; any non-whitespace byte is a request → refuse.)
- **no prompt, no files** → unchanged: `parse(stdin)` (the canonical channel), or the bare-invocation hint on a tty.

`-f` is likewise **incompatible with `--raw`** (exit **64**, `--file cannot be combined with --raw`): `--raw` sends the stdin body verbatim and runs *no* constructor, so a file-built message has nowhere to go. So one unifying rule covers both refusals: **`-f` composes only with the positional prompt; it refuses every channel that supplies the whole request body — a canonical request on stdin/`--input`, or `--raw` verbatim bytes.**

**`-f` media-detection — the extension names the part type.** A `-f` path whose extension is in the **closed media table** attaches as the matching canonical media part instead of text: `.png`/`.jpg`/`.jpeg`/`.gif`/`.webp` → `Content::Image{Base64}`, `.pdf` → `Content::Document{Base64}` (§3.1) — the file read as **bytes** (`fs::read`), standard-alphabet base64, the `media_type` from the table (case-insensitive extension match). The variant family is **derived from the media type, not stored twice**: `image/*` → `Image`, anything else → `Document` — one table, one fact. The signal is the **path the caller typed, never magic-byte content sniffing** — the same explicit-signal rule that forbids input-dialect sniffing (§2): a PNG misnamed `notes.txt` reads as text and fails UTF-8 (exit 66) rather than being silently reclassified, and a text file misnamed `x.png` ships as an image for the provider to reject — the caller's name is honored both ways. The table is deliberately **minimal**: exactly the base64 media shapes every routed dialect has a documented projection (or documented reject) for in providers.md — a local file is always `Base64`, so the URL-source narrowings (Gemini/Ollama) never arise, and per-dialect capability stays the *encoder's* published rule, not detection's (`bz -f doc.pdf` routed at Ollama is the encode-time document reject, exit 64; detection is dialect-blind). Everything unmapped — no extension, an unknown extension, and `-` (stdin names a stream, not a suffix) — is the **text path, byte-for-byte unchanged**. **No new flag** (the `Vec<PathBuf>` surface was forward-compatible by design, the door this paragraph's predecessor left open; bl-956c added the canonical variants + per-dialect encodes, bl-b8ef added this detection), and **no size guard** — the provider owns its payload limits and its 4xx already surfaces.

**Errors — like `--input`.** A missing, unreadable, **or non-UTF-8** `-f` file is exit **66** (`EX_NOINPUT`), the same class as `--input`: on the text path one `std::fs::read_to_string` per path folds all three failure modes into one `io::Error` (a text part is UTF-8, so a non-UTF-8 file "was not readable" *as the text it must be*); on the media path `fs::read` folds the two that exist (bytes have no encoding to violate). Both surface on **stderr** before any sink exists (the §5.9 pre-sink fatal region, sibling of the `--input` open), with a message naming the offending path. `-f` composes **orthogonally** with `--system`/`--model`/the gen-params (they shape different fields).

**Positional prompt — the operand tail, through-EOF.** The prompt is the **first, last, and only** positional argument: option parsing **stops at the first argument that is not an option (or an option-argument)**, and **everything from there through EOF is the prompt** — the operand arguments joined by a single space. So `bz what is 2+2` sends `"what is 2+2"` unquoted, and any `-`/`--`/word *after* the prompt begins is **inert text, never an option** (`bz what does --json do` sends the literal words). The corollary — the **brick wall** — is that **options must precede the prompt** (POSIX Utility Syntax Guideline 9, options-before-operands): `bz --json "q"` selects JSON, but `bz "q" --json` sends the prompt `"q --json"`. A leading-dash prompt uses `--` (`bz -- --weird`); if the first non-consumed argument begins with `-` and isn't `--` it is an option (an unknown one → 64), so a leading-flag typo is still caught — clear skies for the operand tail, a brick wall at the front. `read_request` builds `CanonicalRequest{ messages:[User Text(prompt)] }` from that tail and **does not read stdin at all** — the POSIX filter idiom: a program reads stdin only when it needs it, and a reader that stops early leaves the unread remainder as the *writer's* concern (`EPIPE`/`SIGPIPE` on its next write), like `head`. So a positional prompt simply **wins**: any piped stdin is silently not consumed (the positional is the explicit signal — no sniffing, no "silent pick", and **no two-inputs error**), and `bz "hi"` never blocks on or probes an interactive tty. `system`, `model`, and the gen params come from config/flags (merged in §4.4), so `bz what is 2+2` against a configured provider/model is a complete invocation. A harness composing tools/thinking/multi-turn pipes a full canonical request on stdin instead (no positional). Both funnel into the same `CanonicalRequest` — the positional form is a *constructor*, not a second request type.

There is therefore **no prompt-vs-stdin drain and no XOR error** — a present positional wins and `read_request` never touches the reader (above). The only tty concern is the **no-positional** path: bare `bz` (no prompt, no `--input`) calls `parse(stdin)`, and **an interactive tty never reaches EOF**, so that read would hang. Resolution: the `bz` shim probes `isatty(0)` (an impurity kept out of the pure lib, sibling of `restore_sigpipe`, §5.8) and, when stdin is a tty, hands `read_request` an **empty** reader instead of the real stdin; `parse` then sees `Ok(0)` and `run` prints the friendly bare-invocation hint below (exit 64) instead of blocking. A **genuine pipe** (non-tty, e.g. `echo '{…}' | bz`) flows through and is parsed as a canonical request, unchanged. The probe is `#[cfg(unix)]`; non-Unix treats stdin as always present (no tty hang in scope). The lib stays tty-blind on the *read* path — the seam is which reader the shim injects — but **the tty fact is also carried on `Args.tty`** (the same impurity-injection bundle as argv/env, §6.5), the one parameter the pure `run` reads to decide the friendly-bare hint below; the shim's `isatty(0)` probe feeds both. `Args.tty` is `false` for the non-Unix and the pipe cases, so neither path changes.

**Discovery short-circuits and the friendly bare invocation.** Three flags answer **before any config read or network** (a probe must respond even with a broken config or no provider), so they short-circuit in `run` as siblings of `--dump-config`, each writing to **stdout** and exiting **0**: `--help`/`-h` prints a one-screen usage (synopsis; the prompt-XOR-stdin input model; the `--login`/`--list-models` control flags; the flag list; the §8 exit-code table); `--skill` prints the fuller agent-facing **skill card** — a literal markdown file (`SKILL.md`, at the repo root beside `README.md` so it is directly readable and includable on its own) compiled in via `include_str!` (the same single-source pattern as the bundled `defaults.toml`), richer than `--help` with a worked command for every capability; and `--version`/`-V` prints the package version (`CARGO_PKG_VERSION`, the single source). Precedence among the probes is `--help` > `--skill` > `--version` (the shortest self-description wins when several are combined). A closed stdout (`bz --help | head`) maps through `from_io` to SIGPIPE/141, never a silent 0 — the same write-and-flush as `--dump-config`. Separately, a **bare interactive invocation** — stdin is a tty (`Args.tty`), **and** there is no positional prompt and no `--input FILE`, so there is no request source at all — would otherwise hit the empty-stdin parse error; instead `run` writes the same usage text to **stderr** and exits **64** (the usage class). This is the *only* place `Args.tty` changes behavior; the pipe/script path (`Args.tty == false`) still parses empty/malformed stdin as the 64 content error, unchanged. An unknown flag's 64 error also points at `bz --help` so a typo is recoverable. (`--help`/`--version` are flags of the one `parse_args`, short-circuiting identically in `run`/`list_models`/`login`; the shim keys its per-mode seam wiring on the `--login`/`--list-models` control flag, no longer on `argv[0]` — §5.10.1. So `bz --login --help` self-describes via the same shared doc.)

### 5.6 Termination / the end token

- **NDJSON: the end token is the literal line `{"type":"end"}`**, emitted exactly once, last, after any `Finish`/`Usage`/`Error`. **`Finish` ≠ end**: `Finish` is *why* generation stopped; `End` means *the byte stream is over*. A refusal is `Finish{refusal}` + `End`, exit 0. A consumer reads lines until `type == "end"`, then expects EOF.
- **Premature upstream EOF** → an in-band `Event::Error{kind:Transport}`, then `Event::End`, then exit 69. But a **clean** stream also ends in EOF, so this injection is **conditional on `DecodeState.terminated`** (**CR-9**): `decode` sets `terminated = true` when it consumes the provider terminal marker (`[DONE]` / `message_stop` / `response.completed` / `{"done":true}` / a `finishReason`-bearing final chunk). After the body iterator drains, `run` injects the premature-EOF `Error{Transport}` + exit 69 **only if not `terminated`** — a decoded terminal marker **suppresses** the injection. `decode` still **never** emits `End`; `run` owns the single `End` unconditionally. **An NDJSON stream always ends with `end`, even on failure** — one invariant dissolves the "did it finish?" edge case.
  - **The non-SSE 200 body is diagnosed, not discarded.** A 200 that selects the streaming path but whose body is not SSE (a gateway HTML page, a JSON error served with `200`) frames **zero** frames, so `terminated` stays false and the premature-EOF path fires — but a *bare* "premature upstream EOF" would throw away the actual upstream error text. So when the drain reaches EOF with `!terminated` **and the framer emitted zero frames for the whole stream**, `run` attaches the accumulated body head (bounded, 8 KiB) to the error's `provider_detail` — parsed JSON verbatim when it parses, else the bytes as a string — the streaming-path sibling of the non-2xx path's verbatim body preservation (§4.3, `json::http_error`). A stream that framed **≥1** frame keeps the bare error (its content already surfaced; the tail is a real mid-stream cut). "Frames ever decoded" is a `run`-driver-local fact, not stored on the event-blind framer or on per-frame `DecodeState` (sse-decoder §9.1).
- **Every open block is closed on error termination — `ContentStop` before the injected `Error`.** A premature EOF or a mid-stream transport drop can strike while a content block is still open (`ContentStart` emitted, no `ContentStop` yet). Before it pushes the injected `Error{Transport}`, `run` **drains `DecodeState.open`** and emits a `ContentStop` for every still-open index in ascending order — so the sequence is `… ContentStart, ContentDelta*, ContentStop, Error, End`, and the **"every `ContentStart` is eventually followed by a `ContentStop`" invariant holds on failure exactly as on a clean stream** (the same dissolve-the-edge-case move as the unconditional `End`, §3.4). An embedder finalizing per-block state on `ContentStop` never leaks or hangs on a truncated stream. `decode` stays **pure** — it closes blocks itself only on a *decoded* terminal marker (the structureless drain / the structured terminals); `run` **owns** this failure-path injection, exactly as it owns the terminal `End`. A `terminated` stream has already closed its blocks, so the drain is a no-op there — it fires only on the premature paths that inject an `Error`. This is an **additive** guarantee: it adds `ContentStop` events on a path that previously emitted none, never removing or renaming an event, so `EVENT_SCHEMA_VERSION` does **not** bump (§3.2 `v=1` contract).
- `--text`/`--thinking`/`--raw` terminate by **EOF on stdout**.

### 5.7 Flushing & backpressure

Flush after every event — no `BufWriter` accumulation. Backpressure is the kernel's pipe buffer honored by blocking writes: `write_all` blocks when the downstream pipe is full, and because the pipeline is a blocking `Iterator`, we don't pull the next transport chunk until the current event is flushed. No internal queue, no dropped events, no unbounded memory. This is *why* the blocking spine is correct: backpressure is free and end-to-end. We never set stdout nonblocking.

### 5.8 Signals — one mechanism per OS (mutually exclusive)

- **Unix: restore `SIGPIPE` to `SIG_DFL` at startup.** Rust defaults to `SIG_IGN`; we undo it in the `main` shim (one `unsafe libc::signal` call). A write to a closed stdout then kills the process by signal — like `cat | head` — exit **141** (128+13). We never reach a `BrokenPipe` write-error branch.
- **Windows: no SIGPIPE.** `write_all`/`flush` returns `BrokenPipe`, which `ExitClass::from_io` maps to the same exit **141** — the single mapping the production byte adapters share (`pump` on the canonical stream, `write_event`/`fail_inband` on the `--raw`/pre-stream-fatal paths, §5.1). The only place the path differs.
- **SIGINT → 130, SIGTERM → 143** by default disposition — we install no handlers (nothing stateful to unwind; creds are written synchronously inside `Auth::apply` before any streaming). Already-flushed NDJSON lines stay valid. Determinism via *absence* of mechanism.

```rust
#[cfg(unix)]    unsafe fn restore_sigpipe() { libc::signal(libc::SIGPIPE, libc::SIG_DFL); }
#[cfg(not(unix))] fn restore_sigpipe() {}
```

### 5.9 stderr

Silent on the happy path. stderr carries a fatal condition that prevents the stream from starting *and* cannot be in-band — flag/usage parse failure (exit 64) and input-open failure (exit 66), both **before any Sink exists** — **plus** the one in-band error with no stdout home: under `--text`/`--thinking`, `Event::Error` (§5.3), since the text projection suppresses event lines from stdout. In NDJSON mode errors are in-band `Event::Error` on stdout; under `--raw` a 4xx/5xx shows only in the exit code (§5.4). The rule holds: a given failure appears in **exactly one** place — stderr only when stdout cannot carry it.

### 5.10 The committed CLI surface (frozen at 0.1.0)

The CLI **is** the product, and a shipped surface is the hardest door to change — every script that calls `bz` pins it. This section is the **one-way-door contract**: the complete argv / stdin / exit surface, declared frozen at 0.1.0. Two shapes are settled here; their owner-decided provenance + rationale live in §13.13 (control verbs → flags) and §13.14 (`--raw` symmetry). The rest enumerates what is committed and states the **one rule** that keeps the bare-prompt namespace from ever shrinking again.

#### 5.10.1 Control operations are flags, not verbs — and the bare-prompt namespace is total and frozen

`bz "what is 2+2"` is the charismatic core of the product: a **bare leading word is a prompt**. The danger is that control operations used to share the same argv slot. Pre-0.1.0 the shim dispatched on `argv[0]` — `login` and `list-models` were verbs, everything else a positional prompt — so two consequences followed, both bad:

1. `bz login` could **never** be the prompt `"login"`; `bz list-models` never the prompt `"list-models"`.
2. Every *future* top-level verb would **permanently shrink** the set of bare prompts that work: shipping `bz models` later would silently break everyone who today runs `bz "models"`. A one-way door that keeps taking.

**Resolution: control operations are flags in the existing control-short-circuit family, never verbs.** The codebase already expresses control operations this way — `--help`, `--version`, and `--dump-config` are flags that *replace* the data-plane run with a control action and exit, each with its own output shape and no request body. `login` and `list-models` were the inconsistent outliers. Folding them in (`--login`, `--list-models`) **dissolves the special-case `argv[0]` dispatch into the general flag path** (AGENTS.md: "dissolve special cases"; "a new verb is a smell — prefer an existing explicit signal"). `--dump-config`'s own existence refutes model-discovery.md §2's "why a verb, not a flag" argument: a flag *can* be a distinct mode with its own output and no body — it short-circuits in the flag layer rather than no-op-ing the request pipeline.

**The frozen rule (the namespace invariant):**

> The leading positional argument — the first argv element not starting with `-`, or **any** argument after a `--` opts-terminator — is **always** the prompt. It is never a verb and never a mode selector. Control operations are **always** flags (the `--login` / `--list-models` / `--list-providers` / `--count-tokens` / `--serve` / `--dump-config` / `--help` / `--skill` / `--version` family) and a flag cannot collide with a prompt: flags start with `-`, and a literal `-`-leading prompt is reachable after `--`. Therefore the set of strings that work as a bare prompt is **every string**, and it **never shrinks**. A new control operation is a new flag — never a reserved word. `bz "models"`, `bz "login"`, `bz "list"` are valid prompts today and forever. `--count-tokens` (bl-24e5) is the proof the rule holds under growth: a fifth control op, added as a flag, shrank the bare-prompt namespace by nothing.

This is the one-way door we are deliberately **not** walking through.

**Committed control shapes** (provider via the existing `--provider` flag — one provider-resolution path for all three modes, §13.13):

```
bz --login --provider <id> [--browser]   # obtain+store an OAuth/SSO cred (the one interactive surface)
bz --list-models [--provider <id>]        # one round-trip: list the resolved provider's models
bz --list-providers                       # ZERO round-trips: the EFFECTIVE provider table
bz --count-tokens [--provider <id>]       # one round-trip: provider-accurate input-token count of the request
bz --dump-config                          # print the merged config as TOML, exit 0
bz --skill                                # print the fuller skill doc (worked examples), exit 0
bz --help | -h   /   bz --version | -V    # self-describe, exit 0
```

- **`--login`** requires a resolvable provider (it authenticates a *specific* provider, and there is no model to route from): the provider resolves through the SAME fold as a normal run (`--provider`, else a configured provider), and none-resolved is the usual 78/64. `--browser` selects the loopback browser flow (else the headless device flow); `--browser` is meaningful only with `--login`.
- **`--list-models`** resolves its provider exactly as the data plane does (`--provider`, else the row owning a configured `model`; neither → 78). Its output shape is the resolved `OutMode` (`--json` ⇒ the `{"models":[…]}` object, else ids one per line).
- **`--list-providers`** is the read of the **routing table** (config.md §6.1, bl-b679; the table/catalog split is config.md §3.2, bl-6feb) — the local sibling of `--list-models`, which lists one row's *models*. It resolves **no** provider and routes to none: it folds the config the way a run does (`flags.or(env).or(file).or(defaults())`), keeps the rows `route` would scan (named, or credentialed — the same `routable` predicate), and completes each through the one `row::complete` lift, printing `name` / `protocol` / `auth` / `tuning` / `credential` in `providers` order, so the listing's order **is** routing priority and its head **is** the zero-config default. It is the one listing that is **offline by construction** — it takes stdout/stderr/`CredStore` and no `Transport` at all, so zero round-trips is a property of its type. It exists because `--dump-config` deliberately drops the defaults operand (§6.2, config.md §6) and therefore can never show the embedded rows; `--list-providers` keeps that operand because it writes no file. `credential` is `resolved_secret`'s answer minus the network (`not required` / `inline` / `stored` / `ambient` / `missing`), so it cannot disagree with what a run would do. The `tuning` pair (`effort`/`priority` — two booleans under `--json`, one comma-joined column in text) is the same kind of fact for the two request knobs: the dialect's `Protocol::tuning()` declaration AND the row's `unsupported_body_keys` decline, the very pair `strip_unsupported` enforces, so a consumer above brazen keeps no copy of the protocol table (config.md §6.1, bl-50a5).
- **`--count-tokens`** is the harness-support control op (bl-24e5): a consumer that enforces per-role token budgets (lernie's context assembler) needs a **provider-accurate** input-token count, which is wire knowledge — brazen's domain, not the harness's estimate. It **reads a canonical request the SAME way the data plane does** (a positional prompt XOR a canonical request on stdin/`--input`, plus `-f` attachments — `read_request`, §5.5), **resolves provider/model exactly as the data plane does** (`--provider`/`--model`, the model seed placed against the same per-provider cache via `select_model`), then does **ONE round-trip to the provider's count endpoint** and emits `{"input_tokens": N}` under the resolved `OutMode::Ndjson` (`--json`), else the bare number `N`. The output key is always the canonical `input_tokens`, even when the wire field is named otherwise. **One round-trip, no retry, no cache write** (it reads the cache for model resolution, never writes it — it is not the discovery path). The body reuses the routed dialect's own `encode` projection (the count endpoint's body IS the request's messages/system/tools), so the counted request is exactly the shape the data plane would send. **Providers WITHOUT a count endpoint DECLINE** with a `Config` error (exit 78, §8): a fabricated estimate is a lie — the Usage-Option-not-zero principle (§3.2) applied to counting — so brazen refuses rather than invent a number, and the caller's own estimate stays its fallback. Anthropic (`POST /v1/messages/count_tokens`) is the live count path; Google folds too (`models/{model}:countTokens`); OpenAI-chat, OpenAI-responses, and Ollama have no count endpoint and decline. Endpoint knowledge is DATA on the protocol (`Protocol::count_tokens`, the sibling of `models_shape()`/`path()`), defaulting to the decline.
- **Mutual exclusion / precedence.** The three *probes* (`--help`, `--skill`, `--version`) answer before any config or network and win first (`--help` > `--skill` > `--version`) — a probe must respond even with a broken config. The control operations (`--dump-config`, `--list-models`, `--list-providers`, `--login`, `--count-tokens`, `--serve`) are otherwise mutually exclusive; combining two is a usage error (64).
- **Seam wiring stays in the shim.** `--login` needs interactive seams (`BrowserLauncher` / `CodeReceiver` / `Pacer` / RNG) the data plane must never carry; `--list-models` and `--count-tokens` need the cache reader/writer and a stdin reader. So the **shim still chooses the wiring** — it now keys on the control flag instead of on `argv[0]`. Routing is defined **consistently with `parse_args`** (the one authoritative grammar): the shim asks the lib's `route(argv)` — a deep, narrow function built **on** `parse_args` returning `Route { Login, ListModels, CountTokens, Run }` — rather than reading the (private) `Flags` itself or hand-rolling an argument match. So the shim and the lib can never disagree (a value-taking flag whose value happens to look like a control flag, e.g. `--system=--login`, is correctly the value, not a route), AND the full `Flags`/`PartialConfig` surface stays private (the small enum is the whole public addition, not the parser's internals). The shim is coverage-excluded; each lib entry (`run` / `login` / `list_models` / `count_tokens`) then re-parses authoritatively. A parse error (an unknown flag, two combined control ops) routes to `Run`, whose entry re-parses and surfaces the authoritative 64 — so `route` itself owns no error path.
- **Disambiguation is plain getopt — the caller's standard escapes, not a parser heuristic.** An argument is a control operation only by being a literal `--login` / `--list-models` in the option region; everything else is a prompt, and once the prompt region begins a `-`/`--` inside it is inert text, not an option. Two standard conventions close every ambiguity and leave the choice with the caller: **(1)** a bare `--` terminates option parsing — after it everything through EOF is the prompt (joined, §5.5), so `bz -- --login` is the prompt `--login` and `bz -- $UNTRUSTED` can never be read as a flag; **(2)** a flag value that begins with `-` uses the `--key=value` form (`--system=--login`), one argument, never read as a flag. So a process wiring **arbitrary or untrusted content** as the prompt sanitizes with `bz -- '<content>'` — the same idiom as `bl create -- "$TITLE"` — and the `--` guarantees the content can never be interpreted as a flag or control op. No bare word and no injected content is ever mistaken for control surface; the §5.10.1 namespace rule holds without the parser sniffing anything.

#### 5.10.2 `--raw` is directional (`--raw=in` / `--raw=out`), bare `--raw` = both

`--raw` is the single, knowingly-bent place where normalization is skipped (§5.4). It has **two independently-toggled halves** — the verbatim REQUEST in (`parse`+`encode` skipped: the stdin body goes to transport verbatim, the positional prompt and `-f` unused) and the verbatim RESPONSE out (`decode`/normalize skipped: transport bytes stream back as `Event::Raw`). It is "brazen as a dumb authenticated pipe" per half, sharing the encode/auth/transport/status middle with the normalized path (§5.4).

**Value grammar** (bare `--raw` and `--raw=<dir>`; an unknown value is a usage error, 64):

| Spelling | Sets `OutMode` | Input-axis override | Meaning |
|----------|----------------|---------------------|---------|
| `--raw` (bare) | `Raw` | — (derives from `OutMode`) | verbatim in **and** out |
| `--raw=both` | `Raw` | — (derives from `OutMode`) | the explicit spelling of bare `--raw` |
| `--raw=in` | *(unset)* | `raw_in = true` | verbatim request in, **canonical** events out |
| `--raw=out` | `Raw` | `raw_in = false` | **canonical** request in (constructor/stdin, full parse+encode), verbatim response bytes out |

The two facts are **`OutMode == Raw`** (the OUTPUT axis — the `RawSink`) and **`raw_in`** (the INPUT axis — send the stdin body verbatim). Resolution derives `raw_in = raw_in_override.unwrap_or(OutMode == Raw)`. This single derivation is what makes bare-`--raw`'s "both" fall out for free (its `OutMode` is `Raw`, so the input axis derives `true`) **and** keeps the split backward-compatible under the last-wins `OutMode` fold (below).

**The four input×output combinations** (the request half toggles on `raw_in`, the response half on `OutMode == Raw`, independently):

| `raw_in` | raw out | invocation | request half | response half | terminator | exit source |
|----------|---------|------------|--------------|---------------|------------|-------------|
| F | F | *(default)* / `--text` / `--json` | constructor → `encode` | canonical events + one `End` | `End` (NDJSON) / EOF (text) | in-band `Event::Error` |
| F | T | `--raw=out` | constructor → `encode` | verbatim bytes (`RawSink`) | the provider's own | peeked status |
| T | F | `--raw=in` | verbatim body → wire | canonical events + one `End` | `End` (NDJSON) / EOF (text) | in-band `Event::Error` |
| T | T | `--raw` / `--raw=both` | verbatim body → wire | verbatim bytes (`RawSink`) | the provider's own | peeked status |

**Per-half rules** (the §5.5 composition, re-derived per direction): *raw in* keeps stdin-verbatim semantics — the constructor never runs, so `-f` is **refused** (64, `--file cannot be combined with --raw`) and a positional prompt is **unused** (the verbatim stdin body is the request); the refusal keys on `raw_in`, so `--raw=out` (constructor runs) composes with `-f` normally. *Raw out* keeps the §5.4 output rules — the provider's terminator stands, brazen injects **no** `End`, the `RawSink` flushes per chunk. *Canonical out* (`--raw=in`) emits the one `End` (§5.6) and the model cache is still bypassed on the request half (no positional/model routing on verbatim bytes; the §5.3 model-provenance hint is therefore absent). The **raw-4xx/5xx-never-exits-0 rule holds in every combination** (§5.4).

**`OutMode` interaction — one last-wins fold, no new conflict path.** `--raw=out` **IS** an output mode: it sets `OutMode = Raw` and participates in the last-wins `OutMode` fold exactly like `--text`/`--json`/bare `--raw` (§5.10.3), so `--raw=out --json` ⇒ `Ndjson` (json wins — normalized both ways) and `--json --raw=out` ⇒ raw out (normalized in). `--raw=in` does **not** touch `OutMode` — it is the input-axis flag — so it *composes* with the projection: `--raw=in --json` ⇒ verbatim request in, canonical NDJSON out; `--raw=in` alone ⇒ verbatim request in, `--text` projection out. Because bare-`--raw`'s input rawness **derives** from the final `OutMode`, `--raw --json` ⇒ normalized json (the later `--json` moved `OutMode` off `Raw`, so the derived input-rawness lapses) — the pre-split meaning, unchanged. An explicit `--raw=in --json` keeps its input rawness (the override survives, being input-axis independent). A config-file/env `output = "raw"` carries no direction and so means **both** — the symmetric meaning `--raw` has always had — because the derivation reads it as `OutMode == Raw` with no override.

**Provenance.** The split was deferred at 0.1.0 as the rare CLI change here that is *not* a one-way door (bare `--raw` means "both" today and forever, so the split is a pure backward-compatible extension); the owner pulled it forward (2026-07-08, "sure, I can't think of a strong reason not to do this") for the compelling **normalized-in / raw-out** case — the ergonomic request with the exact provider wire bytes out, the only encode-observability window (§2). No existing `--raw` invocation changes meaning (§13.14).

#### 5.10.3 The frozen surface (the full enumeration)

**Generation flags** (the flag layer of the config fold, §6.1; `--key value` and `--key=value` both accepted):

| Flag | Effect |
|------|--------|
| `--provider <id>` | provider row id (else routed from the model) |
| `--model <id>` | model id; a partial/absent id resolves against the cache (model-discovery §4) |
| `--base-url <url>` | host override — replaces the RESOLVED row's `base_url` (same provider, different endpoint: proxy/mock/vLLM/tenant gateway), so a harness needs no temp config file. A top-level scalar folded flag>env(`BRAZEN_BASE_URL`)>file>row; does NOT inject a row — protocol/auth stay the row's (config §4.5). A genuinely new provider is config-file territory (no `--protocol`/`--auth` flags — the door stays shut, config §4.5) |
| `--api-key <key>` | inline credential (else the credential store / env) |
| `--system <text>` | leading system prompt (one `Content::Text`) |
| `--max-tokens <n>` · `--temperature <f>` · `--top-p <f>` | generation params |
| `--timeout <s>` | the **silence budget** in whole seconds: abort when the upstream makes no progress (sends no bytes) for `s` seconds, applied per phase — connecting, awaiting the response headers, and between body chunks (§13.15). It is **not** a wall-clock *total*: a long-but-live stream never trips it (the timer resets on every byte), and a total-duration knob is separately rejected (§13.15). One value; internally it fans onto ureq's connect + response-header + inter-chunk-idle budgets (mechanism, config §4.3), not three surface knobs |
| `--stream` / `--no-stream` | stream the response (default) or fold one JSON body (tri-state, config §4.2) |
| `--reasoning <low\|medium\|high>` | request-time reasoning effort; the portable intent each protocol maps to its native shape (§5.3, providers.md §6) |
| `--tier <priority\|standard>` | request-time processing LANE; the portable intent each protocol maps to its own `service_tier` spelling (providers.md §6.2). Omitted = the provider's default lane |
| `--image` | the reply may include an image (the SEVENTH lifted knob, §3.1): Google adds `responseModalities:["TEXT","IMAGE"]`, OpenAI Responses appends the `image_generation` tool, the other dialects reject with 64 (providers.md §6.3). Pick an image-capable model with `-m` |
| `--thinking` | include reasoning/thinking output in text mode — DISPLAY only, never the body (§5.3) |

**Output mode** (one `OutMode`; the flags set the same field so a later one wins, e.g. `--json --text` ⇒ text):

| Flag | Mode |
|------|------|
| `--text` | default; human-readable text, with the tty-only pretty skin (§5.3, interactive-output.md) |
| `--json` | the full NDJSON canonical event stream (§5.2) |
| `--raw` / `--raw=both` | provider-native passthrough, both directions (§5.4, §5.10.2) — sets `OutMode = Raw`, input-rawness derived |
| `--raw=out` | verbatim response bytes out; canonical (constructor-built) request in — sets `OutMode = Raw` (participates in this last-wins fold), input normal |

**Input-axis flag** (orthogonal to `OutMode` — does **not** set the output mode, so it composes with the projections above; §5.10.2): `--raw=in` — verbatim provider request in, canonical events out under whatever `--text`/`--json` is set. `--in DIALECT` (ingress.md §11) is the third input contract — one client-dialect request on stdin, the dialect response on stdout — mutually exclusive with a positional prompt, with `--raw=in`, and with `-f` (64); it composes with `--raw=out`.

**Input source flags:** `-f`/`--file <path>` (**repeatable**, accumulating — each named file's contents become one content part — text, or `Content::Image`/`Content::Document` when the extension is in the §5.5 media table — prepended in argv order before the positional prompt in the one user message; content-attach, distinct from `--input`; a path of `-` names **stdin**, the portable spelling of `-f /dev/stdin`, so `bz "q1" | bz -f - "q2"` chains — opt-in, so a bare positional prompt still never reads stdin; missing/unreadable/non-UTF-8 ⇒ 66; refused with a piped canonical request or `--raw`, §5.5) · `--input <file>` (read the request from a file instead of stdin — file and pipe die at `open()`, identical path, §5.5; `--input -` is **not** special-cased; missing/unreadable ⇒ 66) · `--config <file>` (use this config file instead of the search path; only changes *which* file the config layer reads — a direct flag still beats it, §6.3).

**Control short-circuit flags:** `--login` (+ `--browser` / `--code <pasted>`, auth.md §7.7), `--list-models`, `--list-providers`, `--count-tokens`, `--serve` (the ingress accept loop, ingress.md §7 — runs until SIGINT/SIGTERM), `--dump-config`, `--help`/`-h`, `--skill`, `--version`/`-V` — each replaces the data-plane run with a control action and exits (§5.10.1).

**The call envelope:** `--envelope` (§5.10.5) — alone on the command line; stdin is one JSON object `{"args": […], "stdin": "…"}` carrying a filtered command line and its input, for a remote tool executor. Not a flag of the grammar above: it is opened before `parse_args` runs.

**Input channels** (§5.5): exactly one request source is used — a **positional prompt** if present (the operand tail; options-before-prompt, through-EOF, §5.5), **else** a canonical request (JSON) on **stdin** (or `--input FILE`, the simulated pipe). A present positional **wins and stdin is not read** — a positional plus a piped stdin silently **ignores** the pipe (the `head` idiom), **not** an error. An interactive-tty stdin with no positional is treated as **absent** (the shim's `isatty(0)`), so bare `bz` at a shell never blocks; it prints the usage to stderr and exits 64. Under `--raw` the stdin body is the verbatim provider request. Config inputs (env `BRAZEN_*` / provider-native vars, the config file) are the lower layers of the fold and are owned by config.md; flags override them.

**Exit codes:** the sysexits table of §8 — `0` (incl. refusal) / `64` usage / `66` no-input / `69` transport·4xx·premature-EOF / `70` 5xx / `77` auth / `78` config / `130`·`141`·`143` signals. **Frozen and coarse** (4xx incl. 429 → 69; retry policy rides `retryable`, not the code, §13.12).

#### 5.10.4 Migration (control verbs → flags)

The data plane is untouched; only the two verbs move. Before → after:

| Was (verb) | Is (flag) |
|------------|-----------|
| `bz login <provider> [--browser]` | `bz --login --provider <provider> [--browser]` |
| `bz list-models [--provider X] [--json]` | `bz --list-models [--provider X] [--json]` |
| `bz -- login` (prompt "login") | `bz login` (now just a prompt — no escape needed) |

Reconciliation scope for the implementation task (filed separately — this design note lands first, per the spec-precedence rule that architecture.md changes before its dependents):

- **Code.** `src/cli.rs` — add `login`/`list_models` bools (and recognize `--browser`) to `Flags`, parsed by `parse_args`; `src/main.rs` — key shim dispatch on the control flag (up to `--`) instead of `argv[0]`; `src/auth/login.rs` — drop `parse_login_args` and the per-verb `--help`/`--version` short-circuit, source the provider from `flags.config.provider`; `src/run/models.rs` — drop the `argv[1..]` verb-skip and its own short-circuit. The shared `HELP` text (`src/run/mod.rs`) moves the `VERBS:` block into the control-flag list. The `bz login` user-hint strings (the `NotLoggedIn`/`RefreshFailed` messages in `src/auth/refresh.rs`/`oauth.rs`, §7.1) become `bz --login --provider <id>`.
- **Specs.** model-discovery.md §2 (the verb framing + the "why a verb, not a flag" note — it defers to architecture.md by its own header) and auth.md §7.2 (`bz login` → `bz --login`) reconcile to this section. §13.5 below is amended.
- **User docs / scripts.** README.md (`bz login …`, `bz list-models …` examples) and `scripts/smoke.sh` (`bz login … --browser`).
- **Tests.** `tests/list_models*.rs`, `tests/login_*.rs`, `tests/oauth_smoke.rs` change `["list-models", …]` → `["--list-models", "--provider", …]` and `["login", <provider>, …]` → `["--login", "--provider", <provider>, …]`.

#### 5.10.5 The call envelope (`--envelope`): the command line as one JSON object on stdin (bl-216d)

**The term.** A *call envelope* is one JSON object that carries a whole `bz` invocation — its argument list and its standard input — for a caller that can hand a child process an input document but cannot type an argv. (Not the *stdio HTTP envelope* of transport.md §5, which frames one HTTP exchange for a transport delegate; the two share a word and nothing else.)

**Why it exists.** A remote tool executor's contract is: the tool's input, as JSON, on the child's stdin; stdout, stderr and the exit code back. For `bz` to be served through one — so a model call, a listing or a sign-in runs on the box that holds the credentials rather than on the box that asked — the input has to **be** the command line. And because the sender is then another machine, the command line has to be **filtered**: an unfiltered one could name a file to attach, another configuration, or the flag that prints one, and nothing credential-shaped may cross that wire. Only brazen knows which of its flags read files or print secrets, so the filter lives here.

**The shape.**

```
bz --envelope      # stdin: {"args": [string…], "stdin": string}
```

`args` (required) is what would have followed `bz`; `stdin` (optional, default empty) is what would have been piped in. The object is closed: an unknown key, a missing or mistyped `args`, a non-string `stdin`, trailing bytes, or no JSON at all is a **malformed envelope**, a usage error (**64**). `--envelope` stands **alone** — the command line it runs is the envelope's, so any argument beside it is a usage error (64), decided before stdin is read.

**The allow-set — seven flags, closed.** An enveloped `args` may contain only:

| Flag | Why a far caller needs it |
|------|---------------------------|
| `--json` | the machine-readable projection of every call below |
| `--provider <row>` (or `--provider=<row>`) | names the row on the executing box |
| `--list-providers` | the routing table |
| `--list-models` | one row's models |
| `--login` | the sign-in catalog (no `--provider`), or a sign-in (with one) |
| `--browser` | the loopback browser flow for that sign-in |
| `--code <pasted>` (or `--code=<pasted>`) | the second command line of a pasted-code sign-in (auth.md §7.7): what a human copied after signing in at the URL the first line printed |

These are exactly the flags that spell the six command lines a server sends: `--json --provider R` (a model call; `stdin` is the canonical request), `--list-providers --json`, `--login --json`, `--list-models --provider R --json`, `--login --provider R [--browser]`, and `--login --provider R --code C`. The set is a set of **flags**, not of whole lines: order is free and any combination of the seven is judged by the ordinary grammar afterwards (so `--login --list-models` is still that grammar's mutual-exclusion 64). No combination of the seven names a file, prints configuration, carries a credential, moves the endpoint or starts a listener, which is the property the set exists for.

**`--code` carries no credential, and that is why it is in the set (bl-2764).** Its value is a one-use authorization code. It redeems only together with the PKCE verifier the first command line parked in the executing box's own store, which no envelope can read or name; sent to any other box, or after the ten-minute window, it is inert. So the sign-in of a row with no device endpoint is two enveloped runs — `--login --provider R` answers the authorize URL on stdout, `--login --provider R --code C` finishes — and the far caller has handled a URL and a code, never a token. `--provider` and `--code` are the two allowed flags that take a value, and the space-separated spelling's value word is the flag's own, never judged as a flag.

**Everything else is refused — exit 64, naming the flag, before anything runs.** Every other flag (`--config`, `--dump-config`, `--input`, `-f`/`--file`, `--api-key`, `--base-url`, `--serve`, `--in`, `--raw`, `--count-tokens`, the generation knobs, the probes, `--envelope` itself, an unknown flag, the `--` terminator) and any **positional prompt** is refused with one line on stderr: ``flag `--config` may not be sent in an envelope (allowed: --json, --provider, --list-providers, --list-models, --login, --browser, --code)``. The refusal happens before the config file is read, before a seam is constructed and before the inner stdin is looked at; stdout stays empty. **No refusal echoes a value** — only a flag's own name (the text before any `=`), and a positional is called `a positional prompt` — so a refused `--api-key=…` is not copied into the executor's log. A malformed-envelope message names a line and column and nothing from the document.

**After the filter it IS the direct run.** `unwrap_envelope` hands the shim back an ordinary `Args` (the envelope's `args`, the **same** environment snapshot, `tty = false` — the inner stdin is a string, never a terminal — and `stdout_tty` as probed) plus the `stdin` bytes, and the shim routes and wires exactly as it does for a typed command line. So stdout, stderr and the exit code are byte-identical to `bz <args>` fed `stdin`, and a model call streams event by event as it always does (§5.7) — the envelope is read whole, the output is not buffered.

**The environment is not filtered.** `BRAZEN_*`, `$BRAZEN_CONFIG`, the XDG roots and the provider-native variables are the **executing box's own** and apply as in any run; that is how such a box is configured, since `--config` is refused. A far caller chooses among the rows that box resolves; it cannot add one.

**It sits before the grammar, not in it.** `parse_args` does not know `--envelope`. The mode is "`argv[0]` is `--envelope`" — a `-`-leading first argument is always an option, never a prompt, so the §5.10.1 namespace rule is untouched (`bz -- --envelope` is a prompt). Consequently an envelope inside an envelope is refused by the allow-set, and a library embedder that calls an entry point without `unwrap_envelope` meets the ordinary unknown-flag 64 — no entry point grew a branch, and `Route` did not grow a variant. `unwrap_envelope` on a command line that is not an envelope returns it untouched and does not read stdin: the direct run is the general path with no envelope.

**What it does not do.** It does not authenticate the sender (the executor's channel does), bound the request's size, or narrow which rows may be named — "use is attempt", and the row's own credential state answers. `--browser` opens a browser **on the executing box**; whether a human is there is the caller's concern — a caller with nobody there sends the bare `--login --provider R` instead, which every `oauth` row answers with a flow finished elsewhere (a device code, or the URL of a pasted-code sign-in).

**Tested by.** `src/tests/cli_envelope.rs` (pure): each allowed line opens to exactly its argv and stdin; every other flag `parse_args` knows is refused by name with exit 64 and no value echoed; each malformed shape is 64; a non-envelope command line passes through with a panics-on-read stdin. `tests/envelope.rs` (the real binary, the simulated provider of §9.7, configuration by environment): for each of the five command lines that predate `--code` the enveloped stdout/stderr/exit equal the direct run's byte for byte; the enveloped model call's first event is read while the provider is still withholding the rest of its response; and a refused flag exits 64 against a config file that is fatal (78) to any run that reads it.

---

## 6. Config & Credentials (XDG, resolution, compiled config)

### 6.1 One schema, one fold, no privileged layer

There is exactly one config type, `PartialConfig`: every field `Option`, every provider entry sparse. Flags, env, file, and built-in defaults are **four instances of the same type**. Resolution is a fold under `Option::or` (highest-precedence operand on the left). No layer is privileged *in code*; precedence is the **order of operands**, which is data.

```rust
#[derive(Default, Clone, Debug, PartialEq)]   // custom Deserialize lives in config/partial_de.rs (the [[provider]] array ⇄ row-list seam)
pub struct PartialConfig {
    pub provider:         Option<String>,
    pub model:            Option<String>,
    pub api_key:          Option<Secret>,       // inline key => stateless, bypasses CredStore
    pub output:           Option<OutMode>,      // the enum is OutMode { Text | Ndjson | Raw }, NOT "OutputMode"
    pub thinking:         Option<bool>,         // --thinking: reasoning before the answer under the text projection (§5.3); inert outside it
    pub max_tokens:       Option<u32>,
    pub temperature:      Option<f32>,
    pub top_p:            Option<f32>,
    pub stream:           Option<bool>,
    pub timeout:          Option<u64>,          // the silence budget, WHOLE SECONDS (config §4.3, §13.15): one value fanned onto connect / response-headers / inter-chunk-idle at the transport seam; NOT a wall-clock total
    pub system:           Option<Vec<Content>>, // leading config/flag/file system prompt (§3.1, §4.4, Decision 10); filled when the request omits its own
    pub providers:        Vec<(String, PartialProvider)>,     // merged sparsely per name; DECLARATION order = routing priority (§4.3.1)
    pub extra:            Map<String, Value>,
}

// There is NO `resolve(flags, env, file, defaults, req)` wrapper. Resolution is two
// visible steps at the call site (run/mod.rs + config §3): an `Option::or` fold, then
// `into_resolved`. The request is NOT a fold operand — only its `model` is consulted,
// for routing — and the env layer is an already-projected `PartialConfig`.
let env_partial = partial_from_env(env)?;             // pure projection of an INJECTED snapshot → a PartialConfig layer
let merged = flags.or(env_partial).or(file).or(defaults());   // getConfigValue table: flag > env > config file > default. NOT a layer: the request.
let cfg: ResolvedConfig = merged.into_resolved(req_model.as_deref())?;  // routes the row (request.model wins, else config model), substitutes the alias once, validates → ConfigError = 78
// fill_absent(req, cfg): for each gen field, req.field = req.field.or(cfg.field); request-present fields untouched (§4.4)
```

The `fold` is the **same merge** for scalars and for the provider table, so the file can override one header on Anthropic without redeclaring the row. Built-in defaults are **not a bootstrap layer** — they are `include_str!("defaults.toml")` parsed through the same `toml::from_str::<PartialConfig>` path; "lowest precedence" = "last operand." A **missing config file is not an error**: it resolves to `PartialConfig::default()` (the identity element of the fold). No `--in-format`. A param a provider *requires* (e.g. Anthropic `max_tokens`) takes its sane default from that provider's row (`body_defaults`, config §4.1) as the **lowest-precedence operand**, so for a field the **request omits**, `getConfigValue` supplies it as **flag > env > config file > row default** (the request is *not* a fold operand — it is clean data, and `fill_absent` fills only what it leaves unset, §4.4); a param the API does not require stays `None` and is omitted — brazen never burdens the caller with a value the model needs, and never invents one the model doesn't.

### 6.2 The "compiled config file you point to"

"Compiling" is **not a build step and not a new verb.** A config file *is* a `PartialConfig` in TOML.

- **Author:** `bz --dump-config [flags…]` resolves the layers and prints the merged `PartialConfig` as TOML to stdout (secrets elided to an inert `"<redacted>"` sentinel — never a literal key, and never a `${VAR}` reference, because secrets live in the credential store or env and never in a dumped config, so no env-expansion mechanism is added). It is `serialize(merged_without_defaults)` — the same fold, no second path.
- **Use:** `bz --config prod.toml < req` loads that file as the *file layer*; because it is a full `PartialConfig` it can define provider rows, so it is a complete invocation with no other flags.

One schema, one (de)serializer; flags and file are the same fact in two encodings, and `--dump-config` is the only bridge. No `compile` subcommand (a new verb is a smell).

### 6.3 Config file location (a chicken-free fold)

```
--config FILE   >   $BRAZEN_CONFIG   >   $XDG_CONFIG_HOME/brazen/config.toml  (fallback ~/.config/brazen/config.toml)
```

### 6.4 Credentials — the ONE sanctioned stateful exception, XDG-correct

| Kind | Unix (`$XDG_*`) | macOS | Windows |
|---|---|---|---|
| Config (non-secret) | `$XDG_CONFIG_HOME/brazen/config.toml` | same (XDG, not `~/Library`) | same (XDG, not `%APPDATA%`) |
| Secrets (one file per provider) | `$XDG_DATA_HOME/brazen/credentials/<provider>.json` | `~/Library/Application Support/brazen/credentials/<provider>.json` | `%APPDATA%\brazen\credentials\<provider>.json` |

The **config** path is XDG on **all** platforms (`config_path`: `$XDG_CONFIG_HOME`, else `~/.config` — *not* `#[cfg]`-gated); only **secrets** follow the per-OS data dir above (`credentials_dir` *is* `#[cfg]`-gated: `$XDG_DATA_HOME` / `~/Library/Application Support` / `%APPDATA%`). Secret files are mode **0600** on Unix (enforced at `put`); Windows inherits the user-profile ACL — a **documented limitation**, not a code branch. One file per provider keeps the blast radius small and makes `bz --login` an atomic temp-file+rename write.

```rust
pub trait CredStore {
    fn get(&self, provider: &str) -> Option<Cred>;
    fn put(&self, provider: &str, cred: &Cred) -> io::Result<()>;
}

#[derive(Serialize, Deserialize)]
pub enum Cred {
    ApiKey { key: Secret },
    Bearer { token: Secret },
    OAuth2 {
        access_token: Secret,
        refresh_token: Secret,
        expires_at: u64,
        #[serde(default)] scope: Option<String>,
        // a non-secret account id some providers bind to the cred and require echoed as
        // a header (OpenAI `ChatGPT-Account-ID`, auth §10.4); `None` for rows with none.
        #[serde(default)] account_id: Option<String>,
    },
}
```

Two methods only — no `is_valid`, `refresh`, `list`, `delete` in the data-plane trait (validity is *computed*; delete is control-plane). Single-source-of-truth applied to creds: **no `is_valid` flag** (freshness is the query `now + SKEW >= expires_at`); **`expires_at` is absolute** (computed once as `clock.now() + expires_in`; storing the relative value would be wrong the instant it's read back); **no `token_type` flag** (the `Cred` variant is the discriminant). The OAuth2 `scope` and `account_id` are `#[serde(default)]`, so a credential file written before either field existed still deserializes — the format grows **additively**, never breaking a stored cred. `Secret` is a newtype whose `Debug`/`Display` redact and whose `Serialize` writes plaintext only into the 0600 file — never into logs, `--dump-config`, or `provider_detail`.

### 6.5 The stateless-purity boundary — drawn at exactly one line

> **`Auth::apply` is the ONLY function in the data plane permitted to touch the credential store or the clock.**

Everything **before** `apply` (resolve, parse, encode) and everything **after** it returns (transport, decode, sink) is a **pure function of `(bytes_in, ResolvedConfig)`**. `apply`'s side-effecting authority is mediated by injected `CredStore` + `Clock`, so even *it* is pure relative to its injected deps. **The library never reads `std::env` (the env arrives as an injected `EnvSnapshot`), never calls `SystemTime::now` (the `Clock` seam), and never touches credentials except through `CredStore`.** It *does* perform two deterministic, injection-controlled file reads — `open_input` for `--input FILE` and `run`'s read of the resolved config path (`config_path(--config, env)` → `read_to_string`, a missing file folding to `PartialConfig::default()`). Both are reads of an *explicitly-named or env-derived* path with no hidden ambient input, so they stay 100%-testable from a tempfile and do not weaken the stateless boundary the §6.5 rule draws (which is about creds/clock/env-as-ambient-state, mediated by traits). Beyond `apply`'s creds + clock, `serve` reads the **model cache** through the injected `ModelCache` seam (model-discovery.md §5) and makes **one local write** to it: on a 2xx with a verbatim model it *learns* the id (model-discovery.md §5.4), the cache analogue of `apply`'s refresh write to `CredStore`. So the data plane is **read-only on the model-list network** (it never GETs `/models`; the `list-models` verb is the cache's wholesale writer) but **not** read-only on the cache file. It stays pure relative to its injected dep exactly as `apply` is — both write a seam, neither touches ambient state — and the "only `apply` touches the credential store or clock" rule is unbroken (the cache is neither). The genuinely impure surfaces — network, secret file, model-cache file, system clock, SIGPIPE — live only in the impls wired by `main()`.

The inline-key path (`--api-key` / `BRAZEN_API_KEY` / `ANTHROPIC_API_KEY`) **never constructs a `CredStore` at all** — it flows as `ResolvedConfig.inline_key`, projected onto `AuthCtx.inline_key` (§4.1) and preferred by `StaticSecretAuth::apply`, so a fully-stateless run touches zero files except stdin (and config, if pointed at one). The store is constructed lazily. The inline secret rides `AuthCtx`, **not** `ProviderCtx`, so it is unreachable from `Protocol::encode` — the boundary is enforced by the type, not merely by discipline.

---

## 7. Auth & SSO (browser launch, OAuth, refresh)

API-key, bearer, and OAuth2 are **one problem**: produce the finished auth headers on a `WireRequest`, given a store and a clock. Differences (where the secret comes from, whether it goes stale, what extra headers it implies) are internal to each impl; downstream is auth-blind.

```rust
struct StaticSecretAuth;  // api_key AND bearer: one impl, two ids; header NAME+scheme from Provider row data
struct OAuth2;            // endpoints/client_id/scopes are DATA on the auth row, read from AuthCtx.oauth (§4.1)
```

`api_key` and `bearer` differ **only** in `HeaderScheme` (`Raw` vs `Bearer`), which already lives on the row's `HeaderSpec` — so they are **one** `StaticSecretAuth` impl mapped from two `AuthId`s, not two structs (a second struct would be the redundant representation single-source-of-truth forbids; see auth.md §3). Both impls are **stateless unit structs** — every per-provider fact (the store key, the inline secret, the OAuth endpoints) arrives on `AuthCtx` (§4.1), so the registry shares one `&'static dyn Auth` per `AuthId` across every row.

- **`StaticSecretAuth::apply`** (behind `api_key` and `bearer`): secret = `auth.inline_key` if present, else `store.get(auth.store_key)`, else `Err(MissingCreds)` (→ 77). Sets the header named by `auth.api_header` using its `scheme` (`Raw` writes the value verbatim, `Bearer` prefixes `Bearer `), so `x-api-key: <key>` and `Authorization: Bearer <token>` are the same code modulo the row's scheme. Refresh is identity — the empty case of "refresh if stale," not a special case.
- **`OAuth2::apply`**: the only impl where staleness exists.

### 7.1 Silent refresh — owned credentials only

Credential fetch carries its source: `store.get` yields `Owned`; the row's store-miss `ambient` discovery yields `Borrowed`. The source is known exactly at fetch, so it is carried beside the `Cred`, never guessed later from token strings or stored as a second field on the credential.

```rust
let fetched = fetch_cred(store, auth)?; // { source: Owned | Borrowed, cred }
let token = if is_expired(fetched.expires_at, clock.now()) {
    if fetched.source == Borrowed {
        return Err(AuthError::BorrowedExpired); // 77: refresh with the owning tool
    }
    let wire  = build_token_exchange_request(cfg, Grant::Refresh(&fetched.refresh_token));
    let bytes = tx.send(wire)?.collect_to_end()?;
    let fresh = parse_token_response(&bytes, clock.now())?;
    store.put(auth.store_key, &fresh.as_cred(&fetched.refresh_token))?;
    fresh.access_token
} else { fetched.access_token };
```

Detection is a pure comparison against the injected `Clock`. **Owned** refresh reuses the Transport seam and persists before use so the next process starts fresh. **Borrowed** state is read-only: a fresh access token authenticates this invocation; a stale one returns Auth/77 before a refresh POST or `put`, directing the operator to its owner. Brazen neither mutates the foreign file nor adopts its rotation into the XDG store. A failed owned refresh remains 77 with the `bz --login` remedy. Refresh never escalates to a browser.

### 7.2 First-time login — a separate control plane (`bz --login --provider <id>`)

> **Spelling (§13.13):** login is the `--login` control flag, not an `argv[0]` verb; its provider rides the existing `--provider`. The quarantine and flow logic below are unchanged — only the invocation spelling moved (`bz login <provider>` → `bz --login --provider <id>`). The `bz login` shorthands elsewhere in §7 are the pre-migration spelling, reconciled with the code by the §5.10.4 implementation task.

Interactive login is the **only interactive surface**, deliberately quarantined out of the data plane so `run` never blocks on a browser. It is a distinct verb whose entire job is to obtain a `Cred::OAuth2` and `CredStore::put` it. Two flows, selected by capability not vendor:

```rust
pub trait BrowserLauncher { fn open(&self, url: &str) -> io::Result<()>; }    // argv asserted as DATA when faked
pub trait CodeReceiver    { fn await_code(&self) -> io::Result<Callback>; }   // real = 127.0.0.1:0 listener
```

**(a) Device-code flow — default, headless-friendly:** which device-code **wire** runs is a data read of the row's `device.style` (auth.md §7.3), never a vendor branch, and both wires share one poll driver so the deadline, the pacing and the interval arithmetic are decided once. `rfc8628` (the default): POST device-authorization → print `user_code`+`verification_uri` to **stderr** → poll the token endpoint every `interval` s (default **5** if absent); on `authorization_pending` keep polling; on `slow_down` add 5 s cumulatively; stop+error if `device_code` expires (deadline via injected `Clock` — tests don't sleep). `codex` (auth.md §10.8): OpenAI's pre-standard variant, whose poll signal is the HTTP **status** and whose success answers an authorization CODE, spent through (b)'s very same exchange.

**(b) Auth-code + loopback (RFC 8252) — `--browser`:** bind ephemeral port on the IPv4 loopback **literal `127.0.0.1:0`** (RFC 8252 §7.3 mandates the literal, *not* `localhost`, and any port — a real shipping-client interop bug) → build authorize URL with **PKCE** (`S256`) and `redirect_uri=http://127.0.0.1:<port>/callback` → `BrowserLauncher::open` → `CodeReceiver::await_code` captures `?code=&state=` → `parse_callback` validates `state` (CSRF) → token exchange → `parse_token_response` → `put`.

OAuth logic is the set of **pure functions** `build_authorize_url`, `parse_callback`, `build_token_exchange_request`, `parse_token_response`, `is_expired` — table-testable from literals. Auth-code, device-code, and refresh are three `Grant` inputs to the *same* token-exchange builder, not three paths. (Anthropic's specific `client_id`/scope are operator-supplied **data on the auth row**, never hard-coded vendor policy in the core.)

### 7.3 Browser launch — the only conditional compilation

```rust
fn browser_argv(url: &str) -> Vec<String> {   // PURE: returns argv, does not exec
    match std::env::consts::OS {
        "macos"   => vec!["open".into(), url.into()],
        "windows" => vec!["cmd".into(), "/C".into(), "start".into(), "".into(), url.into()],
        _         => vec!["xdg-open".into(), url.into()],
    }
}
```

Tested **as data** (assert the argv per OS); the real `Command::spawn(argv)` is the one logic-coverage-excluded line, alongside the socket bind.

---

## 8. Error Model

Every failure → `Event::Error(CanonicalError{ kind, message, provider_detail })` AND a POSIX exit code. Errors travel **in-band through the same Sink**, then exit is set — one path, no special "error mode." `retryable` and the exit code are **computed from `kind`**, never stored. **No `panic!`/`unwrap` on external input** (`#![deny(clippy::unwrap_used, clippy::expect_used, clippy::panic)]` on the data path). Provider-error *parsing* lives in each `Protocol::decode` (pure, tested without network). **Even under `--raw`, peek the HTTP status** so a raw 4xx/5xx never exits 0. For a **non-2xx handshake**, that peeked status is **carried on the whole-body `Frame` (`frame.status: Some(code)`, sse-decoder §9)** so `decode` derives `kind = ErrorKind::from_http_status(status)` from the authoritative value — `401|403 → Auth`, else `Provider{status}` (which already carries exit + `retryable`, so no second table). The body's `error.type`/`error.code` are diagnostics only and ride `provider_detail`; a `decode` must **never reconstruct the status from them** — the status has one home (the response) and is read, not guessed. Only a mid-stream in-band error (a 2xx stream, no governing status, CR-10) derives `kind` from the body. On that same non-2xx handshake the **`Retry-After` response header** (another fact the body never holds) is captured on `TransportResponse` and stamped onto the error as `retry_after_seconds` (§3.3) — the carried transport pacing hint for a caller's retry loop, distinct from the `provider_detail` body.

Exit is computed (`from_kind` / `from_io`); last-error-wins; a signal supersedes everything.

| Code | Symbol | Class / `kind` | Trigger |
|-----:|--------|----------------|---------|
| **0** | `EX_OK` | success; also **Refusal** (`Finish{refusal}`, HTTP 200) | normal completion incl. provider refusal |
| **64** | `EX_USAGE` | `Usage` / `ParseInput` | bad flags, unknown flag, malformed stdin JSON |
| **66** | `EX_NOINPUT` | `Usage` (input-open) | `--input FILE` missing/unreadable |
| **69** | `EX_UNAVAILABLE` | `Transport`; `Provider` HTTP **4xx** (incl. 429) | connect/DNS/TLS/timeout, upstream client error, premature EOF |
| **70** | `EX_SOFTWARE` | `Provider` HTTP **5xx** | upstream server error/overloaded (`retryable=true`) |
| **77** | `EX_NOPERM` | `Auth` | 401/403, missing creds, OAuth refresh failure, login failure |
| **78** | `EX_CONFIG` | `Config` | no provider resolved, bad/contradictory config, unknown provider/model |
| **130** | — | `Interrupted` (SIGINT) | 128+2, by signal |
| **141** | — | `Interrupted` (SIGPIPE/BrokenPipe) | 128+13; Unix by signal, Windows by mapped write error |
| **143** | — | `Interrupted` (SIGTERM) | 128+15, by signal |

> **Table note (CR-10):** the `Provider` rows above are reached two ways — from the HTTP status of a failed handshake, **or** from an in-band mid-stream `Event::Error` whose `kind` was set by `decode`. For the in-band case the exit comes from the carried `kind` via `from_kind`; **the 2xx HTTP status of the streaming handshake is not consulted.**

**429 (rate limit) → 69**, distinguished by computed `retryable=true`, not a unique exit code (a new code would be a second home for "is it retryable"). This refines the skeleton's flat "all 4xx→69": 429 stays 69 and the meaning lives in `retryable`/`provider_detail`.

**`--count-tokens` on a provider with no count endpoint → 78** (§5.10.1, bl-24e5), reusing the existing `Config` class — no new code. The provider resolved cleanly and the flag is valid; what is contradictory is asking a provider that has no count endpoint to count (the "bad/contradictory config" trigger of the 78 row). It is **not** 64: 64 is a *grammar* fault (bad flag, malformed stdin), and the invocation grammar here is well-formed. It is **not** a 0 with a fabricated number: an estimate `bz` cannot make accurately is the caller's to make (Usage-Option-not-zero, §3.2), so `bz` declines loudly rather than lie quietly, and the message names the provider and points the caller back to its own estimate.

> **Decision — exit-code granularity (one-way-door review, RESOLVED: KEEP coarse, no split).** The owner asked whether to split 429 (or retryable provider errors generally) out of 69 into its own exit code. **No.** The exit code encodes the *sysexits failure class* — **where/what failed** (usage 64 / no-input 66 / transport·4xx 69 / 5xx 70 / auth 77 / config 78) — **not the retry policy.** `retryable` is an orthogonal query that cross-cuts that axis: transport is retryable but rides 69, a 400 is not retryable but also rides 69, a 5xx is retryable on 70. So exit 69 deliberately already conflates a retryable transport fault with a non-retryable 400 — the exit channel is *not* a retryable signal and was never meant to be. A split has only two shapes, both worse than the status quo:
> - **Single "retryable provider error" code** — re-homes the `retryable()` fact in the exit table (the exact second-home §3.5/§8 forbid; two reps drift). It also *fails its own use case*: the other retryable conditions (transport, 5xx) stay on 69/70, so a shell retry loop gating on the one new code still can't catch them all. Truly encoding retryable in the exit channel would mean collapsing transport+429+5xx into one code, destroying the transport-vs-client-vs-server distinction 69/70 give.
> - **Per-status fan-out** (429 its own code, then 503-vs-500 would demand the same) — sysexits is a fixed 64–78 vocabulary with no rate-limit entry, and this just mirrors HTTP status into exit codes, which `--json` already carries losslessly.
>
> Granularity already lives in the structured channel, strictly finer than any exit-code split could give: `bz --json` emits `{"error":{"kind":{"provider":{"status":429}},"message":…,"provider_detail":<raw body verbatim>}}`. A consumer branches on the exact `.kind.provider.status` (every status, not just 429) and reads `provider_detail` for hints an exit code can never carry (e.g. a `retry-after`). Structured discrimination belongs in the structured channel — `--json`/`provider_detail` (§5.2) — not in the coarse POSIX exit code.
>
> **Confirmed no shell consumer needs the split.** `bz` is single-shot — it never retries (no backoff anywhere in the data path); retry/backoff is the *caller's* job, and a caller orchestrating retries is already scripting (so `--json`+`jq` is available and they want `provider_detail` anyway). The repo's only shell consumer (`scripts/smoke.sh`) reads `$?` solely to assert expected codes, never to gate retry. `CanonicalError::retryable()` has no production caller — it is the canonical *home* of the fact, surfaced on the wire via the serialized status. If a pure-POSIX retry consumer ever materializes, the cheapest answer is still NOT a new exit code but an explicit opt-in flag — deferred, severable, built only on demand, and even then weighed against "just use `--json`."

**In-band mid-stream error → exit by `kind`, the 2xx HTTP status is NOT consulted (CR-10).** The table above is HTTP-status-driven, but Anthropic (and others) emit in-band SSE `error` events **after** the `200` handshake. An in-band `Event::Error` is produced by `decode` with **no governing HTTP status**, so its exit is set from its `CanonicalError.kind` via `ExitClass::from_kind` **directly** — never from a fabricated HTTP status. `decode` maps a mid-stream provider error to a `kind`: overloaded / 5xx-class → `Provider{status>=500}` → exit **70**; rate-limit → `Provider{status:429}` → exit **69**; otherwise `Transport` → exit **69** as the safe default. The successful `2xx` of the streaming handshake is not consulted for an in-band error — the `kind` carried on the event is the single source. **Last-error-wins** (a later in-band error overrides an earlier exit), and a **signal still supersedes** everything.

```rust
enum ExitClass { Ok, Usage, NoInput, Unavailable, Software, NoPerm, Config, Sig(i32) }
impl ExitClass {
    fn code(self) -> u8 { /* 0,64,66,69,70,77,78, or Sig(n) as u8 */ }
    fn from_kind(k: ErrorKind) -> ExitClass { /* pure, table-tested */ }
    fn from_io(e: &io::Error) -> ExitClass {
        match e.kind() { ErrorKind::BrokenPipe => ExitClass::Sig(141), _ => ExitClass::Unavailable }
    }
}
```

`code()` returns a numeric `u8`, not `process::ExitCode`: the numeric table is the single source of truth and is *directly* asserted (the opaque `ExitCode` has no `PartialEq`/accessor, so it can't be table-tested). The pure lib computes the `u8`; the `bz` shim materializes `process::ExitCode::from(code)` at the one process boundary (`main.rs`, the sole uncovered file). `from_kind(Interrupted)` defaults to `Sig(130)` (SIGINT); a live signal supersedes it via the signal path.

---

## 9. Testability & 100% Coverage

100% line coverage with **zero live network**, enforced by `cargo llvm-cov --fail-under-lines 100` (Makefile `make cov`, pre-commit hook) plus the 300-line/file rule.

### 9.1 The single seam, mocked

`trait Transport` is the only impure surface. `MockTransport` returns a fixed `status` + a `Vec<io::Result<Bytes>>` (which may contain an injected mid-stream `Err`) and optionally asserts the `WireRequest` (method/URL/headers/body — validating encode+auth end-to-end without network). A transport drop is just an `Err` element — the same `?` handles it as a clean read. **OAuth refresh reuses this seam** (no second mock).

### 9.2 Pure functions over fixtures (the bulk)

`parse`, every `encode`/`decode`, the `SseDecoder`/NDJSON line-framer, `resolve` (injected env snapshot), every `Sink`, the error→`CanonicalError`→exit-code mapping, and all OAuth URL/token builders+parsers are pure and table-tested from literals or golden captures.

**Golden SSE fixtures** (`tests/fixtures/<provider>.sse`), recorded from real streams, committed verbatim. v0.1 ships at minimum: `anthropic_messages_basic`, `anthropic_messages_thinking_tools` (carries a `signature`), `anthropic_messages_refusal` (HTTP 200 → `Finish{Refusal}`, exit 0), `anthropic_messages_pause`, `anthropic_error_overloaded` (HTTP 529 → exit 70), `openai_chat_basic`, `openai_chat_tools`, `openai_error_4xx`/401.

**The executable single-source-of-truth check:** `anthropic_messages_basic.sse` and `openai_chat_basic.sse` represent the *same logical response*; a property test asserts `normalize(decode_all(A)) == normalize(decode_all(O))`, where `normalize` drops only provider-inherent identity. Plus universal invariants over every fixture: decode ends in exactly one `End`; every `ContentDelta.index` has a preceding `ContentStart` and a following `ContentStop`; `Usage` fields are `Option`; the first event of any non-error stream is `MessageStart` carrying `v == 1`. **The start/stop bracketing invariant holds on error termination too** (§5.6): a premature stream cut before its terminal marker with a block still open is fed through the same check, and `run`'s drain-on-error `ContentStop` synthesis keeps every `ContentStart` bracketed — so "open at end" is asserted for *failed* streams, not only clean ones.

### 9.3 Deterministic streaming via adversarial rechunking

Every fixture is fed through a rechunker at hostile boundaries — `OneByte`, `MidData` (inside `data:`), `MidUtf8` (split a multi-byte sequence), `MidJsonNumber` (`"12"|"34"`), `WholeFixture` — and a parametric test asserts the decoded `Vec<Event>` is **identical across all strategies**. `MidUtf8` is what forces the `SseDecoder` to buffer a partial frame and partial UTF-8 tail (`Vec<u8>` until a blank-line terminator; `str::from_utf8` only complete frames). Mid-stream drop is `OneByte` + a trailing `Err`.

### 9.4 Browser/OAuth offline

`FakeBrowserLauncher` records argv as asserted data (never executes); `FakeCodeReceiver` returns a canned `?code=…`; the token exchange is `MockTransport::send`; `FakeClock` drives both fresh and stale branches with no time dependency. The real `browser_argv` is tested as data for all three OS values on one Linux runner. The loopback `CodeReceiver` is integration-tested in-process (real bind on `:0`, a test thread POSTs the code), so even the real receiver is exercised offline — only `main`'s OS-browser spawn line is uncovered.

### 9.5 Why 100% is real, not gamed

- **The only uncovered code is the `bz` shim** (`src/main.rs` + `src/native/` — the impure native wiring), excluded via `--ignore-filename-regex 'src/(main\.rs|native)'`; everything else (the library) is at 100%. `run` is exercised end-to-end with `MockTransport`. brazen ships as **one crate** (lib `brazen` + bin `bz`, so `cargo install brazen` builds the `bz` command), so the network-free invariant is no longer the crate graph's — `tests/purity.rs` enforces it instead, failing if any library module imports `ureq`/`libc`/`std::net` (§10, bl-c1e2, was bl-c420).
- **No `unwrap`/`panic` on the data path**, so there are no "impossible" arms to exclude — an unreachable arm is either dead code (delete it) or a missing test (add the fixture). Each forward-compat catch-all — `FinishReason::Other`, `Event::Other`, `ContentKind::Other`, `Delta::Other` — is covered by a deliberately-unknown fixture (`tests/canonical_event.rs`), proving the `v=1` no-error-on-unknown contract (§3.2) *executes* rather than merely being asserted in prose.
- The genuinely-unhittable rule is **reframe to remove the branch, not exclude it.**

### 9.6 stdin/`--input` parity & end-to-end `run`

One test feeds identical bytes through `Cursor<Vec<u8>>` and a `tempfile`, asserting byte-identical event streams (the executable proof that file-vs-pipe dies at `open()`). A second pair proves the **positional prompt** `bz "PROMPT"` and the equivalent stdin request build the same `CanonicalRequest`, and that a positional prompt *ignores* piped stdin (handing `read_request` a panics-on-read reader proves it is never touched — the pipe is the writer's concern, never an exit-64). **`fill_absent` + `getConfigValue`** are pure table tests: a field the request *sets* is returned untouched; a field it *omits* resolves **flag > env > config file > row-default**; and `--config FILE` only changes which file the config layer reads (a direct flag still beats it). The full `run` is called with a `Cursor` stdin, `Vec<u8>` stdout, fixture `MockTransport`, in-memory `CredStore`, and `FakeClock` — every mode (`--text` default, `--thinking`, `--json`/NDJSON, `--raw`, error-to-stderr-under-text, error-in-band-then-exit, refusal-exit-0, raw-4xx-exit-69) is one `run` invocation. **SIGPIPE** mapping is tested as the pure exit-code table (`signal_exit(SIGPIPE)==141`) plus one Unix integration test (`bz | head -c1` → real 141); the Windows path is covered on Linux via a `MockWriter` returning `BrokenPipe`.

### 9.7 Simulated-provider conformance (real transport, no real provider)

`MockTransport` ignores the request URL and the network, so a whole class of wire defects (the `ureq` round-trip itself, the non-2xx status peek, content-type handling) passes offline. The **live** suite (§10 below, README "Live conformance suite") closes that gap but needs real keys, so it is `#[ignore]`d and never runs in CI. The **simulated** tier (`tests/sim_conformance.rs` + `tests/sim_support/`, bl-7d5d) sits between them: a tiny loopback HTTP server (`FakeProvider`, `std::net` — no async, no new dep) replays the golden `tests/fixtures/*.sse`/`*.ndjson` captures, a temp `--config` points a provider row's `base_url` at it, and the **real `bz` binary** runs against it over the **real `HttpTransport`**. It asserts the normalized canonical grammar for all five providers (the surface that is identical across every provider) and that an HTTP `401` maps to exit `77` through the real status-peek — proving the end-to-end wire path with **no real provider and no key**. Not `#[ignore]`d, so it runs in plain `cargo test` (hence the CI matrix, on every platform). It is black-box (drives the bin, no lib linkage), so like the live suite it adds no library-coverage obligation. A sibling suite, `tests/sim_media.rs` (bl-d264), drives the **request** half through the same fake: `FakeProvider::capture` hands back the body the server drained, and the tests pin that a `bz -f red.png`/`-f report.pdf` attachment (§5.5 media-detection) actually reaches each dialect's wire as standard base64 with its media type (Ollama's bare `images` array excepted, and its no-document-slot reject pinned as exit 64 with **no request sent**). The `Sim` provider-row table lives once in `sim_support` — both suites read it, so they cannot drift.

#### 9.7.1 Reference-client application-wire conformance

A second offline tier may pin an **operator recipe** against a scrubbed first-request capture from a reference client. This compares application intent, not literal transport identity: HTTP implementation details, header serialization, TCP, TLS ClientHello, ALPN, and packet bytes are outside the contract (selectable transport is the separate `bl-a0ea`).

The Claude-session fixture is from Claude Code **2.1.217** print mode's first inference POST, captured against loopback with a fake OAuth token. Its normalization is deliberately closed:

- method and request target are exact: `POST /v1/messages?beta=true`;
- header names are case-insensitive and order-independent; `Content-Length`, `Host`, `Connection`, and `Accept-Encoding` are transport-owned and removed; the bearer value becomes `<borrowed-oauth-token>`; random `X-Claude-Code-Session-Id` / `x-client-request-id` are removed;
- explicitly rejected telemetry is removed: all `X-Stainless-*` headers and body `metadata` (device/account/session ids);
- explicitly rejected dynamic context is removed: the billing-attribution system block and generated account/date/system-reminder context;
- the approved customization regions are substituted with the fixture's operator-owned values: the accepted Claude identity lead, custom system tail, custom tool array, and one user turn. This is the capability being tested, not reference-client policy to copy;
- every remaining header, query pair, JSON key, empty-vs-omitted choice, cache marker, and value is pinned. JSON object member order is ignored, but arrays and values are exact; normalization has no catch-all deletion.

The equivalent Brazen side is driven through `--raw=in` with the operator row: raw body bytes bypass canonical cache/body rewriting while the shared generation tail supplies query, static headers, and auth. The test asserts **one** captured request, normalizes only the list above, and compares the resulting method/target/header map/body value to the committed fixture. Any undeclared application drift fails offline. The fixture and test do not create a built-in profile: no provider row enters `data/defaults.toml`, no `ProtocolId` is added, and the shipped exec-backed `claude-code` row is untouched.

### 9.8 Lib↔CLI interface parity (the published surface == the typed interface)

**The invariant.** The public `brazen` library surface is **exactly** the interface its entry points define — no more, no less. That interface is the **typed I/O**: a `CanonicalRequest` in, an `Event` stream out (the canonical model, §3, is the single source of truth), exposed through the `generate` entry point (§1) — plus the seams and config that drive it (`Host`, the traits, `ResolvedConfig`, …) and the two control verbs (`login`, `list_models`). The byte `bz` CLI is **one serialization** of exactly this. Every `pub` item is a 1.0 promise the moment a real release is cut, so the surface is held to that interface, not to whatever the test suite happened to need visible.

**The typed types ARE the interface (bl-b4a9 corrected bl-46e6).** bl-46e6 narrowed the surface to "what the `bz` binary *names*" — but `bz` is a thin byte-shim that pipes `stdin → run() → stdout` without ever naming `CanonicalRequest`/`Event`, so that oracle wrongly dropped the typed I/O. The canonical request and event vocabulary the wire format encodes ARE the interface, one serialization removed; exposing them is not widening the surface, it is *naming* it. So `generate` exists (the typed core, §1) and the request/event vocabulary is public. The §3.2 `v=1` forward-compat contract (`#[non_exhaustive]` + `Other` catch-alls) now protects both an embedder's `match` over the typed `Event` AND the wire — one contract, two encodings.

**Why the surface used to drift, and the fix.** Black-box integration tests in `tests/` can see only `pub` items, so unit-testing an *internal* (the pure `parse`/`pump`, the OAuth wire builders, `select_model`, the registry, every `Sink`) forced it `pub` — **test layout was driving the semver surface**. The fix: the unit/integration suite is **relocated in-crate** under `src/tests/` (declared `#[cfg(test)] mod tests;`), reaching non-interface internals through a `#[cfg(test)] pub(crate) use` **prelude** in `lib.rs` — invisible to `cargo public-api`/external consumers and stripped from every release build, so the tests stay ergonomic (`crate::Foo`) while the surface stays the interface. Modules are **private** (`mod foo`, never `pub mod`); the surface is declared **exclusively** by the crate-root `pub use` block. (`src/tests/` is the tests, not the lib-under-test — excluded from the coverage denominator like `src/native`, Makefile `cov`.)

**The invariant is a TYPE-CLOSURE, derived mechanically (no allowlist).** `tests/interface_parity.rs` parses the real sources with `syn`:

- **ROOTS** = every `pub` FN/CONST re-exported at the crate root (`run`, `generate`, `login`, `list_models`, `unwrap_envelope`, `browser_argv`, `parse_ambient`, `query_from_request_line`, `EVENT_SCHEMA_VERSION`, `VERSION`) — the entry points a consumer calls/reads. (`VERSION` = `env!("CARGO_PKG_VERSION")`, the linked crate's own version, so a downstream compares `bz --version` to `brazen::VERSION` without parsing a manifest.)
- **CLOSURE** = every crate-defined TYPE transitively reachable from a root's signature, walking struct fields, enum variants, and trait-method signatures (so `generate`'s `CanonicalRequest`/`Event` pull in the whole vocab; `Host`'s traits pull in `WireRequest`/`Cred`/…).

The test asserts the set of `pub` TYPES at the crate root **== CLOSURE**, naming offenders on each side. Forward-compatible: a new entry point pulls its I/O types into CLOSURE automatically, with no per-capability edit. The two failure directions:

- **ORPHAN** (a `pub` type no entry point reaches): caught by this test (`types − CLOSURE`). Demote it to `pub(crate)`.
- **LEAK** (a private type in a public signature): caught by the **compiler** — `#![deny(private_interfaces, private_bounds)]` in `lib.rs` makes it a hard error. So the test polices orphans; the type system enforces no leak.

This is the same shape as `tests/purity.rs` (§9.5, §10): an invariant the crate graph can no longer enforce since lib+bin collapsed into one crate, re-established as an executable test. Internals the interface does not reach (`pump` — now the *production* byte adapter, §5.1; `Frame::as_str`; the OAuth builders) are `pub(crate)`/`#[cfg(test)]`-gated, neither published nor dead code in the release binary.

---

## 10. Portability

Target matrix (CI): **Linux / macOS / Windows × x86_64 / aarch64**, plus **`x86_64-unknown-linux-musl`** for the static-binary story. Six targets build **and test** on a native runner (portability proven by execution); the seventh, **`x86_64-apple-darwin`**, is **cross-built** on the Apple-Silicon runner (linking proven, not executed) because GitHub is sunsetting its only Intel-mac runner (`macos-13`, which stopped executing — cancelled every run). That gap is acceptable precisely because the native surface is deliberately tiny: the lib is pure portable Rust, and the one OS branch (browser argv) is tested as data on a runner that *does* execute. The matrix stays green because there is so little platform-specific code to break.

| Concern | Choice | Why it cross-compiles cleanly |
|---|---|---|
| TLS | `rustls` + `webpki-roots` (default); OS store behind the OFF-by-default `native-certs` feature (§12) | no OpenSSL/system lib, no `pkg-config`; the crypto provider is `aws-lc-rs`, whose `aws-lc-sys` is vendored C/asm, statically linked; identical on musl/Windows/macOS. Key exchange offers the hybrid post-quantum X25519MLKEM768 first, X25519/P-256/P-384 behind it (see "Key exchange" below) |
| HTTP | minimal **blocking** client (`ureq`-class, rustls-backed) | fits the pure-`Iterator` pipeline; `into_reader()` streams chunk-by-chunk; no async runtime weight |
| Proxy | ureq's default: env-driven, no flag (see below) | `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`NO_PROXY` honored on every platform via `Config::default()`; nothing platform-specific |
| Async runtime | **none** | blocking spine → no tokio, no async color; if ever justified it stays *behind* `Transport` |
| Paths/creds | `directories`/`etcetera` | `$XDG_*` (Unix), `%APPDATA%` (Win), `~/Library` (macOS) uniformly; 0600 on Unix; documented Windows-ACL limitation |
| Browser | one `match std::env::consts::OS` returning argv | the **only** conditional; behind `BrowserLauncher`; tested as data |
| Build | brazen: no build script, no C, no codegen | the only vendored C/asm is `aws-lc-sys`'s, compiled+statically linked — no system lib, no `pkg-config` to discover |

**SIGPIPE — one mechanism per OS** (§5.8): Unix `SIG_DFL`+die-by-signal; Windows `BrokenPipe`→mapped exit. Never both.

**Proxy — the env vars are the whole interface, no `--proxy` flag (bl-44a2).** The
transport delegates to ureq's default, and that default is *not* "ignore proxies":
`ureq::Agent::config_builder()` starts from `Config::default()`, which sets
`proxy: Proxy::try_from_env()` — so `HttpTransport::new()` (which overrides only
`http_status_as_error` and, under the `native-certs` feature, the trust roots)
inherits full env-driven proxy handling for free. Corporate-proxy users work out of
the box; there is no flag to add because the ecosystem's existing explicit signal —
the environment — *is* the interface (severability: the behavior lives in the
capability, not the core; there is no brazen config to remove).

- **Env vars honored** (case-insensitive names, first-set wins in this order):
  `ALL_PROXY`/`all_proxy`, `HTTPS_PROXY`/`https_proxy`, `HTTP_PROXY`/`http_proxy`,
  plus `NO_PROXY`/`no_proxy` (comma-separated; exact host, `*.suffix`, `.suffix`, and
  `*` match-all; case-insensitive). Note ureq selects one proxy from the environment
  by that priority, not per-request-scheme — an `HTTP_PROXY` alone therefore also
  routes brazen's `https://` provider calls.
- **Schemes.** `http://` and `https://` **CONNECT** proxies work on the default build
  (the `https://` proxy scheme needs a TLS provider, which the always-on `rustls`
  supplies). **SOCKS** (`socks4://`, `socks4a://`, `socks5://`, `socks5h://`) needs
  ureq's `socks-proxy` feature, which brazen exposes **OFF by default** as the
  `socks-proxy` cargo feature (`cargo install brazen --features socks-proxy`),
  mirroring the `native-certs` opt-in (§12): pure-additive, no runtime surface. Left
  off, a SOCKS `ALL_PROXY` is silently ignored (ureq logs a `warn!` and connects
  directly) rather than fatal — enable the feature to honor it.
- **Error path (bl-770f).** A proxy-connect failure surfaces as a `Transport` error
  → exit 69 through the same `error_chain` walk as any connect/TLS failure. When a
  CONNECT proxy *responds* but rejects (e.g. `407`) or stalls, ureq's message names
  it explicitly — `"CONNECT proxy failed: proxy server responded 407/…"` — and that
  text is carried verbatim into the `HTTP transport: …` error. A bare TCP refusal
  while *dialing* the proxy is ureq's generic `"io: Connection refused …"`, the same
  as any unreachable host (ureq does not interpolate the proxy authority there); this
  is an accepted upstream limitation, not a brazen regression.

**Dependency surface — audited pre-ship (one-way-door, bl-2936).** `cargo machete`
finds no unused deps; the shipped `bz` binary carries no duplicated crate version
(the `getrandom` 0.2/0.4 split is dev-only, via `tempfile`). Feature sets are
already minimal: `serde`/`serde_json`/`toml` on defaults (no
`arbitrary_precision`/`raw_value`, no `preserve_order`); `ureq` is
`default-features = false, features = ["rustls"]` (bundles `webpki-roots` so a
static binary verifies certs with no system trust store; two OFF-by-default cargo
features forward to ureq for enterprise networking — `native-certs` adds
`ureq/platform-verifier` for OS trust roots (§12), `socks-proxy` adds
`ureq/socks-proxy` for SOCKS proxies (§10 Proxy); neither touches the default
dependency surface); `sha2` is `default-features = false` —
PKCE needs only the no_std `Sha256::digest`. `base64` stays a direct dep but costs
no extra crate (`ureq` pulls it transitively) and is confined to the one
`URL_SAFE_NO_PAD` engine. The `sha2` cluster — 7 RustCrypto crates for one 32-byte
hash — was weighed against hand-rolling SHA256 and against borrowing the TLS crypto
provider's (already linked): **kept**, because owning a crypto primitive, or moving PKCE
derivation off the pure golden-tested path into the shim, is the worse trade.

So the table's "no C" is shorthand to read precisely: brazen's *own* code has no
build script, no C, no codegen, and the graph pulls **no system C library** (no
OpenSSL, no `pkg-config`) — that is what keeps musl/cross clean. The one piece of
C/assembly in the graph is `aws-lc-sys`'s (under `aws-lc-rs`, rustls's crypto
provider), which its build script compiles and **statically vendors**; a target C
compiler is the only build-time need. No CMake, NASM or bindgen on the seven matrix
targets: `aws-lc-sys` ships pregenerated bindings for each and builds with the `cc`
crate, and rustls turns on its prebuilt-NASM objects for x86_64 Windows. Two edges,
stated rather than hidden: `aarch64-pc-windows-msvc` needs `clang-cl` (the Visual
Studio Clang component), and `aws-lc-sys`'s build script will link an AWS-LC it
finds ALREADY INSTALLED on the build machine (via `OPENSSL_DIR` or `pkg-config`)
instead of its vendored copy — `AWS_LC_SYS_USE_SYSTEM=0` forbids that.

**Key exchange (owner ruling 2026-12-03).** The provider was `ring` until then, and
`aws-lc-sys` was kept out of the graph on purpose, because it is a much larger C
build than `ring`'s. That ruling is reversed, for one reason: `ring` has no
post-quantum key exchange in any version (X25519, P-256, P-384 only), and a
recorded classical handshake can be decrypted later by whoever holds a quantum
computer — brazen's traffic is prompts, code and API credentials. `aws-lc-rs` has
the hybrid group X25519MLKEM768 (X25519 + ML-KEM-768: broken only if BOTH are), and
rustls' `prefer-post-quantum` feature puts it first in the default offer, with
X25519/P-256/P-384 behind it so a peer without ML-KEM still negotiates. The larger
C build is the accepted price; `openssl-sys`/`native-tls` stay out. `ring` is gone
from the graph entirely — there is no second TLS provider. The provider is handed
to ureq explicitly (`src/native/transport.rs`, `tls_config`) and is never installed
as, nor read from, rustls' process default: a host embedding the lib (`native-host`)
keeps its own provider choice. Proven by `src/native/transport/kx_tests.rs`
(handshakes against loopback servers accepting only X25519MLKEM768, only X25519,
and only a group never offered) and pinned on the shipped binary by
`tests/fixtures/transport/builtin_clienthello.txt`, whose group list leads with
4588. Certificates and signatures are still classical: no post-quantum WebPKI
exists to move to.

**One crate, lib + bin (the balls→bl pattern):** brazen is a **single published crate**, so `cargo install brazen` builds the `bz` command — exactly how the `balls` crate ships `bl`. The pure pipeline + canonical types + the traits (`Protocol`, `Auth`, `Transport`, `CredStore`, `ModelCache`, `Clock`, `BrowserLauncher`, `CodeReceiver`) are the **library** (`[lib] name = "brazen"`, `src/lib.rs`). The **`bz` bin** (`[[bin]] name = "bz"`, `src/main.rs`) plus `src/native/` are the impure shim: they own the native impls (`HttpTransport` — the lone `ureq` user, XDG `CredStore`, XDG-cache `ModelCache`, `SystemClock`, `SystemBrowserLauncher`, the loopback `CodeReceiver`, the OS browser spawn) and are the only code allowed `ureq`/`libc`.

This used to be **two crates** (`brazen` lib + a separate `bz` bin crate), so the network-free invariant was the crate graph's — a lib module writing `use ureq` would not compile, because `ureq`/`libc` were not in the lib crate's deps (bl-c420). A single publishable crate that installs `bz` cannot keep that split (the bin must live in the `brazen` crate, so `ureq`/`libc` become crate-wide deps), so the invariant is re-established **as an executable test**: `tests/purity.rs` walks every library source file (everything under `src/` except `main.rs` and `native/`) and fails if it imports `ureq`/`libc`/`std::net` — a would-be impurity turns the build red there instead of at link time (bl-c1e2). The lib still reaches 100% coverage on a single runner: the hard-to-test native code is concentrated in `src/native/` + the bin and is coverage-excluded by path (§9.5).

---

## 11. Module Layout (respecting 300-line files)

The 300-line/code-file rule (`*.md`/`*.toml` exempt) is a forcing function toward narrow, deeply-tested modules. Each file below is comfortably under 300 lines.

```
lib (brazen) — src/
  lib.rs              crate attrs + the narrow public `pub use` surface + the
                      `#[cfg(test)]` internal prelude; modules are private (§9.8)
  run/
    mod.rs            the run() byte adapter: pre-sink (flags → config fold → input → sink), then dispatch the `--raw` halves through `drive`
    discovery.rs      the self-describing stdout short-circuits: the one HELP screen, VERSION_LINE, emit (write+flush), --dump-config (§5.5)
    generate.rs       the typed core: pub `generate(CanonicalRequest, ResolvedConfig, &Host) -> impl Iterator<Event>` (cache lookup → encode → shared request tail)
    drive.rs          the request/response drive seam (§5.4, §13.14): the two request halves × two response halves of the directional `--raw` split meet here
    request.rs        the shared encoded/raw generation tail: append row query, stamp headers/timeouts/auth, send once (§4.4; config §4.3.1)
    raw.rs            send_raw — the `--raw` verbatim REQUEST path + byte-out RESPONSE passthrough (never decodes); exit seeded from the status (§5.4)
    events/
      mod.rs          response → lazy Iterator<Event>: errors carry the exit, frame→decode; whole_body / decode_full(non-stream) fold
      stream.rs       StreamEvents — the streaming 2xx pull iterator (one transport chunk per step)
    count/
      mod.rs          `--count-tokens` (+ CountIo): read the request like the data plane, resolve, ONE count round-trip, emit input_tokens (§5.10.1)
      fetch.rs        fetch_count — the count round-trip (select_model READ-only, fill/preamble/strip, Protocol::count_tokens body)
    masq/
      mod.rs          the masquerade shell (ingress §5, §7–§11): the per-request decode_request → generate → encode_response bridge both front doors share
      listen.rs       `bz --serve` — the thread-per-connection accept loop over the injected Bind/Listener seams (ingress §7, §8)
      http.rs         hand-rolled minimal HTTP/1.1: request line + headers + Content-Length body in; Content-Length aggregate or chunked SSE out (ingress §7)
      filter.rs       `bz --in DIALECT` — the one-shot ingress filter: one dialect request on stdin, the dialect response on stdout (ingress §11)
    models/
      mod.rs          the `--list-models` control op (+ ListIo): flag parse → resolve → print; the cache's WHOLESALE writer
      fetch.rs        fetch_models — the ONE models-list GET (models_req: ModelsShape defaults overlaid by [provider.models])
  cli/
    mod.rs            Args (injected argv+env+tty), Flags, Route/route — the parsed shapes of the flag layer
    parse.rs          parse_args: argv → Flags (options-before-prompt, `--`, usage errors → 64)
  canonical/
    request.rs        CanonicalRequest (model: empty==absent), Message, Content, Tool, ToolChoice, ImageSource, DocumentSource, Role
    request_de.rs     custom serde for Content (bare-string ⇄ {"type":…}; the *_tool_result suffix intercept) — CR-4
    request_de_tool.rs  custom serde for Tool (keyed on the presence of "type": Custom ⇄ Provider)
    event.rs          Event, ContentKind, Delta, Usage, FinishReason — TYPE DEFS only (Event/Usage keep derived serde)
    event_serde.rs    the hand-rolled wire serde for ContentKind/Delta/FinishReason (external tagging + the dynamic
                      *_tool_result one-entry map), beside event.rs — mirroring the request.rs/request_de.rs split
    model.rs          Model + select_model (seed → wire id against the ordered list; "" → default)
    error.rs          CanonicalError, ErrorKind, ExitClass; retryable()/exit_code() (pure tables)
    retry_after.rs    parse_retry_after: a Retry-After header (int seconds OR IMF-fixdate) → Option<u32>, date vs the injected `now` (§3.3)
  pipeline/
    input.rs          open_input -> Box<dyn Read> (pipe == file); read_request (positional XOR stdin)
    parse.rs          parse() canonical-in
    sink.rs           Text / --thinking / NDJSON(--json) / --raw projections; the pump loop
    style.rs          Style::resolve(stdout_tty, env) — the pretty-skin activation predicate + every SGR/glyph (§5.3)
    pretty.rs         PrettySink — additive skin over TextSink: stdout byte-identical, human chrome on stderr (§5.3)
  config/
    mod.rs            the schema home: re-exports; doc of the one fold
    partial/
      mod.rs          PartialConfig + OutMode; the Option::or fold step
      row.rs          PartialProvider — the sparse provider row + its per-field or
      ingress.rs      the sparse [ingress] table (ingress §6): the masquerade's one new config surface, a top-level sibling of [[provider]], deny_unknown_fields
    partial_de.rs     custom Deserialize: the [[provider]] array-of-tables ⇄ row-list seam (§2.2)
    resolve/
      mod.rs          into_resolved: validate, route the row, substitute the alias
      row.rs          complete() — sparse row → Provider (+ the body_defaults gen-scalar take-offs)
      ingress.rs      lift the merged [ingress] table into IngressConfig for the --serve/--in paths (ingress §6, §7); runs only when a masquerade path asks
    resolved.rs       ResolvedConfig + fill_absent + lead_with_preamble + strip_unsupported
    load.rs           parse_config / read_config_file / embedded defaults.toml
    env.rs            EnvSnapshot (injected env; the lib never reads std::env), partial_from_env, config_path
    dump.rs           --dump-config: serialize the merged-without-defaults PartialConfig to TOML; redact
    errors.rs         ConfigError set (78): NoProvider / UnknownProvider / IncompleteProvider / BadValue
    provider.rs       Provider DATA record, ProtocolId/AuthId/HeaderSpec enums
  protocol/
    mod.rs            trait Protocol, ProviderCtx, WireRequest; re-exports Framing/Frame/DecodeState
    frame.rs          Frame, Framing, DecodeState, OpenBlock, Decoder seams
    sse.rs            shared SseDecoder + NdjsonDecoder + IdentityDecoder
    json.rs           leaf JSON accessors shared by every decode/encode (protocol-dedup D1)
    synth.rs          synthesized-stream mechanics for the structure-less decoders (D2)
    anthropic/        mod.rs + encode/{mod,blocks,cache,count}.rs + decode/{mod,blocks,errors}.rs   (cache = auto cache_control §2.10; count = count_tokens body)
    openai/           mod.rs + encode/{mod,messages}.rs + decode/{mod,blocks,errors}.rs   (openai-chat; errors = mid-stream 2xx {"error":…}, CR-10)
    openai_responses/ mod.rs + encode.rs + decode/{mod,full,terminal}.rs          (ChatGPT/Codex)
    google_genai/     mod.rs + encode/{mod,contents,count}.rs + decode/{mod,blocks,errors}.rs   (count = countTokens body)
    google_cloudcode/ mod.rs + envelope.rs: the google_genai body/chunk fold in the `{model, request}` / `{response}` envelope of the Cloud Code (Antigravity) backend — providers §4.10, auth §11
    ollama_chat/      mod.rs + encode/{mod,messages}.rs + decode/{mod,blocks,errors}.rs
    claude_code/      mod.rs + encode.rs + decode.rs   (subprocess pass-through; decode delegates
                      stream_event payloads to the anthropic decoder — claude-code.md §5)
  ingress/            the input-edge mirror of the egress protocol adapters (ingress.md §2): a CLIENT dialect
                      request → CanonicalRequest, and canonical events → the dialect response; the masquerade
                      shell (run/masq) drives it, never sniffs (the IngressId is a total match)
    mod.rs            the closed IngressId dialect enum + IngressError + decode_request/encode_response dispatch
    state.rs          IngressState — the encode-side state threaded across events (the mirror of DecodeState)
    reinject.rs       the decode-side replay-stash join: prior assistant turns recall their stashed opaque payloads (ingress §5)
    openai_chat/      mod.rs + decode.rs + encode.rs + chunks.rs + messages.rs             (OpenAI chat/completions dialect, wave 1)
    anthropic_messages/  mod.rs + decode.rs + encode.rs + acc.rs + frames.rs + messages.rs (Anthropic messages dialect, wave 2)
  auth/
    mod.rs            trait Auth; StaticSecretAuth (ApiKey+Bearer), OAuth2Auth, NoAuth
    oauth_row.rs      the OAuth auth-row as DATA: OAuthConfig + RedirectSpec + DeviceSpec/DeviceStyle (§7.1, §10)
    oauth.rs          OAuth2 apply
    wire.rs           pure OAuth wire builders (authorize url PKCE-S256, token exchange)
    refresh.rs        silent refresh — the only stateful thing in a normal run (uses clock+transport)
    flows.rs          the loopback `bz --login` flow + the AuthCode exchange both code-answering flows end in
    device.rs         the headless `bz --login` flows: RFC 8628 and the codex variant, over one poll driver (auth §7.3, §10.8)
    login.rs          `bz --login` — the quarantined control plane (LoginIo, Pacer, BrowserLauncher, CodeReceiver)
    jwt.rs            minimal UNVERIFIED JWT payload reads; urlencode.rs  form-urlencoded codec
  registry.rs         Registry::builtin() — protocol()/auth() total match on the closed key-enums
  transport.rs        trait Transport, TransportResponse, Timeouts, Bytes
  store/
    mod.rs            trait CredStore, Cred, Secret; trait ModelCache; trait Clock; trait ReplayStash
    ambient.rs        ambient discovery as data: AmbientSpec/AmbientFormat + the pure parse_ambient (auth §5.5)
    replay.rs         the fail-open ReplayStash (ingress §5): opaque reasoning-replay payloads a masquerade client's dialect cannot carry, parked by key
  os/
    browser.rs        browser_argv(os) -> argv  (the one cfg/OS-match)
  testing/            in-lib test doubles (`#[cfg(test)]`): clock.rs / store.rs / cache.rs / transport.rs / login.rs / listen.rs (the Bind/Listener MemConn double for --serve)
  tests/              the relocated in-crate unit/integration suite (`#[cfg(test)] mod tests`,
                      §9.8): one module per test aspect (a thick suite splits along its aspect
                      seams — request-shape vs content, happy vs error) + the shared `*_support` harness
data/
  defaults.toml       built-in provider table (include_str!) — config, exempt from the cap
bz bin — same crate, the impure shim (deps: ureq + libc; coverage-excluded) — src/
  main.rs             restore_sigpipe/isatty + wire the native seams + route the per-mode seams on the control flag (§5.10.1), else run
  native.rs (+native/{creds,rng,cache,cache_tests,listen,exec}.rs, tests/{mod,ambient}.rs)  SystemClock, XdgCredStore, XdgModelCache, the --serve TcpListener Bind seam, browser/loopback, OS RNG; exec = the subprocess transport kind (claude-code.md §3)
  native/transport.rs (+transport/{idle,tests}.rs)  HttpTransport — the lone `ureq` user, behind the lib's Transport seam; idle = the inter-chunk stall bound
tests/                binary-driven black-box tests (sim/live conformance, smoke, the public-API
                      `ambient`); the executable invariants `purity.rs` (network-free) +
                      `interface_parity.rs` (lib↔CLI surface, §9.8); fixtures/ golden captures
```

A provider's `decode` that grows past 300 lines splits into `encode.rs`/`decode.rs`; the row in `provider.rs` is unaffected — severability holds (delete a provider = delete its module + its data row).

---

## 12. Deliberate tradeoffs (owned)

- **Blocking transport → one request per process**, no in-process fan-out (caller spawns N `bz`). Async would be a real refactor *behind* `Transport`, not a config change.
- **Process-per-call pays a fixed, un-amortized cost every invocation — and that is the right default.** Each `bz` run pays a process spawn, a fresh `ureq::Agent` and its first-connection TLS handshake (tens to low-hundreds of ms), a re-parse of the embedded `data/defaults.toml`, one config-file read, and (on the generation path) one per-provider model-cache file read — none of it carried between calls, because a subprocess consumer has nowhere to keep a connection pool, so HTTP keep-alive is *structurally* unavailable across calls. Against a multi-second generation this is noise (sub-percent of an agent turn); it only bites at high call frequency with short completions (many sub-100 ms round-trips back to back). The doctrine holds regardless: **the harness owns process lifecycle** — N concurrent requests is N processes it spawns and reaps (§2), never in-process fan-out. The sanctioned path to cheaper mechanics is **not** a daemon or a long-running `serve` mode — that door is deliberately shut: it would re-home process lifecycle inside `bz` and grow exactly the stateful, connection-owning surface §2 forbids. It is **a different compile target that links this crate as a library** (owner-ruled 2026-07-08): the lone `ureq::Agent` (connection pool and all) lives on `HttpTransport` (`src/native/transport.rs`), constructed once in `HttpTransport::new`, so an embedder that holds one `HttpTransport` across `generate` calls (§4.4, §9.8) gets connection reuse, the parsed config, and the warm model cache in-process — for free, with no new mechanism in the binary. The byte CLI stays single-shot and pure; the library is the only place call-mechanics improvement is sanctioned to happen (README "Embedding").
- **Canonical model is a lowest-meaningful-superset.** Provider-unique features ride `extra` in / `provider_detail`+`Raw` out, or require `--raw` (losing normalization). `--raw` is the one place "single representation" is knowingly bent.
- **Multi-turn / tool-loop / retry / backoff are the caller's job.** brazen exposes `retryable` but never acts on it.
- **Credentials are the sole stateful wart**; no secrets-backend abstraction (point env/config at an injected value).
- **No concurrent-refresh lock** — two `bz` processes could each refresh and double-`put`; last-write-wins on atomic temp-file rename is acceptable because either refreshed token is valid. A lock would be mechanism for a non-problem.
- **TLS trust roots are bundled `webpki-roots` by default — the OS store is an OFF-by-default `native-certs` feature (owner ruling bl-770f, "secure defaults").** The default build compiles the Mozilla root set *into the binary* (via `rustls` + `webpki-roots`), so a static single binary verifies public-CA certificates with **no system trust store** — the portability win (§10), and the safe default: the trust anchor set is fixed and audited, not whatever a host happens to carry. **The owned limitation:** a corporate/enterprise root, or a TLS-inspecting proxy's MITM root, lives in the OS store and is therefore **not trusted** — such a connection fails the handshake. The failure is now *diagnosable*, not silent: the `Transport` error carries the folded cause (e.g. `HTTP transport: io: invalid peer certificate: UnknownIssuer`), distinct from a host-down `... failed to lookup address information` (bl-770f, §8). The escape hatch is a **build property, not runtime config** — an enterprise builds `cargo install brazen --features native-certs`, which swaps in ureq's platform-verifier (OS-native cert verification via `rustls-platform-verifier`, trusting the OS store). Kept OFF by default so the shipped binary's trust set never silently widens to a host's; kept feature-gated (no runtime flag) because it is a deployment fact, not a per-request one, and the extra dependency + platform code stays out of the default graph. All of it lives in `src/native/transport.rs` (the coverage-excluded shim); the pure lib and `tests/purity.rs` are untouched.

---

## 13. Resolved Decisions

The open questions are closed (owner-decided); recorded here for provenance.

1. **Per-row request-body defaults — sane defaults carried as provider-row data (`body_defaults`).** A row pins request-body fields it always needs in one `body_defaults` map (config §4.1), the lowest-precedence operand of the fold. A provider that *requires* `max_tokens` sets `body_defaults = { max_tokens = 4096 }` (anthropic), so the chain is **request value, else flag > env > config > row default** (the request is clean data; `getConfigValue` fills it only when the request omits it, §6.1). A param the API does not require, and the row does not pin, stays `None`/absent. No error path and no hard-coded constant — the defaults are tunable data (§3.1, §4.2, §6.1). This generalizes the former scalar `default_max_tokens` into one map so a row can also pin non-gen body knobs (`store`, `stream`) the canonical model does not field (config §4.1, auth §10.5).
2. **`--dump-config` redaction — inert sentinel.** Secrets dump as `"<redacted>"`, never a real key and never a `${VAR}` reference. No env-expansion mechanism is added; secrets live in the credential store or env, not in config (§6.2).
3. **OAuth — operator-configured, with ONE shipped row.** OAuth `client_id`/scope/endpoints are operator-supplied data on the auth row; the core compiles in no vendor login policy and never branches on a vendor, which is what this item is about and it is unchanged. What changed (operator ruling 2026-08-16, superseding "no built-in OAuth row ships for v0.1"): the table ships **one** `auth = "oauth2"` row, `openai-chatgpt` (auth §10.5), because a binary whose only reachable sign-in is hand-authoring an api key into a config file has no browser login at all — the capability existed and nothing on a default install could reach it. It is still pure data, still severable (delete the row, delete the capability), and still last-and-prefix-less so it moves no routing. **Anthropic subscription OAuth remains unshipped** — that vendor blocks third-party use of its OAuth tokens, which was always this item's actual reason (§4.2, §7, auth §10.5).
4. **Windows secret-at-rest — documented limitation.** `0600` on Unix; the user-profile ACL on Windows, no DPAPI — accepted for v0.1 to keep the no-C-deps, single-binary portability story (§6.4, §10).
5. **`bz login` — a quarantined control operation, kept out of the data plane; not a sibling binary (§7.2).** ~~A `bz` subcommand/verb~~ — **superseded by §13.13**: it is the `--login` control-short-circuit flag (`bz --login --provider <id> [--browser]`), not an `argv[0]` verb. The quarantine stands (the one interactive surface, never entered by `run`); only its *spelling* changed from verb to flag (§5.10.1).
6. **Default output projection — `--text`.** `bz "what is 2+2"` → `4` with no flags; `--thinking` adds reasoning, `--json` is the full NDJSON event stream, `--raw` is passthrough. Human ergonomics is the default; harnesses opt into structure with `--json` (§5.1, §5.3).
7. **Bare prompt — the operand tail (through-EOF), positional argv sugar.** `bz <words…>` constructs a one-user-message `CanonicalRequest` from the **operand tail**: option parsing stops at the first non-option argument and **everything through EOF is the prompt** (operands joined by one space), so multi-word prompts need no quoting and any `-`/`--` after the prompt starts is inert text. The brick wall: **options must precede the prompt** (POSIX Guideline 9) — `bz --json "q"` selects JSON, `bz "q" --json` sends the prompt `"q --json"`; a leading-dash prompt uses `--`. A present positional **wins and stdin is not read** (the POSIX filter idiom — an unread pipe breaks upstream via `SIGPIPE`, like `head`), so there is no two-inputs error and no tty probe on that path; the positional is the explicit signal. It is a *constructor*, not a second request type. (Owner-decided "clear skies / brick walls", 2026-06: through-EOF + no post-prompt options **supersedes** the prior single-positional rule that errored on a second operand and "never a silent join", and the older "both → exit 64" draft. §2, §5.5, §5.10.1.)
8. **The pipe is clean request data, not a config layer.** A field the request sets is used as-is; a field it omits is supplied by `getConfigValue` = **flag → env → config file → app/row default** (`--config` only sets *which* file; a direct flag still beats that file). Per field the order is **request > flag > env > config > default**, expressed as two mechanisms (the request, then config-fills-the-rest) — an invoker never learns a body-vs-flag precedence protocol. Supersedes the earlier "body is a fold operand" draft (§4.3, §4.4, §6.1, §6.3).
9. **Event-schema version — `MessageStart.v` (currently `1`).** The single handshake harnesses pin to; a backward-incompatible `Event` change bumps it. First field of the first event on every non-`--raw`/non-error stream (§3.2). **What is additive WITHIN a `v`:** the vocabulary only grows — a consumer MUST ignore an unknown event `type`/content `kind`/`delta` and unknown object fields, so adding a new event/kind/delta/field does **not** bump `v`; only a removal, rename, or semantic change does. The types enforce this (`#[non_exhaustive]` + an `Other` catch-all on every open enum, §3.2). The error event carries no `v` (an error-first stream has no `MessageStart`), so the `CanonicalError`/`ErrorKind` wire schema cannot be version-gated — instead it is made forward-tolerant the same way: `ErrorKind` is `#[non_exhaustive]` and carries an `Other` catch-all, so it too grows *additively* (an unrecognized snake_case `kind` decodes to `Other`, never errors). The escape hatch must ship before the 0.1.0 freeze because a pinned binary cannot be made tolerant after the fact; only a removal/rename/semantic change is forbidden (§3.2, §3.3).
10. **System prompt — `req.system` and `Role::System` are distinct facts, both kept.** `req.system` = the leading config/flag/file-sourced prompt (the ergonomic path); `Role::System` = a positional in-band system message a transcript carries. Adapters project both deterministically — no dedup, no drift; not collapsed to one home (§3.1).
11. **Auth-private data rides `AuthCtx`, a second projection — not `ProviderCtx`.** `Auth::apply` needs the credential-store key and (for OAuth) the auth-row endpoints; `ProviderCtx` withholds both because it is *also* handed to `Protocol::encode`. A dedicated `AuthCtx { store_key, inline_key, oauth }` reaches only `apply`, so a live credential is **type-level unreachable** from the protocol layer — making §6.5's "only `apply` touches credentials" an invariant the compiler enforces. `store_key` is an opaque `CredStore` key (never matched), `oauth` is `Some` iff `AuthId::OAuth2` (a resolve invariant, else 78), so all three `Auth` impls stay stateless `&'static` unit structs. Resolves the `ProviderCtx`-carries-no-name vs. `apply`-needs-the-store-key tension surfaced by the auth spec (§4.1, §6.5, §7).
12. **Exit-code granularity — KEEP coarse (4xx incl. 429 → 69); do NOT split.** The exit code encodes the *sysexits failure class* (where/what failed), not retry policy; `retryable` is an orthogonal computed query surfaced at full per-status granularity in `--json`/`provider_detail`. A split would either re-home the `retryable` fact in the exit table (the second-home §3.5/§8 forbid) or fan exit codes out per HTTP status (which `--json` already carries losslessly). Confirmed no shell consumer needs it: `bz` is single-shot and never retries, retry is the caller's job, and the repo's only consumer (`scripts/smoke.sh`) reads `$?` only to assert codes. If one ever does, the answer is an explicit opt-in flag, not a new code (§8).
13. **Control operations are flags, not verbs (one-way-door review, RESOLVED).** `bz login` / `bz list-models` move to the control-short-circuit flags `bz --login` / `bz --list-models` (login's provider via the existing `--provider`, not a positional). Pre-0.1.0 the shim dispatched on `argv[0]`, so `login`/`list-models` were verbs sharing the prompt's slot — `bz login` could never be the prompt `"login"`, and every future verb would permanently shrink the bare-prompt set (shipping `bz models` later silently breaks `bz "models"`). The fix dissolves the special-case `argv[0]` dispatch into the **existing** control-flag path (`--help`/`--version`/`--dump-config` are already exactly this — distinct modes, own output, no request body, expressed as flags), so the surface gains no new *category*, only two new flags. The bare-prompt namespace becomes total and **frozen — it can never shrink again** (the §5.10.1 rule: a leading bare word is always a prompt; control ops are always flags). The data plane is untouched; the shim still picks the per-mode seam wiring, keying on the flag instead of `argv[0]`. Supersedes decision §13.5 and model-discovery.md §2's "why a verb, not a flag" (§5.10.1, §5.10.4).
14. **`--raw` is directional (`--raw=in`/`--raw=out`, bare `--raw` = both); the split was pulled forward (owner ruling 2026-07-08, RESOLVED).** `--raw` skips both translators; its two halves — verbatim request in, verbatim response out — toggle independently. The split was originally deferred at 0.1.0 as the **one CLI change here that is not a one-way door**: bare `--raw` means "both" today and forever, so `--raw=in`/`--raw=out` is a pure, backward-compatible extension — no existing `--raw` invocation changes meaning. The owner reopened and shipped it ("sure, I can't think of a strong reason not to do this") for the compelling **normalized-in / raw-out** case: `bz`'s request ergonomics (positional prompt, config-merged model/system/params, the model cache, auth) with the **exact provider wire bytes** out — previously impossible (raw-out forced hand-writing the whole provider-native request on stdin), and the only encode-observability window since there is deliberately no `--debug` flag (§2). Implementation: the OUTPUT axis is `OutMode == Raw` (the `RawSink`, set by `--raw`/`--raw=both`/`--raw=out`), the INPUT axis is `raw_in` (send the stdin body verbatim, set explicitly by `--raw=in`/`--raw=out` and derived `= OutMode == Raw` for bare `--raw`); the two request halves (`send_encoded`/`send_raw`) and two response halves (canonical `pump` / `stream_raw`) meet at the `drive` seam, so the four combinations are two independent 2-way choices, not four pipelines. Backward-compat holds because bare-`--raw`'s input rawness *derives* from the final `OutMode`, so `--raw --json` stays normalized-json while `--raw=in --json` keeps its input rawness (§5.4, §5.10.2, §5.10.3).
15. **The three timeout knobs collapse to one — `--timeout` (one-way-door review, RESOLVED, owner ruling 2026-07-08).** The pre-0.1.0 surface had **three** per-request transport timeouts — `--timeout-connect` / `--timeout-response` / `--timeout-idle` (env `BRAZEN_TIMEOUT_*`, config `timeout_connect`/`timeout_response`/`timeout_idle`, defaults 30/120/300). They ship in released 0.0.1/0.0.2 (a breaking removal, recorded in CHANGELOG `[Unreleased]`). **Owner reasoning:** the three are *one fact* — "if it's not sending, it's not sending"; each separate knob is "a shackle of forward compatibility." They already collapse at the only *observable* layer — every one surfaces as `ErrorKind::Transport` → exit **69** (the split's sole residue is ureq's phase-named diagnostic string, which survives the collapse for free). So the surface is one `--timeout <s>` (env `BRAZEN_TIMEOUT`, config `timeout`, one default **120** in `data/defaults.toml` — tunable data, one line, §3.1). **Naming:** bare `--timeout` was chosen over `--timeout-silence`; the silence semantics are pinned in §5.10.3 (no progress for `s` seconds, per phase — connect / awaiting-headers / between-chunks) so the name cannot drift toward wall-clock. A **wall-clock total** timeout stays separately **rejected** (a footgun — it would truncate a long-but-live generation; the harness kills the child if a hard ceiling is ever wanted). **Mechanism:** the one resolved value fans onto ureq's `timeout_connect` + `timeout_recv_response` + the off-thread inter-chunk `IdleChunkReader` budget — the research's cheap option, no new mechanism, no watchdog. The fan-out lives in the pure `ResolvedConfig::timeouts()` query (which still yields the seam's `Timeouts { connect, response, idle }`, all three = the one value), so it is observable at the `WireRequest` seam and held at 100% coverage; `HttpTransport` and the OAuth-refresh inheritance are untouched. **Accepted behavior deltas** vs the old 30/120/300: (1) a silent connect black-hole now waits 120s instead of 30s before erroring; (2) one value serves both the connect and the inter-token timescales (a legitimate token gap between the old 120 and 300 would newly trip) — both owner-endorsed by "if it's not sending, it's not sending." OS fast-fails (NXDOMAIN, ECONNREFUSED) are unchanged (§5.10.3, config §4.3).

---

## 14. Roadmap of follow-on specs

This spec is the contract; the follow-on specs derive from it and must not contradict it (if one needs to, this spec changes first). They are named, not numbered — git is the log. The active work roadmap — these specs plus the ordered v0.1 implementation slice — is tracked in `bl`.

- **The OpenAI chat mapping** (`openai-chat-mapping.md`) — Canonical ⇄ OpenAI chat/completions.
- **The Anthropic messages mapping** (`anthropic-messages.md`) — Canonical ⇄ Anthropic messages.
- **The auth spec** (`auth.md`) — Auth, OAuth/SSO & the credential store.
- **The config spec** (`config.md`) — config schema, resolution & compiled config.
- **The SSE-decoder spec** (`sse-decoder.md`) — SSE / NDJSON decoder & `DecodeState`.
- **The providers spec** (`providers.md`) — provider rows: Mistral, OpenAI responses, Google generative-ai, Ollama.