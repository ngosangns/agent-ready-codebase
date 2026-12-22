---
name: agent-ready-codebase
description: "Audit or prepare a repository so coding agents work reliably across the seven software-factory layers: codebase shape, static analysis, testing, formal methods, runtime safeguards, feedback loops, and agent judgment. Use when asked whether a repo is agent-ready, when different agents or models make the same avoidable mistakes, when comparing repos for agent readiness, or when a team relies on orchestration instead of engineering controls. Triggers: agent-ready codebase, software factory layers, codebase readiness audit, agent-friendly repo, harden repo for coding agents, technical layer audit."
---

# Agent-Readable Codebase

Check whether the repository itself makes agent work correct and repeatable.
Model or agent swaps help only after deterministic checks exist.
This skill audits seven layers and returns a prioritized fix plan.
It does not replace `poteto-mode` for how to execute work, or `codebase-systems-audit` for concrete correctness defects in concurrency, async code, resilience, state, and domain boundaries.

## Ground rules

- Ground every finding in a command output or a `file:line` citation. Mark any unrun claim as inferred and give the command.
- Audit first. Fix only when the user asks. If asked to fix, do P0 first, one layer per change, and verify with that layer's command.
- Reuse the repo's existing tools and commands. Do not add a second toolchain.
- Every recommendation must name the command that proves it and the failure it prevents.
- Stop at the "good enough" criteria below. Do not build factory ceremony.
- Use `poteto-mode` to run changes and verification. Use this skill only for the seven-layer baseline audit.

## Audit workflow

1. Inventory the repo: manifests, lockfiles, README, CONTRIBUTING, agent rules, CI config, test config, lint/type config, container or sandbox config. Record exact commands.
2. Run the baseline from a clean checkout: frozen install, type check, lint, unit tests, integration or E2E tests, build. Record pass/fail, duration, and skipped checks.
3. Score each of the seven layers `PASS`, `PARTIAL`, or `MISSING`. Cite evidence and name one missing signal per non-passing layer.
4. Write the report and the P0/P1/P2 fix table. Each item needs the smallest fix and its verification command.
5. Re-run the specific check behind every finding. Do not trust README, docs, or an agent's self-report.

## The seven layers

### 1. Codebase Shape

Questions:
- Can a new agent find entry points, owning modules, and the data model from the tree and README in under 10 minutes?
- Are modules separated by domain and dependency direction, or does everything import everything?
- Does the compiler enforce boundary types (strict mode, no implicit `any`, no unchecked casts)?
- Do dead code, unused exports, deprecated aliases, and old API paths still exist?
- Does each piece of state have one owner and one source of truth?

Missing signals:
- No module map or README entry; circular or bidirectional imports; strict mode off; unused exports; legacy API with no callers; compatibility shims kept "just in case"; large files mixing unrelated concerns.

Good enough:
- One module map; strict types at boundaries; one owner per state; dead APIs deleted in one wave; a new file has an obvious owner module.

Verify:
- Run the type-check/build command.
- Run the repo's dead-code tool if present (`knip`, `ts-prune`, `vulture`, `deadcode`, `staticcheck`).
- Check import cycles or boundaries (`madge`, `dependency-cruiser`, compiler lint, or a `rg` import audit).

### 2. Static Analysis

Questions:
- Does one command run type check, lint, import/export checks, and format check?
- Does CI run that command on every PR and fail closed on errors and soft-failed checks?
- Are generated, vendored, and migration paths excluded explicitly?
- Do rules catch recurring agent mistakes: unused imports, implicit `any`, unsafe casts, missing `await`, unhandled promises, forbidden imports?

Missing signals:
- Lint or type check exists only in the editor; warnings allowed; no config; no import-boundary rule; no aggregate check script; CI skips checks or passes when a check is missing.

Good enough:
- One deterministic `check` command; CI requires it; errors block merge; warnings fixed or explicitly suppressed with a reason; generated paths excluded deliberately.

Verify:
- Run the command from a clean install.
- Introduce one type or import violation, confirm non-zero exit, then revert.
- Confirm the CI check is required and a missing check fails, not passes.

### 3. Testing

Questions:
- Which user-visible behavior is covered by integration tests, not only unit tests?
- Is there an E2E or scripted harness test for the critical user path?
- Do tests assert observable behavior instead of internals?
- Do parsers, protocols, state machines, money, date, and normalization logic have property-based or fuzz tests?
- When was the suite last proven able to catch a bug (mutation testing or a seeded fault)?
- Does a bug fix reproduce the failure before the fix?

Missing signals:
- Tests only exercise mocks; no integration config; no E2E path; coverage target without behavior assertions; network/time/order-dependent tests; permanently quarantined flakes; no fuzz or property test for untrusted input; mutation testing absent on critical packages.

Good enough:
- Unit tests for rules; integration tests at every store, queue, and API boundary; one E2E or scripted path per critical flow; property or fuzz test for the highest-risk pure component or parser; a seeded fault is caught; tests run in CI.

Verify:
- Run the test command.
- Seed a small fault in a scratch copy and confirm a test fails.
- Run the repo's fuzz/property command with a time limit where present.
- Run mutation testing on one critical package only if the tool already exists.

### 4. Formal Methods

Questions:
- Is there a promise where a break harms users, tests rarely reach the bad case, and the state space is small enough to model or verify?
- Does it involve concurrency, retries, ordering, state machines, parsers, unsafe memory, or access control?
- Is there a checked invariant with a runnable command, stated bounds, and a recorded sync commit?
- Has the check been shown to fail on a deliberately broken variant?

Missing signals:
- Invariant exists only in comments; no model or verifier; a model never fails on a seeded break; no scope or sync record; the check cannot run in one command.

Good enough:
- One or two highest-cost invariants are checked; the property is stated in plain words; one command reruns it; the check can fail; scope and bounds are documented; drift is checked after covered code changes. Not every module.

Verify:
- Run the formal check.
- Seed a break in the modeled code or model and confirm a counterexample or failure.
- Confirm the coverage record and sync commit match current code.

Hand off:
- Use `create-formal-verification-skill` to generate project-local verification.
- Use `maintain-formal-verification-skill` when covered code changed.
- Use `statechart` to present TLA+ results and counterexample paths.
- If no target is justified, say so and use property or fuzz tests instead.

### 5. Runtime

Questions:
- Are critical invariants asserted or enforced at runtime, not only in comments and happy-path tests?
- Does a bad state fail fast with state, IDs, and operation context?
- Are logs, metrics, and traces structured on critical paths and errors?
- Can a risky change be disabled without redeploy (feature flag) and rolled out gradually (canary)?
- Is there a simulation or replay path for critical failure scenarios?

Missing signals:
- Invariant only in comments; assertions stripped with no production equivalent; catch-all error swallowing; logs without request or job IDs; no alert or metric on a critical flow; no flag or rollback path; no way to replay production state.

Good enough:
- Critical invariants enforced in code and storage constraints where applicable; structured logs at boundaries with IDs; one observable signal per critical flow; risky changes have a flag or staged rollout and rollback; critical workflows have a simulation or replay check.

Verify:
- Trigger an invariant violation in a test and confirm fast failure with context.
- Send a failing request and confirm logs or traces carry identifiers.
- Toggle the flag off and confirm the feature is disabled without deploy.
- Run the rollback or canary check documented for the repo.

Hand off:
- Use `codebase-systems-audit` for concrete concurrency, resilience, state, and boundary defects.
- Use `principle-make-operations-idempotent` and `principle-fix-root-causes` for guards and convergence.

### 6. Feedback Loop

Questions:
- Does one documented command run install, check, test, and build from a clean checkout?
- Are dependencies locked and installs reproducible with a frozen lockfile?
- Does CI run the same commands locally and fail closed on missing or soft-failed checks?
- Can an agent run checks in an isolated sandbox with bounded network, filesystem, CPU, memory, and time?
- Does someone other than the author verify the real artifact?
- Is there an eval or benchmark harness for prompt, skill, or model changes?

Missing signals:
- Setup works only on one machine; floating dependency versions; no lockfile; CI differs from local; skipped checks reported green; the author edits tests or checks to pass; agent self-certifies done; no logs or artifacts of the run; no sandbox; no eval harness.

Good enough:
- One bootstrap command from a clean checkout; frozen lockfile; CI runs the same check and blocks failures; a missing or disabled check fails; agent checks run in a sandbox or isolated workspace; an independent verifier checks the real artifact; agent configuration changes have a scripted or blinded eval; results are stored as artifacts.

Verify:
- Clone fresh and run the documented commands.
- Break a check and confirm CI fails.
- Run checks with network disabled or bounded sandbox and confirm the agent can still verify work.
- Record the verifier identity and artifact paths.
- Run one eval against a baseline and compare results.

Hand off:
- Use `poteto-mode` shipping, autopilot, and eval playbooks for independent verification and blinded evals.
- Use `scripts/watch-pr/watch-pr` in poteto-mode for fail-closed CI status when the repo uses GitHub PRs.
- Use `security-audit` sandbox rules before running untrusted target code.

### 7. Agent Judgment

Questions:
- Do rules and skills state goals and constraints without repeating what a machine check enforces?
- Is there a short repo guidance file with build/check commands, an architecture map, and hard boundaries?
- Do reviews cover intent, design, security, and tradeoffs that machines cannot verify?
- Are bot and reviewer comments checked against the code before applying?
- Does a repeated correction become a lint, test, or check instead of another paragraph?

Missing signals:
- Huge prompt or rule file repeating style and test steps; no command list; rules contradict code; review only checks formatting; bot comments applied blindly; the same mistake is corrected in prose twice.

Good enough:
- A short `AGENTS.md`, `CLAUDE.md`, or equivalent states commands and non-negotiable boundaries; rules point to checks; judgment-heavy changes get independent review; product and security decisions are recorded; repeated mistakes become checks or examples.

Verify:
- Map each rule in the guidance file to either a runnable command or a named human judgment.
- Run every command the guidance file lists.
- Sample recent review comments and check that findings were verified and recurring issues gained a check.

Hand off:
- Use `open-code-review` or `open-code-review-delegate` for verified review, `security-audit` for security review, and `poteto-mode` playbooks for execution style.

## Priority table

| Layer | P0: fix now | P1: fix next | P2: defer until measured pain |
|---|---|---|---|
| 1 Shape | No clean type/build; unclear owner for core state; dead legacy API still called | Circular imports; unused exports; obsolete aliases | Broad module reorg; doc polish |
| 2 Static | No lint/type check command or CI gate; warnings ignored | Import-boundary rule; unsafe-cast/await checks | New rule packs; format churn |
| 3 Testing | No runnable test for the core flow; tests only mocks | Integration/E2E on one critical path; property/fuzz on parser or state; seeded-fault check | Repo-wide mutation testing; coverage percentage target |
| 4 Formal | Critical concurrency or ordering invariant has no check | One runnable model-checked invariant with a counterexample proof | Proofs beyond stated bounds; noncritical modules |
| 5 Runtime | Swallowed errors; critical invariant only in a comment | Boundary assertions; structured IDs; flag and rollback for risky changes | Full observability stack; simulation for every flow |
| 6 Feedback | Setup fails on clean checkout; CI missing or passes with skipped checks; author self-certifies | Independent verifier; sandboxed checks; eval harness for agent config | Build-cache optimization; multi-repo caching |
| 7 Judgment | No repo guidance with commands; bot comments applied blindly | Review rules for uncheckable decisions; repeated corrections become checks | More prose rules or skills |

For each P0/P1 item, record: current evidence command and result, smallest fix, verification command, expected result, and owner. Do not create a P2 item without a measured cost or incident.

## Guardrails

- Do not add formal verification where a cheaper test catches the failure. One P0 invariant at a time.
- Do not make fuzzing or mutation testing a repo-wide gate. Scope them to parsers, state machines, money, protocol, and unsafe code.
- Do not chase a coverage percentage. Prove a seeded bug fails a test.
- Do not build a custom check or CI framework. Use existing tooling and manifest scripts.
- Do not add runtime flags or tracing to trivial paths. Cover critical flows only.
- Do not write a long prompt rule for a rule that lint, types, or tests can enforce.
- Do not restructure the repo and the toolchain in one pass. Ship the smallest change that creates a verifiable check.
- Delete dead code and legacy APIs instead of adding compatibility layers.
- If a layer already passes, leave it alone.

## Output

Write a report with:

1. Summary table: `Layer | Verdict | Evidence (command or file:line) | Missing signal | Next fix`.
2. P0/P1 list with verification command and expected result for each item.
3. Passing layers and checks already run, with their outputs.
4. Open assumptions and unverified items.

Use `PASS`, `PARTIAL`, or `MISSING` only. No recommendation without a verification command.
