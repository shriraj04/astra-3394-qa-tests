# TODO — ASTRA-3394 QA

A living checklist for follow-ups and nice-to-haves beyond the current manual suites.

## High priority
- Add sample CSV fixtures (valid, invalid, mixed models) for bulk tests. (Done: see `qa/testdata/astra-3394-v2/csv/`)
- Define concrete SLA targets for performance cases (10k rows time budget).
- Finalize the exact dependency matrix (pix_key vs bank/branch) for all models.
- Confirm backend precedence when CSV `business_model` conflicts with derived types.
 - Document index strategy for queries by `business_model` (linked to TC_AST3394_613). (New)

## Medium priority
- Add minimal automation harness to validate (lightweight CI-friendly):
  - Model derivation and required markers for all 4 models
  - OTHERS reveal/validation
  - pix_key dependency toggling
  - Bulk CSV per-row validation and error exports
- Create an example DB query cheat-sheet for `transactions` and `tx_participants`.
- Provide a Postman collection and a simple script runner for API regression (export results as JSON). (Note: previous attempt removed; re-add when ready.)
 - Map new regression/back-compat cases (`TC_AST3394_19xx`) into CI selection logic based on environment flags (legacy vs new).
 - Add cheat-sheet section for backend integrity tests (TC_AST3394_605..615). (New)

## Low priority
- Visual regression baselines for dynamic field appearance.
- Accessibility pass (labels, focus order, ARIA updates on enable/disable).
- Add a troubleshooting guide for common validation errors.

## Nice-to-have
- Data generator scripts to synthesize randomized valid/invalid payloads across models (seeded for reproducibility).
- Lint rules for CSV headers and normalized business_model values before upload.

## Notes
- Keep manual cases as the source of truth; automation should not reduce scenario clarity.
