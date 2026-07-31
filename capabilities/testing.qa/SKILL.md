---
id: testing.qa
kind: capability
name: testing-qa
description: "Comprehensive testing and QA workflow covering unit testing, integration testing, E2E testing, browser automation, and quality assurance."
requiresTools: []
requiresIntegrations: []
source: https://github.com/christophacham/agent-skills-library/tree/main/skills/automation/testing-qa
author: christophacham
imported: 2026-07-24
---

<!-- Adapted for Cortex from the upstream skill named in `source:` above. Licence and attribution: see NOTICE. -->

# Testing and QA

## Overview

A comprehensive testing and quality-assurance workflow covering unit tests,
integration tests, E2E tests, browser automation, and quality gates for
production-ready software.

Nothing here delegates to another skill. Each phase below is work you do
directly in the target repository, using the file, shell, and browser access you
already have. Skip phases that do not apply — a library with no UI has no E2E or
browser phase.

## When to Use This Workflow

Use this workflow when:
- Setting up testing infrastructure
- Writing unit and integration tests
- Implementing E2E tests
- Automating browser testing
- Establishing quality gates
- Performing code review

## Workflow Phases

### Phase 1: Test Strategy

1. Read the repo first: languages, existing test directories, test runner
   config, and how CI invokes tests. Match what is already there rather than
   introducing a second framework.
2. Decide the mix using the pyramid below, and write down what each level is
   responsible for proving.
3. Pick the frameworks. If none exist, use the ecosystem default (Vitest or Jest
   for TypeScript/JavaScript, pytest for Python, `go test` for Go, JUnit for
   Java) and say why.
4. Set up the test infrastructure: directory layout, naming convention, fixture
   location, and a single command that runs everything.
5. Wire that one command into CI so it runs on every push.

**Output:** a short test plan — mix, frameworks, the one command, and what is
deliberately not tested.

### Phase 2: Unit Testing

1. Write unit tests for the pure logic: branches, boundaries, error paths.
   Prefer tests that fail for exactly one reason.
2. Put fixtures and factories in one place; do not build test data inline in
   every test.
3. Mock only what crosses a process boundary (network, clock, filesystem,
   randomness). Mocking your own modules usually means the seam is in the wrong
   place.
4. Measure coverage, and read the uncovered lines rather than chasing the
   number.
5. Confirm CI runs them and fails the build when they fail.

### Phase 3: Integration Testing

1. Identify the real seams — module to database, service to service, handler to
   queue — and test those, not the mocks.
2. Set up a real test database or a container, seeded and torn down per run.
   An in-memory substitute that behaves differently from production is worse
   than no test.
3. Mock third-party APIs at the HTTP layer (a recorded fixture or a local stub
   server) so the suite runs offline and deterministically.
4. Test the interaction contract: status codes, error shapes, retries, timeouts.
5. Verify data actually lands — read it back after writing it.

### Phase 4: E2E Testing

1. List the handful of user journeys that must never break (sign-in, checkout,
   the core create/read path). E2E covers those and little else.
2. Write the scripts against user-visible behaviour — roles, labels, and text —
   not CSS selectors or DOM structure.
3. Give each test its own data and its own account. Shared state is the main
   source of flakiness.
4. Run in parallel and set explicit timeouts; quarantine a flaky test rather
   than retrying it silently.
5. Add visual regression only for pages where layout itself is the product.

### Phase 5: Browser Automation

1. Drive the browser inline with whatever browser tooling you have available —
   no separate browser-automation capability ships in this repo.
2. Run headless in CI, headed locally when debugging.
3. Capture a screenshot and the console log on every failure; that is usually
   the whole diagnosis.
4. Test the responsive breakpoints the design actually defines, not an
   arbitrary set of widths.
5. Keep artefacts (screenshots, traces, videos) attached to the CI run.

### Phase 6: Performance Testing

1. Set a budget before measuring — target latency, throughput, and the
   percentile you care about (p95 or p99, not the mean).
2. Load-test the endpoints that matter with a realistic mix and realistic data
   volume.
3. Measure against the budget and record the numbers so later runs are
   comparable.
4. Profile before optimising: find where the time actually goes.
5. Re-measure after each change and keep the ones that moved the number.

### Phase 7: Code Review

1. Review the diff directly against the project's conventions and the PR
   description — no separate code-review capability ships in this repo.
2. Check correctness first: does each changed branch do what the description
   claims, and what happens on the error path?
3. Look for the bug classes static analysis misses — off-by-one, unchecked
   nulls, swallowed exceptions, races, and changes that silently alter
   behaviour for existing callers.
4. Check security explicitly: injection, authorisation on every new endpoint,
   secrets in the diff, unvalidated input crossing a trust boundary. Run the
   repo's own scanner if it has one.
5. State clearly what you verified and what you did not.

### Phase 8: Quality Gates

1. Configure the linter and formatter the repo already uses; add one only if
   none exists.
2. Make formatting automatic (pre-commit or CI check) so it never appears in
   review.
3. Define the gate: which checks must pass to merge — tests, lint, type check,
   coverage floor, security scan.
4. Enforce it in CI as a required check, not as a convention.
5. Watch it: a gate that is routinely bypassed is a gate set at the wrong level.

## Testing Pyramid

```
        /\          E2E tests (~10%)  — a few critical journeys
       /  \
      /----\        Integration (~20%) — real seams, real database
     /      \
    /--------\      Unit tests (~70%)  — fast, isolated, one reason to fail
   /__________\
```

## Quality Gates Checklist

- [ ] Unit test coverage > 80%
- [ ] All tests passing
- [ ] E2E tests for critical paths
- [ ] Performance benchmarks met
- [ ] Security scan passed
- [ ] Code review approved
- [ ] Linting clean
