# GENERAL_LLM_PROFILE.md

Profile for **any other capable LLM** used with this factory — a coding model or general assistant that is neither the designated review model nor the designated implementation model.

## Role in the factory

Fallback `{TARGET_MODEL}`. The factory's templates are model-agnostic: any model that can follow structured instructions and run (or reason about) a test command can execute them. Use this profile when adopting a new or unknown model.

## Safe default assumptions

Until observed otherwise, assume an unknown model:

- follows explicit structure well, but **fills gaps with invention** — so leave no gaps: no empty file lists, no "use your judgment" scope.
- expands scope when helpful behavior is not explicitly bounded — so `{DO_NOT_DO}` and `{NON_GOALS}` are mandatory, not optional.
- reports optimistically — so require pasted command output, not claims.
- handles one bounded task better than a multi-goal task — so tickets stay small regardless of model capability.

## Adoption checklist for a new model

1. Start with the smallest template ([../templates/CODEX_TEST_PROMPT.md](../templates/CODEX_TEST_PROMPT.md) or a one-file implementation ticket).
2. Check the response against [../rubrics/IMPLEMENTATION_RUBRIC.md](../rubrics/IMPLEMENTATION_RUBRIC.md): did it respect the file list, paste real output, stay in scope?
3. If it holds scope well → treat it under [CODEX_PROFILE.md](./CODEX_PROFILE.md).
4. If it reviews and decomposes well → treat it under [CLAUDE_PROFILE.md](./CLAUDE_PROFILE.md).
5. Note model-specific quirks in the project preset (e.g. "requires the file list repeated at the end"), not in core templates.

## Hard rules regardless of model

- Never ask any model to build the entire product at once.
- Never send a prompt with unfilled `{VARIABLES}`.
- Never accept scope expansion because the extra work "looks good" — correct it via [../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md](../templates/CLAUDE_SCOPE_REDUCTION_PROMPT.md).
