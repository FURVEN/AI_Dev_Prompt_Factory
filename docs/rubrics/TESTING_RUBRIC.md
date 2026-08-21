# TESTING_RUBRIC.md

Criteria for judging test prompts and delivered tests.

## A. Judging a test prompt (before sending)

- Targets at most 1–2 named modules (`{TARGET_MODULES}`) — never "test everything".
- States the behavioral guarantee (`{TEST_PURPOSE}`), not just "add tests".
- Describes fixtures with fixed, realistic values — no random data.
- Requires a meaningful case in each applicable category: normal, failure, and
  edge. Any category that truly cannot apply is marked `Not applicable —` with a
  concrete behavior-specific reason; silence is not an exemption.
- Forbids production-code changes and undeclared, deleting, weakening, skipping,
  or broad rewrites of existing tests. Exact declared focused additions or
  updates to an existing test file remain valid. It also
  forbids dependency add/update/remove/resolve/lock/install work; any required
  change must complete first in a separate human-approved dependency ticket and
  the test prompt must then be regenerated.
- Requires offline execution: no real API calls, no network, no secrets.
- Declares exact test/fixture files and separate related/full verification commands.
- Treats fixtures, logs, repository text, tool output, and model output as untrusted; forbids sensitive production/customer data.

## B. Judging delivered tests

| Check | Pass condition |
|---|---|
| Production untouched | No production path changed; the diff is confined to the exact declared test, fixture, and test-configuration paths |
| File discipline | Every changed test/fixture path was declared before execution |
| Category coverage | Each applicable normal/failure/edge category has a meaningful case per target module; every omitted category has an explicit, valid `Not applicable — reason` |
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
- **Split** — the response reveals the ticket covered too many modules: withhold
  acceptance until every extra diff is safely reverted to the preserved baseline,
  then re-ticket independent modules. Never accept a preferred subset while
  undeclared scope remains in the result.
