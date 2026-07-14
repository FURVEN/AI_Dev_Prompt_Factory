# TESTING_RUBRIC.md

Criteria for judging test prompts and delivered tests.

## A. Judging a test prompt (before sending)

- Targets at most 1–2 named modules (`{TARGET_MODULES}`) — never "test everything".
- States the behavioral guarantee (`{TEST_PURPOSE}`), not just "add tests".
- Describes fixtures with fixed, realistic values — no random data.
- Requires all three case categories: normal, failure, edge.
- Forbids production-code changes, changes to existing tests, and new dependencies.
- Requires offline execution: no real API calls, no network, no secrets.
- Declares exact test/fixture files and separate related/full verification commands.

## B. Judging delivered tests

| Check | Pass condition |
|---|---|
| Production untouched | Diff outside the test directories is empty |
| File discipline | Every changed test/fixture path was declared before execution |
| Category coverage | At least one normal, one failure, one edge test per target module |
| Failure assertions | Failure tests assert error type/message or specific failure result — not just "raises" |
| Determinism | Fixed fixtures; repeated runs give identical results |
| Offline | Related and full suites pass with no network, secrets, or sensitive fixture data |
| Bug protocol | Bugs found are reported (expected-failure marked) — not silently fixed |
| Meaningfulness | Each test guarantees a stated behavior; no assertion-free or tautological tests padding the count |

## C. Coverage judgment questions

1. If this module's core logic were subtly broken (off-by-one, inverted condition, double-counting), would a test fail?
2. Do failure tests cover the inputs real usage will actually produce (empty, malformed, boundary), not just exotic ones?
3. After a bugfix, does a regression test pin the exact failure that occurred?
4. Are remaining gaps listed explicitly in the response, so the next test ticket can be cut from them?

## Verdicts

- **Accept** — all B checks pass and the response lists remaining gaps.
- **Re-request** — missing categories, weak failure assertions, or summarized output.
- **Split** — the response reveals the ticket covered too many modules: accept the best module's tests, re-ticket the rest.
