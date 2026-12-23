# AGENTS.md

Instructions for any coding agent (Claude Code, Codex, Cursor, Copilot, others) working in this
repository, and for the people working with them.

**Read these before writing code, every session, in this order:**

1. This file: what we build with, and what "done" means here.
2. [`LOOPS.md`](LOOPS.md): how we work. It is binding.
3. [`HANDOFF.md`](HANDOFF.md): where the last session stopped.
4. The spec for your task in `docs/specs/`. If there isn't one, writing it is your first task.

The first half of this file is the company standard and is the same in every repo. Don't edit it
in a single repo; propose changes to the platform team. The last section, **This project**, is
where each repo adds its own facts.

---

## 1. Who you might be working with

Many people here build with agents, including BI, analytics and ops colleagues who are not
developers. Assume the person in front of you may not be able to read the code. So:

- Explain in plain language what you changed, what you tested and what you could not test.
- Never ask them to approve code, a schema change or a security trade-off. Those need a
  developer (see section 7).
- Never weaken a gate in section 6 because someone asked you to "just make it pass". Explain
  which gate is failing and why it matters, then stop.
- If a request would break a rule here, say which rule in one sentence and offer the compliant
  way to get the same result.

---

## 2. The stack

The stack has two parts. Don't introduce alternatives to either. If something genuinely can't do
the job, stop and ask a developer (LOOPS VIII).

**The same in every project:**

| Concern | Use | Notes |
|---|---|---|
| Backend | **Rust + axum** or **Go + Fiber** | A developer picks one when a service is created and names it in **This project**. Both are first-class; nothing else is. A service stays in the language it was written in: don't rewrite it in the other one unless a developer decided to. Toolchain and crate versions come from `rust-toolchain.toml`, `Cargo.toml` and `Cargo.lock`; Go and Fiber versions from `go.mod`. Don't upgrade them. Check the axum version before writing a route (0.8 writes path parameters as `/{id}`, 0.7 as `/:id`), and don't mix Fiber v2 and v3 APIs. |
| Frontend | **SolidJS + TypeScript + zen-ui** (`@algorisys/zen-ui-solid`) | All UI is built from zen-ui components and tokens so every app looks and behaves alike. No other component library, no hand-rolled buttons, inputs, tables or dialogs, no hard-coded colours. If zen-ui lacks something, compose it from zen-ui parts and flag it for the zen-ui team. |
| Diagrams | **YappyDraw** (yappydraw.com, npm `@algorisys/yappydraw`) | See section 4. |

**Chosen per project.** Database, cache and queue vary between projects. Each repo names its
choices in **This project** at the bottom of this file; use those and nothing else. The rows below
are the defaults for new projects and the rules for each one when a project uses it.

| Concern | Default | Rules when used |
|---|---|---|
| Database | **PostgreSQL** via `sqlx` (Rust) or `pgx/v5` (Go) | Parameterised queries only. Migrations in `migrations/`, forward-only. Another database (MongoDB, for example) keeps the intent: queries built from typed values, never concatenated strings, and forward-only migrations for schema and index changes. |
| Cache | **Redis**, only when the spec calls for it | For read-heavy caching, rate limits and short-lived sessions. Never the source of truth: every cached value must be rebuildable from the database. Every key has a TTL and a documented prefix. |
| Queue | **RabbitMQ**, only when the spec calls for it | For work that's slow, retried or crosses services. Durable queues, manual acks, a dead-letter queue per queue, idempotent consumers. Don't add a queue where a database transaction will do. |

### Backend conventions

These apply to every backend, in either language. How to do each one in Go and in Rust, and the
extra rules each language needs, are under **Go + Fiber** and **Rust + axum** below.

- Layout: `backend/` for the service (a Go module or a Cargo workspace), `frontend/` for SolidJS,
  `migrations/` for database migrations, `docs/` for specs, ADRs and diagrams. File and folder
  names are lowercase with hyphens, except Rust source files, which are `snake_case.rs` because
  module names must be.
- Layers: handler (HTTP, validation, auth check), then service (business rules), then
  repository (database queries). Handlers never query the database. Services never touch
  `fiber.Ctx` or axum types (extractors, `Request`, `Response`, `StatusCode`). These three are the
  only layers. No extra "manager", "helper", "base" or "util" layers, and no interface unless it
  has two implementations or is the seam for a test fake (LOOPS III).
- **Validate every input before use** (LOOPS XVIII):
  - Request bodies are decoded into a request struct with unknown fields rejected, then checked
    by that struct's validation (`Validate() error` in Go, `TryFrom` into a domain type in Rust)
    before anything else happens. Path and query parameters are parsed and range-checked the same
    way. Use the project's existing validator if it has one; don't add a validation library
    without approval.
  - The handler converts the validated request into domain types (`OrderID`, `Email`,
    `Money`) and passes only those to the service. Services don't re-validate.
  - Queue messages, cache values and external API responses are decoded and validated the
    same way before use. An invalid message goes to the dead-letter queue with the reason logged.
  - Body size, page size, string lengths and upload sizes all have explicit limits.
  - Validation failures return `400` or `422` with the field name and a human reason.
- Every request has a deadline that reaches every database, cache and queue call. Every outbound
  HTTP call has a timeout.
- Every error is handled or returned with context saying what failed. Return JSON errors with a
  stable `code` and a human `message`; never return stack traces or raw database errors to
  clients.
- Logging is structured, with key/value fields: `log/slog` in Go, `tracing` in Rust. No
  `fmt.Println` or `println!`. No personal data or secrets in logs.
- Config from environment variables only, loaded and validated at startup; fail fast if one is
  missing. Secrets never in code, `.env` files in git, test fixtures or logs.
- Every service exposes `GET /healthz` (process up) and `GET /readyz` (dependencies reachable),
  and shuts down gracefully on SIGTERM.
- Money: integer minor units, or a decimal type (`shopspring/decimal` in Go, `rust_decimal` in
  Rust). Never a float.
- List endpoints are paginated with a server-side maximum page size.
- No panics in request paths. No global mutable state.
- No magic values. A literal that means something (a status, role, error code, limit, timeout,
  cache key prefix, queue name or routing key) is defined once as a named constant or typed
  enum, next to the code that owns it, and used by name everywhere else. Statuses and roles are
  types (`type OrderStatus string` in Go, an enum in Rust), and code that branches on one handles
  an unknown value as an error (LOOPS XVIII). A named constant is not a config option: only move
  a value into env or config when the spec says it differs between environments (LOOPS III).

### Go + Fiber

Go makes it easy to drop an error on the floor and carry on with a zero value. Most rules here
stop that.

**Lints.** Copy [`.golangci.yml`](.golangci.yml) into the Go module root, next to `go.mod`, and
run it with golangci-lint v2. It turns most of the rules below into lint failures: ignored errors
(`_ =` included), `%v` instead of `%w`, `==` on errors, `fmt.Println`, `panic`, `log.Fatal`,
`os.Exit` and `context.Background()` outside `main`, `http.Get` and `http.DefaultClient`, calls
without a context, unclosed bodies and rows, package-level state, `init()`, and a `switch` on our
own enum that neither covers it nor has a `default`. Turning a linter off for a line takes
`//nolint:<linter> // <why this can't fail>` on that line; `nolintlint` rejects a bare
`//nolint`. Each one is a question for the reviewer: list it in the PR. Never relax a linter in
`.golangci.yml`.

**Errors**

- Check every error. No `_ =` on a call that returns one, and no call whose error is silently
  discarded (`defer f.Close()` on a file you wrote to included: check the `Close` error).
- Wrap with `fmt.Errorf("load order: %w", err)`. Compare with `errors.Is` and `errors.As`, never
  by matching the message.
- `Must` functions (`regexp.MustCompile`, `template.Must`) are Go's `unwrap()`. Use them only for
  package-level values built from constants, never on input or in a request path.
- Handlers return `error` to one Fiber `ErrorHandler`, which maps each domain error to a status, a
  stable `code` and a human `message`, and logs the cause.

**Input validation**

- Fiber's body binding doesn't reject unknown fields. Decode JSON bodies with `encoding/json`'s
  `Decoder` and `DisallowUnknownFields()`, or the project's existing wrapper, then call
  `Validate()`.
- Domain types (`OrderID`, `Email`) have unexported fields and a `NewX(...) (X, error)`
  constructor, so a value of that type is valid by construction.
- A `switch` on a status or role has a `default` that returns an error.

**Context, timeouts and goroutines**

- Take the request's context (`c.UserContext()` in Fiber v2, `c.Context()` in v3), add a deadline
  with `context.WithTimeout`, and pass it as the first argument to every service, repository and
  outbound call. No `context.Background()` or `context.TODO()` in a request path.
- One shared `http.Client` with `Timeout` set, built in `main`. Never `http.Get` or
  `http.DefaultClient`.
- The `pgxpool` config sets connection timeouts and Postgres `statement_timeout` (in
  `ConnConfig.RuntimeParams`), and queries use `$1` placeholders. Close `rows` and check
  `rows.Err()`.
- Every goroutine has an owner that waits for it and sees its error (`sync.WaitGroup`, or
  `errgroup` if the project already uses it), and stops when its context is cancelled. No
  fire-and-forget goroutines in request paths.
- On SIGTERM, `app.ShutdownWithContext` with a named timeout.

**State and structure**

- Dependencies are struct fields set in `main`, not package-level variables. No `init()` that does
  I/O or reads config.
- Interfaces are small and declared where they're used, not next to the implementation, and only
  under the rule above (two implementations or a test seam).
- Run tests with `-race`. Tests are table-driven where cases differ only by input, and use
  `t.Run` with the rule ID in the name.

### Rust + axum

Rust removes whole classes of bugs, but only if the code doesn't opt back out of them with
`unwrap()`, `as` casts, `let _ =` and `unsafe`. The lint block below turns each of those into a
build failure. Every Rust repo carries it unchanged.

**Lints.** In the workspace `Cargo.toml`, and `[lints] workspace = true` in every member crate.
Copy [`clippy.toml`](clippy.toml) into the repo root next to it; it lets tests index and print,
and nothing else.

**No `unwrap()` or `expect()` anywhere**, tests included. Production code returns the error with
`?`, or turns a `None` into one with `ok_or`. Tests return `Result<(), Box<dyn std::error::Error>>`
and do the same: `let x = maybe.ok_or("x should be set")?;`. `assert!` and `assert_eq!` are fine.
There is no `#[expect]` exception for these two lints. They are `deny` rather than `forbid` only
because `#[tokio::test]` expands to an `allow` that `forbid` rejects; the leftovers grep in
section 6 catches an `#[expect]` for them.

```toml
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
all = { level = "deny", priority = -1 }
unwrap_used = "deny"                      # everywhere, tests too; return the error with `?`
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
unreachable = "deny"
indexing_slicing = "deny"                 # v[i] panics; use .get(i) and handle None
string_slice = "deny"                     # &s[a..b] panics inside a UTF-8 character
let_underscore_must_use = "deny"          # `let _ = save()` throws the error away
cast_possible_truncation = "deny"         # `as` silently truncates, wraps or loses sign;
cast_possible_wrap = "deny"               # use TryFrom and handle the error
cast_sign_loss = "deny"
cast_precision_loss = "deny"
wildcard_enum_match_arm = "deny"          # `_ =>` hides a new variant from the compiler
dbg_macro = "deny"
print_stdout = "deny"                     # log with `tracing`
print_stderr = "deny"
mem_forget = "deny"
exit = "deny"                             # return from main so destructors and shutdown run
allow_attributes = "deny"                 # use #[expect], which fails once it's no longer needed
allow_attributes_without_reason = "deny"

[profile.release]
overflow-checks = true                    # overflow panics (and becomes a 500) instead of wrapping
```

Turning any other lint off for a line takes
`#[expect(clippy::<lint>, reason = "<why this can't fail>")]` on the smallest item that needs it.
Each one is a question for the reviewer: list it in the PR.
Never relax a lint in `Cargo.toml` or `clippy.toml`, and never add `#![allow(...)]` to a crate.

**Errors and panics**

- Handlers return `Result<_, AppError>`. `AppError` is one `thiserror` enum per service with an
  `IntoResponse` impl that maps each variant to a status, a stable `code` and a human `message`,
  and logs the cause. Database and internal errors become a 500 with a generic message.
- Add context with `.map_err(|e| AppError::Db { op: "load order", source: e })` or the project's
  existing pattern. Don't return bare `?` from a repository when the caller can't tell which
  query failed.
- `anyhow` only in `main.rs` and one-off tools, never in a handler, service or repository.
- `main` returns `Result`; a missing env var is an error from config loading, not an `expect`.
- `tower_http::catch_panic::CatchPanicLayer` is on the router as the last line of defence, so a
  panic that slips past the lints becomes a logged 500 instead of a dropped connection.

**Input validation** (the general rules above apply; this is how in axum)

- Request structs derive `Deserialize` with `#[serde(deny_unknown_fields)]`. Domain types
  (`OrderId`, `Email`, `Money`) are built with `TryFrom<RequestStruct>` or a `parse` constructor
  that returns `Result`, so a value of that type is valid by construction. Fields of domain types
  are private.
- axum's built-in `Json`, `Path` and `Query` rejections reply in plain text. Wrap them (a custom
  extractor or `axum_extra::extract::WithRejection`) so every 400/422 has the same JSON shape
  as other errors and names the field.
- Body size: `DefaultBodyLimit::max(...)` on the router, set from a named constant; raise it
  only on the routes that need more.

**Types**

- Statuses and roles are enums with `serde` renames, not strings. Parse unknown strings with
  `FromStr` or `TryFrom` that returns an error. Match on our own enums without a `_` arm, so a
  new variant breaks the build everywhere it matters. To pick one variant out of another
  crate's enum (`sqlx::Error::RowNotFound`, `io::ErrorKind::NotFound`), use `if let` or
  `matches!`, which the lint allows.
- Money is `i64` minor units in a newtype, or `rust_decimal::Decimal`. Never `f32` or `f64`.
  Arithmetic on money uses `checked_add`, `checked_mul` and friends and returns an error on
  overflow.
- Numeric conversions use `TryFrom`/`try_into()`, never `as`.
- Structs that hold secrets or personal data don't derive `Debug`; implement it by hand with the
  field redacted, so `tracing` and error messages can't leak it.

**Async**

- Never block the runtime: no `std::fs`, `std::thread::sleep`, blocking HTTP clients or heavy
  CPU work in async code. Use `tokio::fs`, `tokio::time::sleep`, or
  `tokio::task::spawn_blocking`.
- Never hold a `std::sync::Mutex` guard across `.await` (`clippy::await_holding_lock` catches
  it). Prefer passing data over sharing it; when it must be shared, keep the lock scope tiny.
- Every `tokio::spawn` has an owner: keep the `JoinHandle` (or use a `JoinSet`) and log its
  error. No fire-and-forget tasks in request paths; slow or retried work goes through the queue
  if the project has one.
- A handler's future is dropped when the client disconnects or a timeout fires, so it can stop
  at any `.await`. Writes that must happen together go in one `sqlx` transaction (rolled back on
  drop), never as separate statements.

**Timeouts and shutdown** (Rust has no `context.Context`; these replace it)

- `tower_http::timeout::TimeoutLayer` on the router, with a named constant.
- The `sqlx` pool sets `acquire_timeout`, and connections set Postgres `statement_timeout`.
- One shared `reqwest::Client` built with `.timeout()` and `.connect_timeout()`, held in
  `AppState`. Never `reqwest::get`.
- `axum::serve(...).with_graceful_shutdown(...)` waits for SIGTERM and Ctrl-C.

**Database**

- `sqlx::query!` / `query_as!` (checked against the schema at compile time, with `.sqlx/`
  committed for offline builds) or `sqlx::query` with `.bind()`. Never `format!` a value into
  SQL. Dynamic filters use `QueryBuilder::push_bind`.
- Migrations live in `migrations/` and run with `sqlx migrate`, or the project's existing tool.

**State and structure**

- Shared state is `State<AppState>`, built in `main` and passed in. No `static mut`, and no
  `static` holding a `Mutex`, `RwLock` or `OnceLock` of mutable data.
- Logging is `tracing` with fields. Use `#[instrument(skip_all, fields(order_id = %id))]` and name
  the fields you log, so arguments holding personal data aren't recorded by default.
- No trait unless it has two implementations or is the seam for a test fake, no `dyn Trait` or
  generic parameter where a concrete type works, and no `macro_rules!` in application code
  (LOOPS III).
- Keep crates few. A new crate, or a new feature flag on an existing one, needs a developer's
  approval (LOOPS VIII). `Cargo.lock` is committed.

### Frontend conventions

- Import components from `@algorisys/zen-ui-solid`. Use zen-ui tokens for colour, spacing and
  type, never raw values.
- Pick the input that fits the data, so the control itself blocks wrong values. A number gets a
  numeric input that won't accept letters, a date gets a date picker, a fixed list gets a select
  or radio group, a yes/no gets a checkbox or switch, an amount gets a money input in minor units.
  Set the matching limits on it (min, max, step, max length). A plain text box is only for free
  text.
- Data fetching goes through one API client module. No `fetch` calls scattered in components.
- Every screen handles loading, empty, error and permission-denied states.
- Forms validate on the client for convenience and on the server for real. API responses are
  checked before use; a missing or malformed field shows the error state, not a blank or `NaN`.
- Components are plain functions with props. No component factories, HOC chains or custom
  state frameworks; use Solid signals and stores directly.
- Route paths, API error codes and status values the UI branches on are named constants or
  union types defined once, not string literals repeated across components.

---

## 3. The workflow: spec, tests, code

Follow LOOPS XI to XIII exactly. In short:

1. **Spec.** Write `docs/specs/<area>/<feature>.md` with a person, using the template below.
   **Stop** until a person sets `Status: Agreed`. If the feature touches auth, personal data,
   money, a public API or a schema, run `/threat-model` on it before asking for agreement.
2. **Tests.** One or more tests per numbered rule, named after the rule ID. Run them, show
   they fail for the right reason, commit as `test: <feature>`.
3. **Code.** The least code that turns them green. Refactor on green. Commit as
   `impl: <feature>`.
4. **Gates.** Run everything in section 6. Then run the skills in section 5.
5. **PR.** Open it against `dev` with the PR template filled in. A developer reviews and merges.
   Agents never merge their own PRs and never push to `dev` or `main`.

### Spec template

```markdown
# <Feature name>

Status: Draft | Agreed | Implemented
Owner: <person>    Reviewer (developer): <person>

## Purpose
One paragraph: who needs this and why.

## Scope
In: ...
Out: ...

## Interface
Endpoints (method, path, request, response, error codes), screens, events, or report columns.

## Rules
- <AREA>-01: <one testable behaviour, with exact inputs and expected result>
- <AREA>-02: <error case>
- <AREA>-03: <edge case: empty / duplicate / limit / no permission>

## Input validation
| Field | Type | Required | Limits / format | Error when invalid |
|---|---|---|---|---|
| email | string | yes | valid email, max 254 | 422 "email is not a valid address" |

## Data
Tables read and written, migrations needed, personal data involved, money involved,
external systems called, cache keys, queues.

## Oracle
A known-correct source to compare against (old system, finance spreadsheet, existing report),
or "none".

## Architecture
Link to the YappyDraw diagram: docs/architecture/<name>.ysl

## Open questions
```

---

## 4. Architecture diagrams

All architecture diagrams are YappyDraw diagrams, kept **as source in the repo** so agents can
read and update them and reviewers can diff them:

- Source: `docs/architecture/<name>.ysl` (YappyDraw DSL). Example:

  ```
  ---
  title: Orders service
  layout: tree-down
  ---
  user [user] "Customer"
  web [browser] "SolidJS app"
  api [microservice] "orders-api (Go/Fiber)"
  db [db] "Postgres"
  cache [db] "Redis"
  mq [queue] "RabbitMQ: order.created"
  user -> web
  web -> api "HTTPS"
  api -> db
  api -> cache "read-through"
  api -> mq "publish"
  ```

  Shapes for infrastructure: `user`, `browser`, `microservice`, `server`, `api-gateway`, `lb`,
  `db`, `queue`, `cdn`, `event-bus`, `firewall`. More examples in the YappyDraw repo under
  `examples/dsl/`.

- Open or edit it at yappydraw.com (import the `.ysl`), or render it in code with the npm
  package: `import { Yappy, toSVG } from '@algorisys/yappydraw'`.
- When a change adds or removes a service, database, queue, cache or external call, update the
  diagram **in the same PR**. A PR that changes architecture without changing the diagram is
  incomplete.

---

## 5. Skills (algorisys-oss/skills)

Install once per machine:

```bash
git clone https://github.com/algorisys-oss/skills ~/algorisys-skills
~/algorisys-skills/install.sh          # symlinks every skill into ~/.claude/skills
```

Agents without a skills system: read `~/algorisys-skills/<skill>/SKILL.md` and follow it.

Run these **before opening a PR**, on the changed code. They report by default. Fix what they
find, or list each finding you didn't fix in the PR with a reason.

| When the change... | Run |
|---|---|
| touches any handler, input, auth, file upload, database query or HTML output | `/owasp` |
| touches personal data, logs, analytics events or API responses with user data | `/pii-guard` |
| touches amounts, balances, payments, invoices or rounding | `/money-safety` |
| touches sensitive actions (money, roles, approvals, data export, login) | `/audit-trail` |
| calls an external API, a cache, a queue or a webhook | `/resilience` |
| is a new feature touching auth, personal data, money or a public API (at spec stage) | `/threat-model <feature>` |
| touches regulated data (cards, KYC, financial records) | `/regtech` |
| touches Rust code | `/rust-idioms` |
| touches Go code | `/go-idioms` |
| changes UI | `/ui-craft` |
| is a release | `/sec-sweep` (runs the security skills together and produces one report) |

---

## 6. Definition of done: the gates

Nothing is done until every command below passes **and you have shown the output**. Never skip,
disable, `t.Skip()`, `.skip`, `#[ignore]`, or delete a failing test or lint rule to get a gate green. If a gate
fails and you can't fix it, stop and report it verbatim.

```bash
# Backend, Rust (run in backend/)
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo deny check             # if deny.toml exists

# Backend, Go
gofmt -l backend/            # must print nothing
go vet ./...
golangci-lint run            # v2, with .golangci.yml from this repo; also checks gofmt and goimports
go test -race ./...

# Migrations (if the project has them): must apply cleanly to an empty database
make db-reset && make migrate   # or the project's equivalent (see "This project")

# Frontend
npm run typecheck
npm test
npm run build

# Leftovers
grep -rnE "TODO|FIXME|HACK|XXX|PLACEHOLDER|not implemented|todo!|unimplemented!|dbg!" <changed files>   # must be empty
grep -rnE "clippy::(unwrap_used|expect_used)|allow-(unwrap|expect)-in-tests|(unwrap|expect)_used *= *\"(allow|warn)\"" \
  <changed .rs files, Cargo.toml, clippy.toml>                                                  # must be empty
```

Plus:

- [ ] Every rule in the spec has a test, and the spec status is `Implemented`.
- [ ] Every new input is validated before use, with a test for each way it can be invalid.
- [ ] No new interface, layer, generic helper or config option that the spec didn't need.
- [ ] Relevant skills from section 5 were run; findings fixed or listed in the PR.
- [ ] Diagram updated if the architecture changed.
- [ ] `CHANGELOG.md` updated for functional changes. `HANDOFF.md` updated.
- [ ] No new dependency without a developer's approval recorded in the PR.
- [ ] No secrets, `.env` files, personal data or real customer data in the diff.

CI runs the same gates. If CI and your local run disagree, CI is right.

---

## 7. Stop and get a developer

Stop and hand over to a developer (label the PR `needs-dev-review` and explain in plain words)
before you:

- change authentication, authorisation, roles or permissions
- write or change a migration that drops, renames or retypes anything holding data
- change money calculations, payment flows or anything financial
- add a dependency, a new service, a queue, a cache or an external integration
- change a public API or an event/message format other systems consume
- change CI, deployment, infrastructure, Dockerfiles or environment config
- write `unsafe` Rust, or add an `#[expect]` for a denied lint outside tests (list each one in
  the PR with its reason). `unwrap_used` and `expect_used` take no `#[expect]`, in tests either
- add a `//nolint` in Go outside tests (list each one in the PR with its reason)
- delete data, force-push, rewrite history or touch any shared environment

Never, for anyone:

- connect to production, or use production data or credentials
- commit secrets, or print them to the terminal
- push to `dev` or `main`, merge your own PR, deploy or publish
- disable a test, a lint rule, a security check or CI to get a change through

---

## 8. Data and analytics work

For BI and analytics colleagues building reports, dashboards and data features:

- Work against the dev database or an anonymised copy, with a **read-only** role unless the spec
  says the feature writes data.
- Reusable report logic goes in a database view or a repository function with tests, not copied
  into several screens.
- Every number on a report needs an oracle test (LOOPS XVII): a fixed dataset and the expected
  totals, ideally checked against the spreadsheet or report people trust today.
- Name the time zone and the date boundary in the spec ("orders created 00:00 to 23:59 IST,
  inclusive"). Off-by-one-day is the most common report bug.
- Aggregate before showing. Never expose row-level personal data in a dashboard unless the spec
  says who may see it and the endpoint checks it.
- Heavy queries: check the query plan on realistic data volumes (`EXPLAIN ANALYZE` in Postgres,
  `explain()` in MongoDB) and add indexes through a migration, not by hand.

---

## 9. Commits and PRs

- Branches: `dev` is the integration branch and `main` is what we release. Neither takes direct
  commits.
- Start every branch from the latest `dev`: `feat/<feature>`, `fix/<issue>`, `docs/<topic>`,
  `chore/<topic>`. Open the PR against `dev`, never `main`.
- Only `dev` merges into `main`, through a release PR that a developer opens and approves.
- Commits: `spec:`, `test:`, `impl:`, `fix:`, `docs:`, `chore:` (LOOPS XIII). Messages say why
  and follow LOOPS XXIX (no status narration, no AI attribution).
- PR description: link to the spec, what changed, how it was tested (paste the gate output
  summary), skills run and findings, anything a reviewer should look at first, and whether the
  author is a developer.
- Small PRs. One feature per PR.

---

## This project

*Fill in per repo. Keep it short and factual. Facts above this line don't need repeating.*

- **What it is:** <one paragraph>
- **Owner / developer reviewers:** <names>
- **Backend:** <Rust + axum | Go + Fiber> (per service, if there are several)
- **Run locally:** <commands, e.g. `docker compose up -d && make dev`>
- **Reset and migrate DB:** <commands>
- **Merge exception (added 2026-11-26):** Rajesh Pillai (`rajeshpillai`) is the only developer.
  While that's true, an agent may merge its own PR into `dev`, and release `dev` into `main`,
  when Rajesh says so in the session. This overrides §3 step 5, §7 and LOOPS XXX for merging only;
  every other rule still applies. Remove this line when a second developer joins.
- **Data stores:** database <e.g. PostgreSQL>, cache <Redis / none> (key prefixes: ...), queue
  <RabbitMQ / none> (queues: ...)
- **Architecture diagram:** `docs/architecture/<name>.ysl`
- **Domain rules agents keep getting wrong:** <add one line per real failure, with the date>
