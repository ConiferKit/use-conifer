# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This file is written for the person deciding whether to upgrade. An entry says
what changed in the software and what it means for a caller — not what a commit
touched. `scripts/check-changelog.mjs` enforces the structural rules and runs in
CI; the judgement about whether an entry is worth reading is the reviewer's.

## [Unreleased]

The gateway now commits slow answers before they exist, sends two new receipt
headers, and reports turns that stopped without finishing. Upgrade if you make
non-streaming calls that can run past about 285 seconds (failover walks,
compositions, `model: "auto"` on long turns), or if a partial answer must not
pass for a finished one.

### Added

- `receipt.pricingIdentity` (`pricing_identity` in Python) carries
  `x-conifer-pricing-identity`, a `sha256:<hex>` name for the rate card the
  cost itemization was computed under. The gateway sends it only beside
  `costComponentsNanoUsd`, so you can tell a provider-settled receipt from an
  estimate rebuilt against a local price table.
- `receipt.pinFallback` (`pin_fallback`) carries
  `x-conifer-receipt-pin-fallback`: why a router id (`auto`, `default`, a
  policy) served the default model instead of a routed pick (`timeout`,
  `unavailable`, `breaker_open` or `saturated`). `receipt.reason` still reads
  `as_requested` on such a turn, so this is the only way to see that routing
  was skipped. The value is kept as an opaque string because the gateway may
  add new ones.
- Completions expose the first choice's `finishReason`, `providerStopReason`
  and `providerStopDetails` (`finish_reason`, `provider_stop_reason`,
  `provider_stop_details` in Python), and a new `incompleteReason(completion)`
  (`completion.incomplete_reason`) returns a sentence whenever the turn did not
  finish. Only `stop` and `tool_calls` count as finished. `length`,
  `content_filter`, the gateway's new `pause_turn` and `incomplete`, a missing
  value and any value the SDK has never seen all return a reason.
  **Decision:** a non-success finish is flagged, not thrown, the same way an
  empty or `length` answer already is. The turn was charged, so its partial
  output and receipt belong to the caller. A `pause_turn` is continued by
  sending that output back, which a thrown error would make awkward. Neither
  client retries such a turn or moves down a client-side fallback chain on it,
  because the same request would be charged again. Check `incompleteReason`
  before using `textOf(answer)` as a final answer. The MCP tools
  `conifer_complete` and `conifer_compare` now return `incomplete_reason` too.
- `ConiferError.receipt` (`receipt` in Python) holds the settled receipt of an
  error that was charged, such as `output_budget_exhausted`. The gateway sends
  the execution receipt on an error only when it charged for it.

### Changed

- The vendored gateway contract is now version 2, without the gateway's
  private beta fields and model-management block. `STREAM_IDLE_MS` is now
  280,000 (it was 120,000) to match the gateway's stream idle cut. Streams also
  get a `: keep-alive` comment every 15 s, which yields no chunk and restarts
  the idle clock. A stream the gateway commits before the answer exists
  reports a late failure as an in-band error frame, which throws the same
  typed error a refusal would.
- A charged error is never retryable. `retryable` is `false` whenever
  `receipt` is set, including on a 5xx or a "retry shortly" 409, so neither
  the transport nor a client-side fallback chain re-sends it. In TypeScript,
  `ConiferRateLimitError.retryable` and `ConiferUnavailableError.retryable`
  are now typed `boolean` instead of the literal `true`.
- `Transport.request()` also returns `headers`, the headers to read the
  receipt from. Code that calls the transport directly and reads the receipt
  from `response.headers` gets an empty receipt on a committed response and
  should switch to `headers`.
- `emptyReason` now explains an empty `pause_turn`, `incomplete` or unknown
  finish with the same sentence as `incompleteReason`.

### Fixed

- Python `Conifer.stream()` let raw `urllib.error.URLError`, `TimeoutError` and
  `OSError` escape when the gateway was unreachable, the connection timed out,
  or the TLS certificate could not be verified. It now raises
  `ConiferConnectionError` or `ConiferTimeoutError`, with the same trust-store
  hint as `chat()`, so `except ConiferError` catches a stream failure as it
  does on the TypeScript client. A read that stalls mid-stream also raises
  `ConiferTimeoutError`. In Python, `chat()` now reports a connect or read
  timeout that `urllib` wraps in `URLError` as `ConiferTimeoutError` rather
  than `ConiferConnectionError`.

- Non-streaming calls still running at 285 s were misread. The gateway now
  answers them with a provisional `200` marked `x-conifer-keepalive:
  committed`, sends whitespace heartbeats, and then sends the real body with
  the real status and receipt headers appended as `conifer_receipt`. Both
  clients used to return such an answer with an empty receipt. An error sent
  this way came back as a successful completion with no choices. Now the
  status and receipt are read from `conifer_receipt`, and that member is
  removed from the data you get back. A charged error throws its proper class
  with its receipt and request id, and is not retried. When the connection
  drops partway through a committed body, which is how the gateway ends a
  failure it did not charge for, both clients raise a retryable
  `ConiferConnectionError` and retry it under the same idempotency key. The
  300 s headers timeout still holds, because the gateway commits 15 s before
  it, and the heartbeat body is not subject to it.

- TypeScript `ceilingFromPolicy` now refuses a Helicone quota that is not
  plain digits, as Python already did. `1.5;w=60;u=cents` used to become a
  1 cent ceiling, and `10abc` or `1e3` were read as 10 and 1. Python now
  refuses a signed or underscored quota too, so both accept the same quota
  syntax. One difference remains: TypeScript also refuses a quota whose
  converted ceiling exceeds `Number.MAX_SAFE_INTEGER` (about 900,000,000
  cents), which Python accepts. A quota too long for Python's `int()` digit
  limit is now refused as a portability error rather than a bare `ValueError`.
- Both clients refuse a negative `maxCostNanoUsd` / `max_cost_nano_usd`
  instead of sending it. TypeScript also refuses a ceiling above
  `Number.MAX_SAFE_INTEGER`, which used to go out as `1e+21` or as a rounded
  amount rather than the exact one.

## [0.2.1] - 2026-09-04

### Security

- Automatic `OPENAI_BASE_URL` selection now requires HTTPS and the exact
  `conifer.build` domain or one of its subdomains in both clients. Lookalike
  domains such as `notconifer.build` can no longer receive a Conifer key
  through this fallback. Explicit base URL overrides still support local gateways.

### Fixed

- Both clients expose declared minimum output budgets and output-limit support
  on catalog models. Cheapest-model selection skips seats that explicitly
  cannot honor output limits, avoiding a predictable gateway refusal.
- TypeScript requests now honor cancellation before sending and throughout
  JSON response reads, including error bodies. Cancellation cannot return a
  completion or send a retry or fallback request.
- TypeScript streams stop yielding buffered chunks after cancellation and
  reject promptly if aborted before iteration begins, even with a silent body.
- Python now advances an opted-in fallback chain after a capability refusal,
  matching TypeScript when the primary model cannot handle images or tools.
- Python caps `Retry-After` waits at the configured timeout and handles
  negative hints without raising a sleep error.
- Both clients stop streaming at `[DONE]` without waiting for the connection
  to close, and ignore non-object JSON payloads instead of crashing. Python
  also joins multiline events so their content and usage are preserved.

## [0.2.0] - 2026-09-03

The learned router is live on the gateway. `model: "auto"` now routes for
every key, and this release adds the call that returns the decision alone.

### Changed

- The source is reorganised, one module per concern (`chat`, `catalog`,
  `embeddings`, `jobs`, `keys`, `route`, `stream`, `transport` in TypeScript;
  `chat`, `catalog`, `embeddings`, `jobs`, `transport` in Python) with short
  doc comments in place of the previous narrative ones. Nothing a caller
  imports has moved: `conifer-sdk` and `conifer_sdk` export the same names
  as 0.1.2, and `conifer_sdk.client` still re-exports the helpers it used to
  define. No behavior changed; the 0.1.2 test suites pass unmodified.

### Added

- `route()` (TS) / `route()` (Python), over the gateway's new `POST /v1/route`:
  the learned router's pick for a query WITHOUT the completion. Free. Returns a
  model id you can call, up to three fallbacks in the router's order, the
  policy, and the router artifact version. It never returns scores. For a
  caller with its own completion path (a Slack bot on a vendor SDK); a caller
  that wants route-and-complete in one call sends `model: "auto"` (or
  `balanced` / `best`) to `chat()` and reads `receipt.effectiveModel`, which
  already worked and is now backed by the learned router when the gateway has
  one configured. The router's other two names, `cost-effective` and `fast`,
  are muted on the gateway until their value floor is measured (unlisted;
  `chat()` serves the default model `as_requested`, `route()` is a 400; never
  a quiet substitute). A gateway with no router answers `route()` with a 503.

- `serverFallbackModels` (TS) / `server_fallback_models` (Python): models the
  GATEWAY falls back to, in order, when the requested model's upstream call
  fails. Sent as `x-conifer-fallback-models`.

  This is the one to reach for in production, and it is a different thing from
  the existing `fallbackModels`. That one is a CLIENT chain — a second HTTP
  request, decided here, only after a retryable refusal reaches you; it cannot
  help a stream, and each member is separately billed. The new field is ONE
  request: the gateway holds money once for the whole chain, dispatches the
  members in your order, settles once against whichever served, and refunds in
  full if none did. Because the gateway sees the provider's own failure it can
  advance on classes a client never gets to judge — including the 4xx a
  mis-configured model surface returns, which is the failure this exists for.

  Every member is admitted by the gateway like a primary before anything is
  spent, and an unknown model is refused BY NAME rather than silently skipped:
  a fallback you believe is armed and is not is worse than an error. The SDK
  mirrors the gateway's own rules rather than inventing stricter ones —
  duplicates and the model you already requested are dropped, at most three
  members survive, and a member that cannot ride the header at all (blank, or
  carrying a comma or a non-ASCII byte) throws at the call site. When nothing
  survives, no header is sent.

  A served fallback is disclosed, never silent: the receipt's `effectiveModel`
  names the member that answered and `reason` reads `provider_failover` (the
  gateway reuses that reason code rather than minting a new one). On a STREAMED
  turn the handshake headers are written before the failover resolves, so
  `reason` reads `as_requested` there while `effectiveModel` is still correct —
  read the model, not the reason, to detect a substitution.

  Requires a gateway carrying `x-conifer-fallback-models` (ConiferKit/typhoon#356).

### Changed

- The migration shims now map fallback intent onto the gateway chain, which is
  what those features always meant on the platform you are leaving:
  - OpenRouter's `route: "fallback"` **converts** instead of throwing (it asked
    the proxy to fail over, and the gateway now does), taking `models` as the
    server chain. Without `route`, `models` keeps its old client-chain meaning.
  - Helicone's `Helicone-Fallbacks` maps to the server chain rather than the
    client one — Helicone walked it in the proxy, on one request, and mapping it
    client-side silently turned that into several billed requests.

### Fixed

- A streamed turn that the gateway fails AFTER the 200 head — sent as a
  `data: {"error": …}` frame — now throws the same typed error a refused
  request would (`ConiferUpstreamError`, `ConiferRateLimitError`, …, with
  `status: 200` and the request id). It used to be yielded as an ordinary
  chunk, so the loop ended normally and the text was silently cut short.
  The Python client raises identically.
- Aborting a stream now works after the first byte (TypeScript): the caller's
  `signal` stays wired to the connection until the body is done, an early
  `break` (or a throw) cancels the body so the gateway stops generating and
  billing what nobody is reading, and a stream that goes silent for 120 s
  (the gateway's own `stream_idle`) is cut with a `ConiferTimeoutError`
  instead of being waited on forever. Previously abort and timeout stopped
  applying the moment the response head arrived. The idle clock is unref'd:
  a stream that is awaited but never iterated does not keep a Node process
  alive. The Python client has no abort or idle clock (`urllib` has no signal
  to wire).
- An abort during the connection-error backoff now stops the request with a
  `ConiferTimeoutError`, as an abort during a `Retry-After` wait does. It used
  to fire the next attempt immediately.
- `stream.receipt()` resolves immediately — it is read from the response
  head — so it can be awaited before or without iterating. It used to resolve
  only once the loop ran to the end.
- SSE frames delimited with CRLF are parsed; multi-line `data:` fields are
  joined with a newline as the spec says (they were concatenated, and a CRLF
  stream accumulated to the end and then failed to parse, silently).
- `ConiferPaymentError.requiredNanoUsd` / `balanceNanoUsd` (and the Python
  `required_nano_usd` / `balance_nano_usd`) are read from the gateway's
  structured `balance_nanodollars` field and the anchored wording
  "needs up to N nanodollars". They were "the first two integers in the
  message", which on a delegated key's 402 — whose message opens with the
  billed account id — read the digits of the account id as the amount.
- A `Retry-After` wait is capped at the request timeout and ends the moment
  the caller aborts. A CDN's `Retry-After: 3600` used to park the call for an
  hour with no way out.

## [0.1.2] - 2026-08-29

### Added

- `ConiferCapabilityError` (TS and Python), a `ConiferBadRequestError` subclass
  raised when the gateway refuses a request the MODEL cannot serve: image
  content on a model without the `vision` cap, tools on a no-tool model, or an
  over-`max_tools` array. It carries the new `param` field (`messages`,
  `tools`, `tool_choice`) and `modelSwitchable = true` — the one 400 a
  different model can fix. Nothing is billed for the refusal.
- `error.param` is now read from the gateway envelope and exposed on every
  error class (`param` in TS, `.param` in Python).

### Changed

- The `chat()` client-side fallback chain (TS) now advances on a
  `ConiferCapabilityError` in addition to retryable failures: a chain like
  `{model: "deepseek-v4-flash", fallbackModels: ["glm-5.3-flash"],
  allowClientFallback: true}` absorbs an image turn the primary cannot take,
  so the end user never sees the error. All other 4xx still throw immediately.

## [0.1.1] - 2026-08-28

### Added

- `VERSION`, exported from the package root, so a bug report can name exactly
  what ran: `import { VERSION } from "conifer-sdk"`. Python already had
  `conifer_sdk.__version__`; both are now pinned to the manifests by tests in
  both suites, so a release cannot ship a client that misreports itself.
- `CHANGELOG.md` now ships inside the package, so `npm i` and the registry page
  carry the history rather than only the repository.
- The TypeScript sources ship alongside the build, so stack traces and
  step-debugging resolve into real code instead of stopping at compiled output.

### Fixed

- The 0.1.0 README documented `import { VERSION }` from a package that did not
  export it, so the example threw `TypeError` for anyone who copied it. The
  docs and the artifact are back in agreement, and a test now parses every
  import out of the README and fails if the package does not provide it — in
  both languages, so that class of defect cannot ship again.
- The Python package shipped without its PEP 561 `py.typed` marker, so mypy and
  pyright were required to treat it as untyped: every annotation resolved to
  `Any`, and `import conifer_sdk` under a type checker raised "missing library
  stubs or py.typed marker". The package was fully typed and none of it reached
  anyone. Verified with mypy against the built wheel before and after.
- 0.1.0 shipped 16 source maps pointing at `src/*.ts`, which was not in the
  published files — every one dangled, so debugging showed "source not found"
  and the maps were dead weight. The sources now ship, and a test fails if a
  map ever references a path the package does not include.

## [0.1.0] - 2026-08-27

First public release, on [npm](https://www.npmjs.com/package/conifer-sdk) and
[PyPI](https://pypi.org/project/conifer-sdk/) as `conifer-sdk`.

### Added

- **One client, two languages.** TypeScript and Python clients with matching
  behavior, verified against shared contract cards so a refusal in one is a
  refusal in the other.
- **Exact per-turn cost receipts.** Every response carries `receipt.costUsd`
  (`cost_usd` in Python) as the settled cost of that call, itemized across four
  token classes rather than estimated from a price table.
- **Server-enforced spend ceilings.** `maxCostNanoUsd` refuses a turn that could
  exceed it, at the gateway, before the money is spent.
- **`SpendBudget` and `ReceiptCollector`** for bounding and observing spend
  across many calls, including calls made by a raw `fetch` you already have.
- **An MCP server** (`npx -y conifer-sdk conifer-mcp`) exposing the catalog to
  any MCP client, with six tools including `conifer_compare`.
- **Migration shims** from OpenRouter, Vercel AI Gateway, and Helicone that
  refuse what they cannot faithfully translate instead of silently changing
  what runs.
- **Zero runtime dependencies** in both languages. The `[tls]` extra on Python
  is opt-in, for environments whose CA trust store is empty.

### Fixed

- The npm `bin` path lost its `./` prefix. npm validates bin paths at publish
  and **silently drops** a `"./"`-prefixed entry, so only the published package
  would have lost `npx conifer-mcp` — invisible in local testing, broken for
  every MCP client config. Pinned by a packaging test.
- The Python `readme` resolved to nothing, which does not fail the build and
  produces a **blank PyPI project page**. Caught by inspecting the built wheel's
  metadata rather than trusting a green build.

[Unreleased]: https://github.com/ConiferKit/use-conifer/compare/sdk-v0.2.1...HEAD
[0.2.1]: https://github.com/ConiferKit/use-conifer/compare/sdk-v0.2.0...sdk-v0.2.1
[0.2.0]: https://github.com/ConiferKit/use-conifer/compare/sdk-v0.1.2...sdk-v0.2.0
[0.1.2]: https://github.com/ConiferKit/use-conifer/compare/sdk-v0.1.1...sdk-v0.1.2
[0.1.1]: https://github.com/ConiferKit/use-conifer/compare/sdk-v0.1.0...sdk-v0.1.1
[0.1.0]: https://github.com/ConiferKit/use-conifer/releases/tag/sdk-v0.1.0
