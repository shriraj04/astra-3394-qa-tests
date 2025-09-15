# ASTRA-3394 QA Suite (Aux Field Business Model & Dependencies)

A simplified README for running and extending the manual QA test cases for ASTRA-3394.

## Overview
Enhances Aux Field behavior for Single and Bulk Transfers with:
- Business Model–based field visibility/requiredness (B2B, B2C, C2B, C2C)
- Dynamic field dependencies (e.g., pix_key → other fields required)
- OTHERS option reveals manual input
- Bulk CSV adds business_model column

## Folder layout
- `qa/manual-testcases/astra-3394-v2/` — Plain-text test cases grouped by topic
  - Includes regression fallbacks: `TC_AST3394_regression_backward_compat_fallbacks.txt`
  - Includes backend DB integrity & persistence: `TC_AST3394_backend_database_integrity.txt`
- `qa/manual-testcases/astra-3394-v2/automation-groups/` — Indexes grouping tests by UI/API/Manual feasibility
- `qa/testdata/astra-3394-v2/json/` — Ready JSON request bodies for POST /transactions (all models; valid/invalid)
- `qa/testdata/astra-3394-v2/csv/` — Ready CSVs for Bulk Transfer (minimal/typical/full/invalid)

## How to use
1. Manual runs: pick any file in `qa/manual-testcases/astra-3394-v2/` (e.g., `TC_AST3394_functional_dynamic_fields.txt`) and execute.
2. Automation targeting: see `automation-groups/ui/INDEX.txt`, `automation-groups/api/INDEX.txt`, `automation-groups/manual/INDEX.txt` to plan coverage.
3. Testdata: use JSON bodies from `qa/testdata/astra-3394-v2/json/` and CSVs from `qa/testdata/astra-3394-v2/csv/`.
4. Capture evidence (screenshots, network payloads, logs) referenced in Notes; for DB, record the transaction reference.

## Key references for testers
- Business model derivation:
  - Company→Company = B2B
  - Company→Individual = B2C
  - Individual→Company = C2B
  - Individual→Individual = C2C
- Dependencies:
  - If `pix_key` present → `beneficiary_email`, `sender_address`, `sender_city`, etc. become mandatory.
  - If `pix_key` absent → `bank_code`, `branch_code` mandatory.
  - Payment Mode toggles: PIX path uses `pix_key` deps; ACH uses `routing_number` + `account_number`; WIRE uses `IBAN` + `SWIFT/BIC`.
- Bulk CSV:
  - Must include `business_model` column per row with one of: B2B, B2C, C2B, C2C.
  - Case and whitespace should be normalized or rejected with explicit error (see invalid CSV fixtures).
  - Precedence: If both derived model and CSV model exist, the CSV `business_model` value should drive validation (see bulk precedence tests).

## Evidence to collect
- UI: required markers, disabled/enabled states, re-render behavior (radios)
- Network: request payloads omit hidden fields; error responses on validation
- DB: rows in `transactions` and `tx_participants` (if you have access)
- Logs: no PII leakage; meaningful validation messages
 - Persistence specifics: normalization applied, absence of hidden field keys, idempotency (single row), audit deltas, index usage (EXPLAIN), encryption of sensitive fields, migration fallback behavior (see backend DB integrity suite).

## Automation tags
Each case ends with “Suitable for Automation: YES/NO/PARTIAL” to help triage into automation.

## Contributing new tests
- Copy an existing `.txt` and increment the Test Case ID.
- Keep the same format. Use simple English and add Notes for evidence/logs.

## Quick API smoke (optional)
- Use the JSON files under `qa/testdata/astra-3394-v2/json/` to post to your `POST /transactions` endpoint.
- Use the CSV files under `qa/testdata/astra-3394-v2/csv/` to post to `POST /bulk/transfers`.
- Expect 2xx for valid permutations and 4xx (400/422) for invalid cases.

## 🚀 QA Automation Resources

We've added comprehensive documentation for modern QA automation tools and low-code testing frameworks:

### 📚 [Documentation Directory](./docs/)
- **[Awesome QA Automation Repositories](./docs/awesome-qa-automation-repos.md)** - Curated list of 15+ top GitHub repositories for QA automation (300,000+ combined stars)
- **[Low-Code Testing Integration Guide](./docs/low-code-testing-integration-guide.md)** - Practical integration examples and strategies
- **[Quick Start Guide](./docs/quick-start-guide.md)** - Get started with popular frameworks in under 10 minutes

### 🎯 Featured Tools
- **Cypress** (⭐ 48,875) - Fast, easy web testing
- **Playwright** (⭐ 77,067) - Cross-browser automation
- **Robot Framework** (⭐ 11,060) - Keyword-driven testing
- **WebDriverIO** (⭐ 9,611) - Next-gen browser automation
- **SeleniumBase** (⭐ 11,628) - Python web automation

Perfect for teams looking to implement low-code testing solutions alongside manual QA processes.

## Where is the TODO?
See `TODO.md` at the repo root for open items and next steps.
