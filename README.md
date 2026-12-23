# dev-exp

How we build software with coding agents at Algorisys. Copy these files into a repo's root and
fill in the **This project** section at the bottom of `AGENTS.md`.

| File | What it's for |
|---|---|
| [`AGENTS.md`](AGENTS.md) | The company standard for any agent (Claude Code, Codex, Cursor, Copilot): our stack (Rust + axum or Go + Fiber, picked per service, SolidJS + zen-ui, YappyDraw diagrams, and per-project data stores with Postgres, Redis and RabbitMQ as the defaults), the spec → tests → code workflow, the gates that define "done", and when to stop and get a developer. |
| [`LOOPS.md`](LOOPS.md) | How we work: 39 rules covering scope, test-driven development, defensive programming, simple abstractions, production readiness and review. |
| [`CLAUDE.md`](CLAUDE.md) | A shim so Claude Code loads `AGENTS.md`, `LOOPS.md` and `HANDOFF.md`. |
| [`HANDOFF.md`](HANDOFF.md) | Template for where the last session stopped (LOOPS XXXV). `CLAUDE.md` loads it, so every repo needs one. |
| [`clippy.toml`](clippy.toml) | Rust repos only. Goes next to the workspace `Cargo.toml`, together with the lint block in `AGENTS.md`, so `unwrap()`, `expect()`, `panic!`, `as` casts and the like fail the build. Tests may index and print, nothing more. |
| [`.golangci.yml`](.golangci.yml) | Go repos only. Goes next to `go.mod`, for golangci-lint v2, so ignored errors, `%v` instead of `%w`, `panic`, `http.Get`, calls without a context, `init()`, package-level state and the like fail the lint. |

Everyone builds with agents here, including colleagues who aren't developers. These files are
written so the agent does the explaining and the gates do the judging, and a developer always
reviews before anything merges.

Security, privacy and money checks come from [algorisys-oss/skills](https://github.com/algorisys-oss/skills).
