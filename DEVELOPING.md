# Developing & integrating

This document covers `fim-portal-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`fim-portal`) and a typed API client
(`FimPortalClient`) for the [FIM Portal REST API](https://fimportal.de/docs)
(`fimportal.de`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — every search filter and enum from the OpenAPI spec is a TypeScript type.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only scope** — only the endpoints that need no authentication are implemented. Uploads,
  converters, quality-check tools and token introspection (all `Access-Token`-protected) are intentionally omitted.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
fim-portal --help
```

## Library usage

```ts
import { FimPortalClient, FimApiError, findReusableFields, getServiceDossier } from "@maschinenlesbar.org/fim-portal-cli";

const client = new FimPortalClient(); // defaults to https://fimportal.de

// Typed search with auto-serialised filters
const page = await client.schemas.search({
  fts_query: "Geburt",
  freigabe_status: [5, 6],   // -> ?freigabe_status=5&freigabe_status=6
  is_latest: true,
  limit: 10,
});
console.log(page.total_count, page.items[0]?.name);

// Single resource ("latest" is the default version)
const full = await client.schemas.get("S07000009");

// Raw downloads return the bytes + content-type
const xdf = await client.schemas.downloadXdf("S07000009", "1.0");
await import("node:fs/promises").then((fs) => fs.writeFile("schema.xml", xdf.data));

try {
  await client.fields.get("ns", "DOES-NOT-EXIST");
} catch (err) {
  if (err instanceof FimApiError) console.error(err.status, err.detail);
}

// The skills' use cases, with their traps built in (see "MCP server" below): released, latest
// fields ranked by reuse (the namesake, then gold before silber, the central Baukasten); a service
// with every office's text and the source each text needs (looked up, never guessed).
const fields = await findReusableFields(client, { query: "Staatsangehörigkeit", feldart: "select" });
const dossier = await getServiceDossier(client, { service: "99008001012011" });
```

### Client options

```ts
new FimPortalClient({
  baseUrl: "https://schema.fim.fitko.net",
  timeoutMs: 15_000,
  maxRetries: 3,               // 429 / 503 are retried (Retry-After, else linear backoff)
  maxResponseBytes: 50 << 20,  // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport,  // inject your own HTTP transport (see below)
  onRetry: (event) => {},      // told about each retry, before the wait
  onWarning: (message) => {},  // told when text in an answer was replaced with U+FFFD
  bigIntegerKeys: new Set(["_version_"]), // members delivered as their exact literal, a string
});
```

Every optional field of the option and parameter interfaces (`EngineOptions`, `FilterOptions`,
the `*SearchParams`, `Pagination`, `XzufiEntityListParams`, `SearchCsvParams`) is declared
`?: T | undefined`: `undefined` means omitted (the default, no filter), so
`new FimPortalClient({ baseUrl: process.env.FIM_BASE_URL })` compiles in a project that sets
`exactOptionalPropertyTypes` too.

### Resource groups

`client.schemas`, `.documentProfiles`, `.fields`, `.groups`, `.serviceProfiles`,
`.serviceTexts`, `.organizationalUnits`, `.specializations`, `.onlineServices`,
`.processClasses`, `.processes`, `.codeLists`, `.tools`.

### Methods

Each resource group exposes the methods that correspond to its CLI sub-commands:
`search()`, `get()`, `versions()`, `downloadXdf()`, `downloadXzufi()`,
`downloadXprozess()`, `exportPdf()` (service profiles and texts), `parsedXzufi()`
(service texts), `list()` (cursor resources and `codeLists`), `qualityReport()`
(schemas), `downloadReport()` / `downloadVisualization()` /
`downloadVisualizationDisplay()` (processes) and `searchCsvDownload()` (`tools`).
`test/client.test.ts` checks that every method named here exists.

## Authentication internals

The FIM Portal's read-only (`GET`) endpoints require **no authentication** — the
CLI works with no configuration. The client sends no API key or token.

Uploads, the `/tools/*` converters and quality-checks, and token introspection
require an `Access-Token` and are intentionally out of scope; the client has no
support for `Access-Token`-protected endpoints.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/fim-portal-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/fim-portal-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/fim-portal-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (portal.ts: a mock of the API)
apps/mcp/            # @maschinenlesbar.org/fim-portal-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { FimPortalClient } from
  "@maschinenlesbar.org/fim-portal-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/fim-portal-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers and fixtures from
  the CLI's tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    enums.ts     # union types + runtime value arrays generated from the OpenAPI enums
    types.ts     # response interfaces (typed *Out summaries; full payloads as JsonObject)
    params.ts    # typed search-parameter objects per endpoint
    query.ts     # dependency-free query-string builder (repeated keys for arrays)
    validate.ts  # the library's input rules (Problem functions + assertValid)
    filters.ts   # each endpoint's query parameters (tables) + assertParams / assertSearchCsvParams
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, JSON/raw decoding, error mapping
    errors.ts    # FimError / FimApiError / FimNetworkError / FimParseError / FimValidationError
    client.ts    # FimPortalClient — resource groups over the engine
    operations.ts # the skills' use cases: findReusableFields / auditSchemaQuality / getSchemaBlueprint / getServiceDossier / searchCatalogue / getElement / getServiceText
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON/raw renderers
    commands/    # one module per resource group
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`).
  The default uses `node:http`/`node:https`; tests inject a mock. This keeps the
  client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole
  program can be driven in-process by tests with a mocked client and captured output
  — no subprocesses.
- Full single-resource payloads (e.g. `FullSchemaOut`, process trees) are deeply
  nested and standard-specific, so they are returned as faithful raw `JsonObject`s
  rather than partially-guessed types.

### Library / technical terms

**API client.** [`FimPortalClient`](packages/client/src/client.ts) — the typed,
resource-grouped wrapper over the API. Usable as a library independently of the CLI.

**Resource group.** A cohesive set of client methods for one part of the API
(`client.schemas`, `client.processes`, …), and the matching top-level CLI command.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, decodes JSON/raw responses and maps
errors. Sits between the client's resource methods and the transport.
`DEFAULT_BASE_URL` is `https://fimportal.de`.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default (`nodeHttpTransport`) uses Node's
built-in `http`/`https`; tests inject a mock. This is the only HTTP seam. The engine
holds every transport to the same contract, so a custom one (a `fetch` adapter, a test
double) needs none of it itself: each call runs under the overall `timeoutMs` deadline
(the request carries an `AbortSignal`, `HttpRequest.signal`, that fires then with the
timeout error as its reason, and the call rejects at the deadline whether the transport stops
or not; the built-in transport stops with the signal's reason, and for a signal some other
caller aborted (the MCP server's tool call: its deadline, a cancellation) it says "Request
aborted by its caller before it finished", never a deadline it didn't have); `maxResponseBytes` is
checked on the body it returns; headers may come as a plain record in any case, a
`Headers` object or a `Map`; the body may be a `Buffer`, any `ArrayBuffer` view or an
`ArrayBuffer` (from any realm). Whatever else a transport throws or returns — a plain
`Error`, a string, `null`, a response without a valid status — becomes a
`FimNetworkError` (URL redacted, the original as `cause`). Every network failure names the
request it belongs to, `<METHOD> <url> failed: <reason>` (userinfo redacted): a reset, a
timeout or the deadline, the size cap, a refused connection, a DNS failure; the transport's
own error stays the `cause`.

**Decoding.** A JSON body is decoded by the charset its `Content-Type` declares
(UTF-8 when it names none) with `TextDecoder`, which also drops a leading byte order
mark; an unknown charset label is a `FimParseError`. Text that is not valid is never changed
silently and never fatal: bytes invalid in the charset, and a lone surrogate written as a JSON
escape (`\ud800`, which JSON.parse makes half a character and `jq` refuses), become U+FFFD, and the
engine option `onWarning(message)` is told how many (`GET <url>: 1 character of the answer was not
valid text (invalid bytes or a lone surrogate) and replaced with U+FFFD.`); the CLI logs it as a
WARN record of `fim-portal.api`. A body too large for one string (512 MB and more, possible with
the size cap lifted) is a `FimParseError` too, `GET <url>: the answer is too large to read as text
(N bytes; …)`, and an error status with such a body keeps its `FimApiError` without the body.
Downloads stay raw bytes. Every error
about an answer names the request, `GET <url>: …` with the userinfo redacted
(`describeUrl`), like a network error: an unknown charset, an empty body, a body that is not
JSON (`… the answer is not valid JSON (expected JSON, got Content-Type "text/html").`), an
inexact number, the wrong shape, an HTML page answered to a download.

**RawResponse.** The result of a download method: `{ data: Buffer, contentType,
status }` — raw bytes, never lossily decoded.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are retried
automatically, up to `maxRetries` (`--max-retries`, `0`–`MAX_RETRIES` = 10 in the CLI and
the library). Each retry waits `retryDelayMs * attempt` (`retryDelayMs` 0..30 000,
default 200), or the response's `Retry-After` — delay-seconds or an IMF-fixdate
HTTP-date, parsed by `parseRetryAfter` — when that is longer: the header can lengthen a
wait, never shorten it, so `Retry-After: 0` or a past date doesn't turn the retries into a
burst. A `Retry-After` longer than `MAX_RETRY_AFTER_MS` (30 s) is not retried: the
`FimApiError` surfaces at once, with `retryAfterMs` set and a message that names the
wait (`…; the server asked to retry after 3600 s, longer than the 30 s the client waits;
not retried — try again after that`). `FimApiError` is raised after all retries are
exhausted; its `retries` field and the message's `(after N retries)` say how many ran. A connection reset
(`ECONNRESET`, `EPIPE`, `ECONNABORTED`, undici's `UND_ERR_SOCKET`, anywhere in the
error's `cause` chain, from any transport) is retried the same way, with the linear
backoff; a timeout, a refused connection or a DNS failure is not.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`fim-portal.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only,
whole seconds, ms under 1 s). Tests: `test/engine.test.ts`, `test/retry-log.test.ts`.

**Redirects.** Not followed, by design. A 3xx surfaces as a `FimApiError` (exit `1`)
whose message and `location` field name the redirect target (the base URL's credentials
scrubbed from the Location as sent, in its path and query too, then resolved, userinfo
redacted, sanitised), e.g. `HTTP 301 for GET http://fimportal.de/...: redirect to
https://fimportal.de/... not followed`.

**maxResponseBytes.** A cap on the response body size in bytes (`0` = unlimited;
default 100 MiB), guarding against unbounded responses. A non-negative integer: the
engine rejects anything else rather than silently dropping the cap. The default
transport aborts as soon as the cap is passed, and joins the body's chunks as they arrive
(every 1024 chunks or 64 KiB), so its memory follows the bytes, not the number of chunks a
server splits them into (a Buffer per one-byte chunk held about 210 bytes of heap); for any transport the engine rejects a
larger body with `FimNetworkError` (`GET <url> failed: Response exceeded the size limit of N
bytes (maxResponseBytes; --max-response-bytes on the CLI)`).

**Query builder.** [`buildQueryString`](packages/client/src/query.ts) — a dependency-free
serialiser: omits `undefined`/`null`, repeats keys for arrays, renders booleans as
`true`/`false`, dates as ISO-8601, and encodes spaces as `%20` (not `+`).

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object
(`out`/`err`/`outBinary`), plus `files` (`OutputFiles`: `state` and `write`), the seam
for `-o`, unset the real file system (`nodeFiles`). Lets the whole CLI run in tests with a
mocked client and captured output — no subprocess.

**`-o` and `--force`.** `checkOutputTarget` (`cli/shared.ts`) runs in `action()` before the
client is built, so a refused target costs no request: `--force` without `-o`, a directory, an
existing path (a dangling link too) without `--force`, and a file whose directory is missing,
not a directory or not writable (or a link loop with `--force`; `OutputFiles.parentProblem`) are
`FimValidationError`s (usage errors, exit 1); `-o -` is stdout. A stream — a character device
(`/dev/null`), a FIFO, a socket, or a descriptor path (`/dev/stdout`, `/dev/fd/N` from `>(…)`) —
is written in place (`writeInPlace`, every byte), with no claim, no temporary file and no
`--force` needed; it is opened without O_CREAT and checked on the descriptor (`fstat`), so a
path switched to a regular file after it was classified takes the way of a file (refused
without `--force`) instead of being appended to. A file is written atomically (`nodeFiles.write`): without `--force` the name is
claimed with an exclusive create (so a file that appeared during the request is refused too, an
`OutputError`), the data goes to a temporary file beside the target
(`.<name>.<pid>-<hex>.tmp`, the name shortened to stay within NAME_MAX, 255 bytes), an existing
file's mode is kept, and it is renamed over the target; `--force` writes through a chain of
symlinks to the file they name, creating it when the link dangles (`linkTarget`), but follows
a link only when the caller or the owner of its directory made it, or nobody else can write to
that directory (neither sticky nor writable by others): the rule of Linux's
`fs.protected_symlinks`, checked at every hop, a dangling last one too, since the kernel never
sees these links. Another user's link in `/tmp` is refused (`… is a link another user made in a
directory others can write to; it is not followed`): a usage error before the request, an
`OutputError` when it appears during it. The owners come through `LinkOwners`
(`nodeFilesFor(owners)`, `nodeFiles` is the process's own), so tests need no second user. A
path whose state can't be read for another reason than its absence (EACCES on the way) is
reported as that, never as an existing file that `--force` may replace. On failure
the temporary file and a claimed name are removed, and so they are on SIGINT, SIGTERM and SIGHUP
(exit 130, 143, 129; installed at the first file write, never for a stream). An error names the
user's file, never the temporary one (`reasonOf`). Conformance test P26 checks a write cut short
by a file-size limit, the streams, a dangling link, a long name and a signal; deliberately not
kept: the owner and hard links of a replaced file.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `FimApiError` (non-2xx,
carries `status`/`detail`; the `detail` and a redirect target are cut at 500 characters,
`MAX_DETAIL_LENGTH`, and the URL in the message at 500, `cutForMessage`
(`MAX_MESSAGE_VALUE_LENGTH`; also a path in a validation message, an unknown charset and
the Content-Type in the CLI's download note), never inside a surrogate pair (`cutText`),
so the message stays well-formed and bounded for a library caller too, while `body`
and `url` keep the full text; a refused value is quoted with `quoteValue`, exported, which escapes
invisible and format characters, `"a\u200bb"`, so the message shows what is wrong with it), `FimNetworkError` (transport failure/timeout),
`FimParseError` (bad JSON), `FimValidationError` (an input refused before any
request, including a bad client option such as the base URL), all extending
`FimError`. The CLI maps a `404` to exit code `4`, a
`FimValidationError` to the usage-error code `1` (an `ERROR` record of `fim-portal.cli`), other
errors to `1` (a `FimParseError`, a malformed answer, is an `ERROR` record of `fim-portal.api`).

**Input validation.** The library owns every rule about what a request may
contain. The rules are pure functions in [`validate.ts`](packages/client/src/validate.ts):
a `Problem` returns the reason a value is invalid, or `undefined`, and
`assertValid(name, value, problem)` turns a reason into a `FimValidationError`
with the message `Invalid <name>: <reason>`. Client methods call it before any
request (an async method rejects rather than throwing synchronously), so a
rejected input sends nothing. The CLI's commander parsers call the same `Problem`
functions and report the reason as a usage error, so the CLI and the library
cannot drift apart. `apps/cli/test/helpers.ts` has a `parity()` helper that drives one
input through `run()` and through the library on one recording mock transport.

What the library rejects with `FimValidationError`, before any request:

- **Blank query values.** A blank string (`""`, whitespace, or only invisible characters and
  combining marks), a blank
  element of an array filter, an empty array, a blank parameter name or an invalid
  `Date` (`new Date("garbage")`, which used to throw a raw `RangeError`), in any
  search, list or `tools.searchCsvDownload` call (`assertNonBlankParams`, run by
  `RequestEngine.buildUrl`). The API treats an empty parameter as no filter and
  would answer with the unfiltered result. `undefined`/`null` still mean "omitted".
- **Blank path ids.** A blank id, version, namespace, Leistungsschlüssel, language
  code or Kodierung (`pathSegment`/`pathSegmentProblem`): an empty last segment
  would turn `schemas.versions("")` into the search collection and
  `schemas.get("S1", "")` into the versions list, returned as the requested object.
  `RequestEngine.buildUrl` also rejects `.`/`..` and any empty segment. A path id is sent
  trimmed (an id pasted with a trailing newline named no object), and one with a `/` is
  refused: the client percent-encodes it, but the server decodes `%2F` before routing, so
  `schemas.versions("S1/../S2")` could fetch S2; no FIM id, version, key or code has one.
- **Text filters, canonical.** The parameters the portal searches as text (the `text` kind
  of the tables in `filters.ts`: `name`, `fts_query`, `bezeichnung`, `stichwort`, `bezug`,
  `bezug_unterelemente`, `Versionshinweis`, `status_gesetzt_durch`, `title`,
  `leistungsbezeichnung`, `leistungsbezeichnung2`, `rechtsgrundlagen`, and the CSV export's
  `term`) are checked by `textProblem` and sent trimmed and in NFC (`normalizeText`, both
  exported): `assertParams` returns the parameters as sent, a copy, the caller's object
  unchanged. Refused: a blank value (`isBlank`: whitespace, invisible characters and combining
  marks only), a lone surrogate, a control character but TAB/LF/CR, a format character but
  ZWNJ/ZWJ; the reason quotes the value with `quoteValue`. Every other string — codes, keys,
  ids and dates (`nummernkreis`, `leistungsschluessel`, `ozg_id`, `redaktion_id`,
  `lagen_portalverbund`, `updated_since`), enum values and sort keys, the CSV export's filters
  and `resource`, the path ids and the path enums `source` and `stufe` — is a token
  (`tokenProblem`, `normalizeToken`): refused with any control or format character, sent
  trimmed and in NFC, an enum then checked against its values. A list (a repeated parameter)
  is checked item by item (`listProblem`, naming `item i of n`). The CLI's choice options
  canonicalise the same way (`choiceOption`), and commander's echo of a refused value is
  escaped (`escapeTerminalText` in `run.ts`). Fix plan 2026-10-21, D8.
- **Unknown parameters and wrong value types.** Every search and list call checks
  its parameters against its table in [`filters.ts`](packages/client/src/filters.ts)
  (`assertParams`, tables such as `SCHEMA_SEARCH_PARAMS`, read from `openapi.json`):
  the parameters must be an object (`schemas.search("Geburt")` used to send
  `?0=G&1=e…`), every key one of the endpoint's (own keys only, so `__proto__` and
  `constructor` count as unknown), and every value what its parameter takes — a
  string, a date string or valid `Date`, an integer, a boolean, one of the enum
  values, and a list only where the API takes one. The portal ignores a key it does
  not know and answers with the whole catalogue: `fts_querry`, `ftsQuery` and the
  pre-0.1.0 `versionshinweis` returned 1890 schemas instead of 0. The error names the
  likely key (`did you mean fts_query?`). `specializations.list` takes no `fts_query`
  (the endpoint ignored it). A parameter added upstream after the table was written can
  still be sent with `{ allowUnknownFilters: true }` as the call's second argument (the
  shape dip-bundestag-cli uses); its value must still be a scalar or a list of them.
- **A missing or unknown `search-csv` resource, and filters the export would ignore.**
  `tools.searchCsvDownload` takes `SearchCsvParams` and requires `resource` to be one
  of `SearchCsvResourceValues`: the server answers any other value, or none, with a
  CSV of Leistungen and status 200. It ignores filters in the same way, exporting the
  unfiltered result byte for byte, so `assertSearchCsvParams` also refuses a key that
  is not one of the spec's parameters (`SEARCH_CSV_FILTERS`), a filter for another
  resource (`feldart` on `schema`, `sprache` on anything but `leistung-steckbriefe`),
  a value outside a filter's domain (`feldart: "SELECT"`, `dokumentart: "1"`,
  `detaillierungsstufe: "999"`; the domains are those of the matching JSON search,
  confirmed live for `xdf_version` and `datentyp` on 2026-10-06 — except `sdg_relevant`,
  which the export reads as `Ja`/`Nein` (`CSV_SDG_RELEVANT_VALUES`, from the portal's
  source and confirmed live: `true` is ignored, `Nein` filters)) and an `order_by`
  outside the resource's JSON sort orders (`CSV_ORDER_VALUES`; refused for `process` and
  `processclass`, which the portal never sorts by it). `abstraktionsstufe` filters
  `document-profile` only, as `Abstrakt`/`Konkret` (`CSV_ABSTRAKTIONSSTUFE_VALUES`). These
  three domains come from the portal's source (gitlab.opencode.de/fitko/fim/portal,
  `fimportal/routers/ui_search.py`, `get_ui_filters`), as the OpenAPI spec types every
  parameter as a free string. `allowUnknownFilters` lets all of
  these through. The CLI's `search-csv` offers the domains as choices.
- **A single-value CLI option given twice** (`forbidRepeatedOptions` in
  `cli/shared.ts`): commander kept the last value silently, so `--name A --name B`
  searched for `B` alone. It is a usage error now; the repeatable options
  (`--nummernkreis`, `--freigabe-status`, the service lists) still collect.
- **Out-of-domain enum values.** Each search method checks its enumerated
  parameters against the `*Values` arrays of `enums.ts` (`assertParams` with the
  endpoint's table; the older `assertEnumParams` stays exported): `freigabe_status`, `xdf_version`, `order_by`,
  `suche_nur_in`, `feldart`, `datentyp`, `dokumentart`, `sprache`,
  `vollzugsbehoerde`, `source`, `operatives_ziel`, `verfahrensart`,
  `handlungsform`, `detaillierungsstufe` and `anwendungsgebiet` (the `enum` entries of
  the tables in `filters.ts`). The `stufe` of a
  process path must be one of `DetaillierungsstufeValues`
  (`detaillierungsstufeProblem`) and the `source` of a service-text path one of
  `XzufiSourceValues` (`xzufiSourceProblem`); `openapi.json` also lists a path
  source `primary`, which neither the CLI nor the library accepts. The lists the
  CLI forwards as given (`leistungstyp`, `typisierung`, `sdg`,
  `leistungsadressat`, `ozg_themenfeld`) are not checked against a value list: the
  API answers an unknown value there with a 422 naming the allowed ones.
- **Out-of-range paging.** Every search and list method (and `codeLists.list`)
  runs `assertPagination`: `limit` an integer in `LIMIT_MIN`..`LIMIT_MAX`
  (1..200, exported from `params.ts`), `offset` and `cursor` a non-negative safe
  integer. NaN, Infinity, fractions and `1e21` are refused rather than sent as
  text. (`openapi.json` gives `cursor` no minimum; the library keeps the CLI's
  `>= 0`, since a cursor is always a previous page's `next_cursor`.) The CLI's
  `--limit`, `--offset` and `--cursor` parsers use the same rules and constants.
- **Out-of-range engine options** (thrown by the constructor, `intOption`):
  `timeoutMs` an integer 0..`MAX_TIMEOUT_MS` (2^31 − 1 ms), `maxRetries` 0..`MAX_RETRIES`
  (10), `retryDelayMs` and `maxResponseBytes` non-negative safe integers. `0` keeps
  its meaning (no timeout, no retries, no backoff, no cap); a negative or NaN value
  would silently have disabled the timeout or the cap. The default transport still
  caps a `timeoutMs` it is handed directly at `MAX_TIMEOUT_MS`. The CLI's
  `--timeout`, `--max-retries` and `--max-response-bytes` parsers use the same
  constants.
- **An unsendable User-Agent** (thrown by the constructor, `assertHeaderValue` /
  `headerValueProblem`): a blank `userAgent`, a C0 control character or DEL (tab is
  allowed) or a character above U+00FF. Only `undefined` selects the default
  `fim-portal-cli`. The CLI's `--user-agent` parser applies the same rule. Should
  an injected header still be one Node refuses, the default transport rejects with
  `FimNetworkError` ("Invalid request: ...") rather than a raw `TypeError`.
- **An invalid base URL** (thrown by the constructor, `validateBaseUrl` /
  `baseUrlProblem`): one `new URL()` cannot parse, a scheme other than `http:` or
  `https:`, a query or fragment (request paths are appended as a string, so
  `http://h/?x=1` would request `/?x=1/api/...`), a `%` in the user name or password
  that doesn't start an escape (Node decodes the userinfo for the Authorization header
  and failed at request time with "URI malformed"; a literal `%` is `%25`), a backslash
  (WHATWG ends an http(s) authority at `\`, text-based code read on, so
  `https://u:pw@a.example\@b.example` was checked as one host and could send its credentials
  to another), surrounding whitespace, or
  whitespace or a control character anywhere inside (`baseUrlWhitespaceProblem`:
  `new URL()` trims and strips those silently, so the URL requested would not be the one
  typed), and last a scheme not followed by exactly `//` and the host (`http:host`,
  `http:/host`, `http:///host`, which WHATWG repairs silently into `http://host`: `Expected an
  absolute http(s) URL ("https://" and the host).`). The check runs on the raw `baseUrl`, and
  the reasons never echo the value. Requests then go to the base URL as WHATWG parses it
  (`new URL(baseUrl).href`, trailing slashes stripped), the reading every check makes: the host
  lower-cased, a default port dropped, the path percent-encoded where WHATWG does it. Error
  messages show that spelling, and a custom transport receives it. `credentialsIn` reads a
  userinfo as WHATWG does: after the slashes and backslashes a special scheme skips
  (`http:///u:pw@h`, `https:\\u:pw@h`, `http:u:pw@h`), up to a backslash too. A bad base URL is a configuration error, not a
  transport failure, so it is a `FimValidationError`, no longer a
  `FimNetworkError`; the default transport's per-hop scheme check, which runs at
  request time, still throws `FimNetworkError`. The CLI's `--base-url` parser
  calls `baseUrlProblem` and has no rules of its own.

**Credential redaction.** A credential in the base URL never reaches the output. The CLI redacts on output: `run.ts`
(`redactionFor`, used by `withRedactedOutput`) takes the exact userinfo of every URL argument (`credentialsIn`,
exported) and replaces it with `***` in everything it prints — commander's usage
errors, which echo rejected values (`argument '<url>' is invalid`, `unknown command
'<url>'`), and the help that follows them — so a password with spaces, quotes, `#`,
`?` or `/` is caught as well as an ordinary one. A URL counts wherever it starts inside an
argument (`urlsWithin`: each `://` found with indexOf, its scheme by walking back, at most 64
per argument), since a text filter or an id is sent trimmed: a padded `" https://u:pw@host"`,
one after a dash or inside a phrase reached the request URL of an error record (percent-encoded,
also replaced) and the refusals that quote it. Behind the exact strings, the userinfo of every
URL in the text is replaced by pattern (`redactUrlUserinfo`, in the client's `errors.ts`): one
linear pass, each `://` found with indexOf and its scheme by walking back. The scheme regex it
replaced was tried at every word start and was quadratic on a run of scheme characters
(`a.a.a.…`) in an answer, which held the CLI for seconds past `--timeout`. Only a URL with a scheme
counts (a bare `a:b@c` is a file name, a search text or a User-Agent as often as a
credential: `-o run:2026-10-09@x.json` stays as it is), except as the `--base-url` value,
where a `user:password@host` typed without its scheme is still a credential. On stderr the log replaces them in
each record's message, before the record is cut and escaped (`createLogger({ redact })`),
so a password holding DEL, C1 or bidi characters is found in its raw form, and the
record's frame (time, level, topic) is never touched; `io.out` (stdout) is redacted as a
whole. The forms a server echoes a userinfo back in are replaced too: the `Basic` value
and the decoded `user:password` on stdout and stderr, the password alone (4 characters or
more) on stderr only, since it may well occur in the data. A userinfo without a password
(`https://TOKEN@host`, `https://TOKEN:@host`) is a token: Node sends it as Basic `TOKEN:`, so
its forms are that Basic value, `TOKEN:`, and the token alone in place of the password. `redactUrl` falls back to the same
text-based cut (`redactCredentials`) for a value that doesn't parse as a URL. In the
library, the engine keeps the base URL in a real `#private` field, so
`console.log(client)`, `util.inspect` and `JSON.stringify` never show it, and it
scrubs the base URL's userinfo (raw and percent-decoded), and the forms a server echoes
it back in (the `Basic` value, the decoded `user:password`, the password, or a token's user name, alone from 4
characters: `echoedCredentialForms`, each also percent-encoded as in a URL), from error bodies
and details, transport error text and the `cause` chain it attaches. The userinfo is taken as
typed and as WHATWG sends it in the request URL (`p"ä` goes out as `p%22%C3%A4`). Decoded server
text is scrubbed again after `JSON.parse`, before it is cleaned and cut: an error's `detail` (a
JSON escape, `\"` or `\u00e4`, hid the echo from the scrub of the body as sent) and the detail of a
2xx error envelope quoted in the `FimParseError` (`responseShapeProblem`'s `scrub`).
`FimApiError.body` stays the body as sent, scrubbed, unless it is JSON with an escape whose
decoded text still holds an echoed form: then it is that JSON written again (`JSON.stringify`,
other escapes, no insignificant whitespace) with the forms replaced by `***`, and `""` for one
nested too deeply to write again (`scrubBody`).

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

**Response shape (2xx).** `getJson` checks the documented envelope of every JSON
answer (`responseShapeProblem`): a search or `codeLists.list` must return an object
with an `items` array and a numeric `total_count`, a cursor listing an object with an
`items` array, a `versions` call an array, and a single record a non-empty object that is not
the error envelope `{"detail": …}` (an object whose one key is `detail`).
Anything else — `null`, `{}`, an error envelope, a bare string — is a `FimParseError`
(`GET <url>: unexpected response shape (HTTP 200): …`), never printed as data or read as
"nothing found". A number a double can't carry exactly is a `FimParseError` too
(`GET <url>: the number <N> cannot be represented exactly.`): one
out of range (`1e400`, which JSON.parse makes `Infinity`, printed as `null`), one past 2^53
in any written form (`12345678901234567890`, `…890.0`, `9007199254740993e0`,
`9007199254740992.5`), which it rounds, a non-zero one too small (`1e-400`, which becomes
0), and a subnormal one (below 2.2250738585072014e-308) that doesn't print as written (`3e-324`
becomes `5e-324`; `5e-324` and `1e-310` pass). Past 2^53 the number as written is compared with the number as printed (`String(value)`),
not with the double's exact binary value: `12345678901234567890` prints as
`12345678901234567000` and is refused, while `1E23` or `1.7976931348623157E308` (a double a
server printed in its shortest form) print as the same number and pass. Below 2^53 a decimal
fraction keeps a double's usual precision, as JSON means it. No
field of the API is a number that large (ids, keys and cursors are strings or small
integers), so the client declares no `bigIntegerKeys`; a library caller may: a declared
member's number is delivered as its exact literal, as a string, whatever its size (`scanNumbers`,
one linear pass that skips strings, no reviver). `getRaw` refuses an HTML page (by Content-Type, or a body that starts
`<!doctype html`/`<html`) answered to a download, so `-o` doesn't save a maintenance
page over the user's file.

**Security invariant — response data is render-only.** The JSON body is decoded
with `JSON.parse(text) as T`; only its envelope is checked (above), the records
themselves are deliberately *not* runtime-schema-validated.
That cast is only safe because every parsed value flows into exactly two sinks:
`JSON.stringify` re-rendering (stdout) and the human-readable error `detail`
string (sanitised in `engine.ts` before it reaches stderr: `sanitizeServerText` reads at
most the first 16 384 characters, drops whole terminal escape sequences, the remaining C0/C1
controls, DEL and every format character (Cf: bidi controls, zero-width characters), and folds
whitespace to one space, each step one linear regex replace).
No parsed value is ever used to build a path, URL, header, file operation or a
follow-up request. Preserve this: if a future feature makes a response value drive
control flow (auto-pagination that follows a response cursor, response-driven
downloads, writing a server-supplied filename), add runtime validation *first* —
the current `as T` cast trusts the shape and must not gate anything security-
relevant. The only sensitive data flow in this keyless repo is the user-chosen
`-o` output path, which is self-trusted.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation (arrays, dates, booleans, encoding).
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON/raw decoding, error mapping, 429/503 retry — mocked transport.
- **`client.test.ts`** — every endpoint's method/URL mapping + query serialisation — mocked transport.
- **`types.test.ts`** — a consumer compiled by `tsc` with `exactOptionalPropertyTypes` may pass
  `undefined` for every option and parameter, and `undefined` means the default at run time.
- **`validate.test.ts`** — the input rules, `assertValid`, and how `run()` reports a `FimValidationError`.
- **`filters.test.ts`** — unknown and misspelled parameters, value types, the CSV export's filter checks,
  `allowUnknownFilters`, and repeated CLI options (P10).
- **`conformance-*.test.ts`** — the checks shared across the maschinenlesbar.org CLIs (fix plan
  2026-10-06), copied from autobahn-cli with a per-repo adapter block; P12 (`-o -`) was piloted here.
  The follow-up round of 2026-10-06 added P20 (`conformance-p20-cleartext-warning`: a remote plain
  `http:` base URL gets one warning on stderr from `cleartextProblem`, a `WARN` record of `fim-portal.http`; this CLI has no
  base-URL variable and no secret, so those two cases are skipped) and P21
  (`conformance-p21-readme-links`: README.md ships in the npm tarball, so a relative link in it
  must point to a file `package.json` `files` ships; any other document is linked by its absolute
  `https://github.com/maschinenlesbar-org/fim-portal-cli/blob/main/<path>` URL).
  The kit round of 2026-10-21 added three, their bodies copied from the create-cli template:
  P24 (`conformance-p24-input-corpus`: a corpus of tricky values through every text filter, the
  query codes and dates, one id of each kind in a path, the enums and sort keys and the repeatable
  options, on the CLI and in the library; both refuse it before any request, exit 1 here, showing
  an invisible character escaped, or both send it canonical: text and tokens trimmed and NFC, an
  id never with a `/`, a list item by item), P25 (`conformance-p25-response-corpus`: a number a double can't carry, a subnormal that
  prints changed included, is a parse error, exit 1, on `schemas get`; every answer error names
  the request on both sides; a declared big-integer member, none here, is its exact literal) and P26 (`conformance-p26-output-integrity`: the built
  bin under `ulimit -f` keeps the old `-o` file whole and leaves no temporary file; an existing
  file without `--force` and a missing directory cost no request; `/dev/null`, a FIFO and
  `/dev/stdout` are written in place; `--force` through a dangling link creates its file; a
  255-byte name is written; a signal leaves no claim or temporary file; 30 s, it starts a
  process) and P27 (`conformance-p27-big-and-odd-answers`: a large flat answer prints with
  `--compact` in a 256 MB heap, 20 M DEL characters print escaped in 512 MB and 90 MB of them is an
  ERROR record of `fim-portal.output`, never a crash; two million one-byte chunks are read in
  256 MB; a lone surrogate or invalid UTF-8 becomes U+FFFD with a WARN of `fim-portal.api`; it
  starts processes, 30 s).
  The security audit of 2026-10-27 added four more, from the same template:
  P28 (`conformance-p28-hostile-error-answers`: a number with a long run of zeros and an error
  answer of unterminated control-string introducers are handled in linear time; a 16 MB error
  detail ends in one ERROR record and millions of lone surrogate escapes are repaired in a 128 MB
  heap; the base URL's credential is scrubbed from JSON-escaped echoes in the message, the detail
  and the decoded body, from the quoted detail of a 2xx error envelope and from a redirect's
  Location; two tests start the bin, 30 s), P29 (`conformance-p29-base-url-credentials`: a
  userinfo without a password is a token, scrubbed from library errors and CLI output; a backslash
  or a scheme not followed by `//` and the host is refused, never echoing the password; requests
  go to the parsed host; the stdout redaction is linear and covers glued URLs), P30
  (`conformance-p30-output-links`: `--force` follows no other user's link in a shared directory,
  at any hop; EACCES is not "exists"; a stream is written only when the descriptor is one) and
  P31 (`conformance-p31-release-pipeline`: release.yml runs the SBOM tool locked from
  `tools/sbom/`, in a job of its own, and only `gh` with the write token).
- **`output.test.ts`** — `-o` and `--force` against real files in a temp directory: refused
  targets, atomic replace, mode and symlinks, a file that appears during the request.
- **`parity.test.ts`** — the same input through the CLI and the library (`parity()`): both reject
  without a request, or both send the identical request.
- **`cli.test.ts`** — end-to-end command parsing, rendering, file output and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.

All HTTP is mocked with Node's built-in `node:test` `mock` facility
(`packages/client/test/helpers.ts`, which `apps/cli/test/helpers.ts` re-exports next to the
CLI's own helpers); only `http.test.ts` touches a socket, and only on localhost.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, test, `npm pack --workspace apps/cli`, record
  the tarball's and the notes' sha256 as job outputs. **sbom** (read-only): `npm ci
  --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned `tools/sbom/`
  toolchain (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`,
  never `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
  `contents: write`): download both artifacts, check them against the pack job's digests,
  create the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs
  where the tarball is built or where the write token is. Update the tool by changing its
  version in `tools/sbom/package.json` and running `npm install --package-lock-only
  --ignore-scripts` there; don't chain its install into an npm script.
  Conformance test P31 (`apps/cli/test/conformance-p31-release-pipeline.test.ts`) reads the
  workflow and the lockfile and checks it. The release also carries both image archives, their
  SBOMs, `SHA256SUMS` and signed provenance (see [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/fim-portal-mcp` (bin
`fim-portal-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. `findReusableFields`: one search of up to 200 hits, latest versions only, released (5, 6) unless `includeUnreleased` (then 1–6: inaktiv and zum Löschen are never asked for); ranked by how the name fits the searched text (`exact`: the name itself; `name`: every word, or one of the words itself, since several words often name one concept several ways; `partial`: some words; else `text`: it matched only in a definition; words split at punctuation, short words and articles left out), then gold, silber, the drafts, then the central Baukasten (00000), then a `bezug`; groups take no feldart or datentyp. `auditSchemaQuality`: the quality report and the schema (for the elements' names), every failing check of schema, groups, fields and rules counted by `error_type` (critical first; any value counted, there is no "error") and grouped by code, a verdict (findings of a severity it doesn't know are never "no critical finding"); a report without its four lists (`schema_checks`, `group_reports`, `field_reports`, `rule_reports`) is a `FimParseError`, never a clean verdict. `getSchemaBlueprint`: the outline joined from the top-level `children` and each group's entry in `datenfeldgruppen` (where the nesting is), fields from `datenfelder`, cardinality as required/optional/repeatable, deeper groups counted, a group inside itself not followed, retired elements named, lines missing from the catalogues noted; a schema without `children`, `datenfelder` or `datenfeldgruppen` (here and in the audit) is a `FimParseError`. A schema by name: the latest versions searched; one exact title, or one hit whose name or title contains the text, is the answer, several are `ambiguous`, hits that only mention it inside (the full-text search matches element texts) `empty` with them listed. `getServiceDossier`: a key, or a search (sprache Deutsch): one exact name, or one hit whose names hold every word, is the answer, several such hits are `ambiguous`, hits that only mention the words (one or several) `empty` with them listed; the profile, then the text search by key (pages of 200, up to `maxPages`, the MCP server's `--max-pages`; a note says when it stopped), which gives each text's `source` (never guessed from the Redaktion's prefix: B100019 is under leika for one service, pvog for another); statuses mapped to labels (the portal sends none for XZuFi); the federal text's short text as plain text (`plainText`). `searchCatalogue` (eight catalogues, rows cut to their ids; a filter a catalogue doesn't take is refused before any request; processes come in every version and service profiles and texts take no version filter, which the notes say), `getElement` (a field's code list and use count instead of its megabyte of schemas; a group's direct children, derived from its catalogues when the portal leaves them out (it did for every group on 2026-11-19); versions; an id typed in lower case upper-cased, since the portal's ids are upper case and matched case-sensitively), `getServiceText` (the source looked up by key when missing). The portal's 404 for an element it doesn't know (a JSON `detail`, "Could not find …") is `empty` with what to check; a 404 without one (a proxy's HTML page) or its router's "unknown route" (a wrong base path) is an error. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the seven tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (no licence published for the catalogue data: the source to name, whom to ask before redistributing or commercial reuse, the link to DATA_LICENSE.md), the hints the server's messages give. A result's `source` is the requests it came from, several in braces (`{api/v1/schemas?…,api/v1/schemas/S…/latest/quality-report,api/v1/schemas/S…/latest}`); a schema or service found by name names its search and then its requests. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`FimPortalClient` as `Client`, `FimError` as `ClientError`, `FimNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL: the client's paths start with /api/v1 or /api/v0. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) and the caller's cancellation, carried to every request through the limiter (the client's calls take no signal of their own), cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../fim-portal-cli` (run in create-cli-template; `--check` lists the
drift). This repository is still the reference of the site kit (`site/`) and of the files the
template's `npm run sync` copies from here; that sync skips the kit's files.

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with an
adapter block naming this repo's calls and mock answers (this API needs no credentials, so the
credentials tests are skipped); `tools.test.ts` holds this server's
own (the seven tools, the traps). The mock API is the client's `test/portal.ts` (`fimPortalApi`,
`fimPortalAnswer`): it answers by path, filtering a search's recorded rows by its filters, over
live answers of 2026-11-19 cut to the fields the tools read: the released select fields for
"Staatsangehörigkeit" and F60000236 with the 148 schema versions that use it, 10 released groups
for "Anschrift" and G05000276 (no children sent, its catalogues are), the latest schemas for
"Hundesteuer" (7) and "Elterngeld" (10 of 26, none about it), S05000039 and S00000000239 with their
quality reports (one critical finding; 14 warnings), the Personalausweis profiles, 99008001012011
with its 10 texts and the federal text, a process class, processes and a document profile. The
stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the
official client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop`
job; it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers (one per path) are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`: `schemas search` against two recorded schemas), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/fim-portal-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/fim-portal-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/fim-portal-cli` and `…/fim-portal-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill. In a container
the CLI reads the cgroup limits (`limits.ts`): under a memory limit the default
`--max-response-bytes` is an eighth of it, under a pids limit below 12 it refuses before any
request, and a leading program name (`docker run <image> fim-portal schemas search`) is dropped.

## Website

The project website — <https://maschinenlesbar.org/fim-portal-cli/> in English and
<https://maschinenlesbar.org/fim-portal-cli/de/> in German — is built from `site/`
with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components
and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI, so change it in all of them together. When the
README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/fim-portal-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `fim-portal.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors),
`api` (the API's answers: an error status, and a malformed answer, a `FimParseError`:
bad JSON, the wrong shape, an HTML page answered with 200, an unknown charset), `http`
(the connection: network errors, the cleartext warning)
and `output` (the `Wrote N bytes to … (Content-Type: …)` confirmations — for stdout only
once the write has succeeded: `CliIO.outBinary` may return a promise that settles then,
`false` after a failed write, which leaves the note out — and any failure
to write the output: an `OutputError` for the `-o` file, a stdout write error). Code logs through
`logOf(deps)` and never writes diagnostics with `io.err` directly. `run()` builds the
logger from argv before commander parses it (`logFormatFromArgv`, used only for the
records of a parse error: the first `--log-format` counts, and the value of one of
the program's own value options is skipped, as commander reads it; a `preAction` hook then sets the format
commander parsed, so `--user-agent --log-format=jsonl` logs text), so commander's own
usage errors are records too: its `error: …` an ERROR of `cli` (a `(Did you mean …?)` line joined to it), the help
it shows after one an INFO record per line, and a command group run without its
subcommand (or `help` with an unknown topic) an ERROR "missing command: `fim-portal
schemas <subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction, which replaces a secret in the message before the
record is formatted, so a secret is kept out of the log in either format and the frame
is never touched. Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are WARN records of
`fim-portal.cli` too: the bin shim installs `installWarningLog`, which removes Node's
default `warning` listener and logs `(node) <name>: <message>` through `processLogger(argv)`.
In `defaultIO` a record waits for stdout (`stderrAfterStdout`): it is held while stdout
has a backlog and written, in order, once it is gone, so with `2>&1 |` and a slow reader
it never lands inside the data. `CliDeps.now` makes the timestamps testable. stdout
carries data only. When stdout is a regular file (`> out.json`), `defaultIO` writes it with
`stdoutWriter` (every byte, `writeAll`): Node's stream wrote it with one `writeSync` and dropped a
short count, so a full disk or a size limit cut the output with exit 0. A stdout
write error other than a closed pipe (EBADF, EIO, EFBIG, ENOSPC) is an ERROR record of `fim-portal.output`
too, `Could not write to stdout: …` (`handleOutputErrors`, which the bin shim installs
outside any run with `processLogger(argv)`: the format argv asks for, the run's
redaction), and exits 1; a reader that stops early (EPIPE, ENOTCONN) exits 0 quietly.
Conformance test P23
checks all of this, and its body is shared across the *-cli repos; its adapter carries
`USAGE_EXIT = 1`, this CLI's usage-error code, `OUTPUT_OPTION = "-o"`, and as
`secretArgv` the password of a base URL (this CLI takes no key).
