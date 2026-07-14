# BUGFIX_EXAMPLE.md

A fully filled-in example of [../templates/CODEX_BUGFIX_PROMPT.md](../templates/CODEX_BUGFIX_PROMPT.md) using the [AI_RECEIPT_TO_VOUCHER](../project-presets/AI_RECEIPT_TO_VOUCHER.md) preset.

Note what makes this a good bugfix prompt regardless of project: the full error text (not a summary), the recent change that narrows the cause, root-cause-before-code ordering, and the explicit ban on feature work.

```markdown
# Bugfix Prompt

## Project / phase

AI Receipt-to-Voucher Automation — Phase 0: Local Prototype

## Failed command

pytest tests/test_voucher_generator.py -v

## Error message (full)

FAILED tests/test_voucher_generator.py::test_voucher_totals_match_receipt
AssertionError: assert Decimal('11000') == Decimal('10000')
  voucher.total_amount included VAT twice: line_total already contains VAT,
  but generate_voucher() adds vat_amount again.

## Expected behavior

VoucherGenerator.generate_voucher() must produce a voucher draft whose total_amount equals the receipt total exactly once: supply_amount + vat_amount == receipt.total. VAT must not be double-counted.

## Recent changes

Ticket T0-04 added VAT line splitting to app/services/voucher_generator.py (previous version passed all tests).

## Files related to the error

- app/services/voucher_generator.py
- app/models/schemas.py
- tests/test_voucher_generator.py

## Instructions — follow this order strictly

1. Analyze the ROOT CAUSE first. State it in one or two sentences before
   changing any code. If you cannot determine the root cause, say so and list
   what you would need to check — do not guess-fix.
2. Make the MINIMAL fix. Change as few lines and files as possible. Do not
   restructure, rename, or "clean up" surrounding code.
3. Run only the test(s) related to this bug first:
   pytest tests/test_voucher_generator.py -v
4. Run the FULL test suite last.
5. Do not add any new feature while fixing.
6. Do not change existing public APIs, function signatures, or data models
   unless the root cause requires it. If you must, explain why.
7. Do not modify a failing test just to make it pass, unless the test itself
   is provably wrong. If you change a test, justify it explicitly.

## Do not do

- Do not add React, Vue, or Next.js.
- Do not add Kubernetes.
- Do not add payment features.
- Do not implement SAP/ERP integration in Phase 0 or Phase 1.
- Do not implement real OCR/LLM API calls.
- Keep MockExtractor available.
- Keep the app runnable without API keys in local mode.

## Final response format

1. Root cause (1–2 sentences)
2. Changed files
3. Diff summary (what changed and why it fixes the root cause)
4. Test results: related test output first, then full suite output
5. Any remaining risk or follow-up needed
```
