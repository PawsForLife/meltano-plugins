---
name: testing-standards
description: Pet Circle DNA testing standards for any language. Use before writing, changing or reviewing tests, mocks, fixtures or golden files, when deciding what to test, or when a test calls a real or fake external service. Covers pytest and TypeScript test suites.
---

# Testing standards

The rules every test suite follows, whatever the language. Apply every rule to each test you write or change; the work is done when each new or changed test satisfies all of them.

Language specifics load on demand:

- **Python / pytest:** read [`references/python.md`](references/python.md).
- **TypeScript (Jest, Vitest):** read [`references/typescript.md`](references/typescript.md).
- **Good and bad test examples:** read [`references/examples.md`](references/examples.md) when shaping a test or judging one in review.

The red-green loop itself (vertical slices, red before green) is the `tdd` skill's; this skill decides what each test in that loop looks like.

## The repo's standards come first

Before writing or reviewing a test, read the repo's own testing rules and its established patterns:
- its `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` or testing docs;
- its lint and test config (e.g. file naming and location rules);
- the existing tests beside the code you're changing.

Where the repo sets a rule or a clear, consistent pattern for what to test (or not test) and how, that rule wins over this skill. For example, Atlas tests behaviour contracts and has no tests of rendered UI output. Apply this skill's rules wherever the repo is silent. This step is done when you can name the repo rules and patterns that apply to the test in front of you, or confirm the repo has none.

## What to test

- **Our logic only.** Test the behaviour our code adds: its decisions, mappings, rendering and error handling. Third-party behaviour (a library populating fields, a client retrying, pydantic or zod validating) is the library's job.
- **Each function's own logic.** A function's tests cover only the decisions that function makes itself; the functions it calls carry their own tests, so a caller's test never re-proves them or feeds them extra values to cover their paths. A path that only hands off to a called function needs no test, and a function that only passes values between other functions, adding no decision of its own, needs no test. For `if (branched) return "branched"; return alwaysSayBoo(branched)`, the one test is that it returns "branched" when `branched` is true; `alwaysSayBoo`'s own tests cover the rest.
- **Validation failures, not validation.** When an interface schema or contract (zod, pydantic, a published contract) already checks the data, the check itself needs no test. Test our code's handling of the failure result, and only when that handling applies logic (maps it to a user message, falls back, recovers); handling that just raises or passes the validation result on needs no test.
- **At seams.** A seam is the public boundary where behaviour is observable without reaching inside (a function's signature, an endpoint, a CLI). Name the seams under test before writing; when which seam to test is a real choice, confirm it with the user. Effort goes to critical paths and complex logic, not every edge case.
- **Black box.** Verify behaviour through the public interface: assert results, and the external actions recorded by mocks at the boundary. A test that breaks on a refactor that kept behaviour is wrong. Black box limits what a test asserts, not how tests are planned: read the internals to find which decisions are the function's own, then test only those through the public interface.
- **No app-boot tests.** Never boot the whole app in-process and drive it over HTTP to test our logic (e.g. Nest `createTestingModule` / `createTestApp` with `supertest`): it is slow and tests the framework's wiring and every layer at once instead of the one function under test. Call the function, controller method or filter directly with fakes at the boundary. Data team (DNA) projects never use this pattern; elsewhere use it only when the repo's own testing rules explicitly require it.
- **Reads like a specification.** The name states the behaviour (WHAT), never the mechanism (HOW): "createUser makes the user retrievable", not "createUser calls repository.save". One logical assertion per test; one whole-output comparison counts as one.
- **Deterministic.** A test with no external calls never times out. A timeout means the test or the component is wrong: find and profile the cause, leaving timeouts, worker counts and the runner as they are.

## Mocks and dependency injection

- **Inject every non-deterministic dependency** (API clients, storage, clocks, randomness). The entry point (endpoint, CLI, job, app wiring) creates the real client and passes it in. A client parameter is always required; a function never falls back to creating its own.
- **Recording mocks.** A mock client stores what it was sent; the test asserts on that record and on the result.
- **Mock at the boundary only:** external APIs, cloud services, storage, time and randomness. Our own modules and internal collaborators run for real.
- **Narrow, per-operation interfaces.** Give each boundary an SDK-style interface with one function per operation (`getUser`, `createOrder`) rather than one generic `fetch(endpoint, options)`, so each mock returns one shape with no conditional logic.

## Validation tests versus regression tests

A **validation test** proves an assumption about something outside our code: an external API's schema or behaviour, a library's retries or error handling, a service, an end-to-end pipeline. It runs against the real thing, its official emulator, or a fake server, and it is a development step.

1. **Validate during development.** Prove how the boundary behaves for every case our code handles (success, errors, outages, edge-case responses) with one-off validation runs, kept in their own validation folder apart from the unit tests (layout per language in the references).
2. **Solidify the interface.** Fix the narrowest interface our code uses at that boundary, and inject it.
3. **Encode the proven behaviour in the mock**, and unit-test our logic over it. These unit tests are the regression suite.
4. **Retire the validation.** Delete the validation scripts and specs, and record in the PR description what was validated and how.

The committed suite and every gate (pre-commit, CI) stay offline: they call no live API, emulator, fake server or deployed service. The one exception is a check that our models adhere to their published interface contracts (data-contract-central). Trust the mocks once they match the proven behaviour; re-prove only when something is clearly wrong with them.

## Expected output

- **Golden files only where output is compared.** When a test checks rendered output, compare the whole of it against one stored expected file, never substrings or field-by-field picks. A test that checks a decision, a return value or a call (not rendered output) gets no input or output files: build its input inline. Never create an input/output file pair per case; cases that differ by a value or two share one input built in the test and vary it with `parametrize` (or the language's equivalent). Layout per language is in the references.
- **Independent expected values.** Expected values come from a known-good literal, a worked example or the spec, never recomputed the way the code computes them.

## Anti-patterns

Each of these makes a test pass while the code is wrong, or fail while the code is right:

- **Implementation-coupled:** mocks our own collaborators, tests private methods, asserts on internal call counts or order, or verifies through a side channel (querying the database instead of reading back through the interface). The tell: it breaks on a refactor that kept behaviour.
- **Tautological:** the expected value is recomputed the way the code computes it, so the test passes by construction.
- **Third-party:** asserts what a library or framework does rather than what our code does with it.
- **Validation kept as regression:** a spec that proves an external boundary (above) left in the suite.

## Clean output

A passing run prints no unexplained ERROR or WARN output. When a test deliberately drives an error path, inject a capturing logger the same way as a mock client, assert the expected entry and its fields, and keep it off the console. An error logged when the test did not intend one is a defect: fix its cause and make that failure fail the test.

## The gate

Tests, linting and type checks run as the repo's pre-commit hooks, installed in every clone and run on every commit; a failing hook is fixed, never skipped. A DNA repo whose hooks lack any of the three gets that coverage as its own commit before other work (copy a sibling repo on the same stack).
