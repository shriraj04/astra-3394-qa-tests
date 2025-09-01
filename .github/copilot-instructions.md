# AI Agent Working Guide for ASTRA-3394 QA Suite

Purpose: Enable an AI agent to rapidly extend and maintain this QA-focused repository (manual test specs + test data) without guessing.

## 1. Repository Nature & Scope
- This repo contains **manual QA test case specs** (plain text) and **static test data** (JSON & CSV) for the Aux Field Business Model & Dependency feature (ASTRA-3394).
- There is **no application runtime code here**—avoid inventing build steps. Focus on editing/adding test case `.txt` files, data fixtures, and docs.

## 2. Core Domain Concepts
- Business Models: B2B, B2C, C2B, C2C derived from remitter/beneficiary types (Company vs Individual).
- Dependency Paths:
  - `pix_key` present → alternative path: email + address-like fields mandatory; bank/branch optional.
  - `pix_key` absent → bank_code + branch_code mandatory.
  - Payment Modes: PIX (pix_key deps), ACH (routing_number + account_number), WIRE (IBAN + SWIFT/BIC).
- Bulk CSV adds an explicit `business_model` column which can override derived model (precedence tests).

## 3. File/Directory Conventions
- `qa/manual-testcases/astra-3394-v2/TC_AST3394_*.txt`: Each file may hold multiple test cases; IDs formatted `TC_AST3394_<numeric>`.
- Newly added backend DB suite: `TC_AST3394_backend_database_integrity.txt` (IDs 605–615).
- Regression backward compatibility: `TC_AST3394_regression_backward_compat_fallbacks.txt` (IDs 1901–1912).
- Grouping indexes (automation targeting): `automation-groups/{ui,api,manual}/INDEX.txt` list selected IDs with rationales.
- Test data:
  - JSON requests: `qa/testdata/astra-3394-v2/json/*` (naming pattern: `<MODEL>_<variant>.json`, variants: minimal, typical, full_with_optionals, invalid cases signaling missing deps).
  - CSV bulk fixtures: `bulk_models_minimal_valid.csv`, `bulk_models_typical_and_full.csv`, `bulk_models_invalid_permutations.csv`.

## 4. Adding or Updating Test Cases
- Pick next unused numeric ID (check all existing files first). Maintain zero‑padded early IDs? Existing early IDs use 001–...; higher suites (6xx, 18xx, 19xx) are thematic blocks—reuse the block logic when extending.
- Structure (must keep headings):
  - Test Case ID, Test Category, Title, Preconditions, Steps (numbered), Expected Result, Suitable for Automation, Notes.
- Multiple cases separated by `---` lines.
- When adding backend persistence or migration-oriented cases, place them in the backend integrity file unless a new thematic block is justified.

## 5. Automation Suitability Tagging
- Always include: `Suitable for Automation: YES|NO|PARTIAL`.
- If PARTIAL, clarify what portion needs privileged access (e.g., DB, audit logs) in Notes.
- After adding new cases: update relevant `automation-groups/*/INDEX.txt` with bullet + rationale (keep concise).

## 6. Documentation Sync Rules
Whenever test cases or data fixtures change, also verify:
- `README.md` lists any newly added thematic suite (one-line bullet under Folder layout) and evidence types if new kinds added (e.g., encryption, index usage already covered).
- `TODO.md` updated if new follow-up tasks (e.g., need cheat-sheet, SLA, index strategy) emerge.

## 7. Test Data Patterns
- Valid minimal JSON includes only required fields for the chosen dependency path (pix vs bank).
- Invalid fixtures intentionally omit a required field depending on path (e.g., missing email when pix_key present, missing bank_code when pix_key absent).
- Keep JSON strictly valid (no comments). Use snake_case keys consistent with existing fixtures.
- For new CSV permutations: ensure header includes `business_model` and model strings are uppercase (test normalization separately in invalid file).

## 8. Thematic ID Blocks (Do Not Collide)
- 001–199: Core functional & negative/dependency.
- 600–699: Cross-verification & backend integrity (601–604 existing; 605–615 new DB suite).
- 700–799: CORS & related.
- 800–899: Accessibility / usability.
- 900–999: Encoding & locale.
- 1000–1099: Visual/regression/audit UI aspects.
- 1100–1199: Bank/account identifier validation.
- 1200–1299: Address granularity.
- 1300–1399: ID type/number mapping.
- 1400–1499: Payment mode dependencies.
- 1500–1599: Country OTHERS behavior.
- 1600–1699: pix_key toggle-back.
- 1700–1799: Email/phone validation.
- 1800–1899: Bulk precedence & encoding edge cases.
- 1900–1999: Backward compatibility & legacy.

## 9. Common Pitfalls for Agents
- Do NOT invent runtime code, build scripts, or package manifests—this repo is documentation + fixtures only.
- Avoid renumbering existing IDs; stability matters for downstream references.
- Don’t duplicate a test case across files; expand one file or note cross-reference in Notes.
- Keep lines plain text (no markdown code fences) inside test case files.

## 10. Example Diff (Adding a New Backend Case)
(Add to existing backend integrity file)
```
---
Test Case ID: TC_AST3394_616
Test Category: Backend/Consistency
Title: Example title...
... (rest of structure)
```
Then update: `automation-groups/api/INDEX.txt` (if API-visible) and possibly `automation-groups/manual/INDEX.txt` if DB only.

## 11. When in Doubt
- Search existing suite for a similar pattern and mirror style.
- If introducing a new thematic block, append a short rationale to README Folder layout section.

(End of instructions)
