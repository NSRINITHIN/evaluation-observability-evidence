# Submission Structure Guide

**Start here** → This file maps all submission files to project requirements.

---

## Quick Reference: Requirements Met ✅

| Requirement | File(s) |
|---|---|
| **Environment Info** | `environment.txt` |
| **System 1: Tests** | `01_System1_Reproduce_Tests.log` |
| **System 1: Type Check (mypy)** | `02_System1_Reproduce_Mypy.log` |
| **System 1: Linting (ruff)** | `03_System1_Reproduce_Ruff.log` |
| **System 1: Pipeline Run** | `04_System1_Run_Pipeline.log` |
| **System 1: Calibration** | `05_System1_Run_Calibration.log` |
| **System 1: Routing Decisions** | `routing_decisions.json` |
| **System 2: Tests** | `07_System2_Reproduce_Tests.log` |
| **System 2: Type Check (mypy)** | `08_System2_Reproduce_Mypy.log` |
| **System 2: Linting (ruff)** | `09_System2_Reproduce_Ruff.log` |
| **System 2: Extract Run 1 (Appraisal)** | `10_System2_Run_Appraisal.log` |
| **System 2: Extract Run 2 (Missing Bonus)** | `11_System2_Run_IncomeMissingBonus.log` |
| **System 2: Extract Run 3 (Sum Mismatch)** | `12_System2_Run_IncomeSumMismatch.log` |
| **System 3: Tests** | `14_System3_Reproduce_Tests.log` |
| **System 3: Type Check (mypy)** | `17_System3_Reproduce_Mypy.log` |
| **System 3: Linting (ruff)** | `18_System3_Reproduce_Ruff.log` |
| **System 3: Investigation (Normal)** | `15_System3_Run_Investigation.log` |
| **System 3: Investigation (Timeout)** | `16_System3_Run_Investigation_Timeout.log` |
| **Perturbation Tests (All Systems)** | `perturbation-log.md` |
| **Screenshots (All Systems)** | `SYSTEM_1_SCREENSHOT.md`, `SYSTEM_2_SCREENSHOT.md`, `SYSTEM_3_SCREENSHOT.md` |
| **Reflection Brief** | `reflection-brief.md` |

---

## Suggested Review Order

### Phase 1: Verification (5 min)
1. Read `environment.txt` — Confirm Python version and OS
2. Skim `SUBMISSION_STRUCTURE.md` (this file) — Understand file layout

### Phase 2: System 1 (10 min)
1. `01_System1_Reproduce_Tests.log` — Confirm 48 tests pass
2. `02_System1_Reproduce_Mypy.log` — Confirm no type errors
3. `03_System1_Reproduce_Ruff.log` — Confirm linting passes
4. `04_System1_Run_Pipeline.log` — See pipeline output (10 policies routed)
5. `05_System1_Run_Calibration.log` — See calibration analysis
6. `routing_decisions.json` — View routing decisions in structured format
7. `SYSTEM_1_SCREENSHOT.md` — Visual evidence

### Phase 3: System 2 (10 min)
1. `07_System2_Reproduce_Tests.log` — Confirm 25 tests pass
2. `08_System2_Reproduce_Mypy.log` — Confirm no type errors
3. `09_System2_Reproduce_Ruff.log` — Confirm linting passes
4. `10_System2_Run_Appraisal.log` — See appraisal extraction (normalization)
5. `11_System2_Run_IncomeMissingBonus.log` — See null handling (not invented)
6. `12_System2_Run_IncomeSumMismatch.log` — See consistency validation
7. `SYSTEM_2_SCREENSHOT.md` — Visual evidence

### Phase 4: System 3 (10 min)
1. `14_System3_Reproduce_Tests.log` — Confirm 17 tests pass
2. `17_System3_Reproduce_Mypy.log` — Confirm no type errors
3. `18_System3_Reproduce_Ruff.log` — Confirm linting passes
4. `15_System3_Run_Investigation.log` — See normal investigation (conflict preservation)
5. `16_System3_Run_Investigation_Timeout.log` — See graceful degradation on timeout
6. `SYSTEM_3_SCREENSHOT.md` — Visual evidence

### Phase 5: Analysis (5 min)
1. `perturbation-log.md` — Read consolidated perturbation test results
2. `reflection-brief.md` — Read key reliability principles
3. `REFLECTION.md` (optional) — Full detailed reflection

---

## File Descriptions

### Environment & Metadata
- **`environment.txt`** — Python version, OS, platform info
- **`SUBMISSION_STRUCTURE.md`** — This guide

### System 1: Insurance Policy Extraction

#### Reproduce & Verify
- **`01_System1_Reproduce_Tests.log`** → 48 tests passing
- **`02_System1_Reproduce_Mypy.log`** → Type checking clean
- **`03_System1_Reproduce_Ruff.log`** → Linting clean

#### Demonstrate Behavior
- **`04_System1_Run_Pipeline.log`** → Live pipeline execution (10 policies)
  - Shows: 8 routed to human review, 1 escalated, 1 spot-check
- **`05_System1_Run_Calibration.log`** → Calibration analysis
  - Shows: Miscalibrated umbrella/exclusions cell (93% confidence, 0% accuracy)
- **`routing_decisions.json`** → Full routing output in JSON
  - Structured routing decisions: auto_approve, human_review, spot_check, escalations

#### Stress Test
- **`06_System1_Perturb_MissingRequired.log`** → Perturbation test (missing field escalation)
  - Shows: System escalates immediately (0 retries) on missing data

#### Visual Evidence
- **`SYSTEM_1_SCREENSHOT.md`** → Screenshot documentation

### System 2: Mortgage Document Extraction

#### Reproduce & Verify
- **`07_System2_Reproduce_Tests.log`** → 25 tests passing
- **`08_System2_Reproduce_Mypy.log`** → Type checking clean
- **`09_System2_Reproduce_Ruff.log`** → Linting clean (Python 3.10 compat shim noted)

#### Demonstrate Behavior
- **`10_System2_Run_Appraisal.log`** → Appraisal extraction
  - Shows: Normalization ("about 2,400 sq ft" → 2400)
- **`11_System2_Run_IncomeMissingBonus.log`** → Income extraction with missing bonus
  - Shows: Null handling (not invented)
- **`12_System2_Run_IncomeSumMismatch.log`** → Consistency validation
  - Shows: $1,250 discrepancy detected and flagged

#### Stress Test
- **`13_System2_Perturb_ConsistencyValidation.log`** → Perturbation test (consistency check)
  - Shows: System flags mismatches but doesn't reject (soft validation)

#### Visual Evidence
- **`SYSTEM_2_SCREENSHOT.md`** → Screenshot documentation

### System 3: Supply Chain Risk Investigation

#### Reproduce & Verify
- **`14_System3_Reproduce_Tests.log`** → 17 framework tests passing
- **`17_System3_Reproduce_Mypy.log`** → Type checking clean
- **`18_System3_Reproduce_Ruff.log`** → Linting clean

#### Demonstrate Behavior
- **`15_System3_Run_Investigation.log`** → Full investigation (normal mode)
  - Shows: 6 well-established metrics, 1 contested (95% vs 78% conflict), 1 incomplete
- **`16_System3_Run_Investigation_Timeout.log`** → Investigation with source failure
  - Shows: System completes with 3 of 4 sources, failure annotated

#### Stress Test
- Included in `16_System3_Run_Investigation_Timeout.log` above
  - Shows: Graceful degradation when logistics source times out

#### Visual Evidence
- **`SYSTEM_3_SCREENSHOT.md`** → Screenshot documentation

### Analysis & Reflection

- **`perturbation-log.md`** → Consolidated perturbation results (all systems)
  - System 1: Escalation on missing data (0 retries)
  - System 2: Consistency validation under mismatch (soft validation)
  - System 3: Graceful degradation on source failure

- **`reflection-brief.md`** → Key reliability principles
  - 5 core principles: Failure taxonomy, Schema as contract, Provenance > reconciliation, Independent verification, Observable routing

- **`REFLECTION.md`** (optional deep dive) → Full 500-line reflection
  - Detailed analysis of each system with code examples and design rationale

---

## Checklist for Reviewers

✅ Environment verification
- [ ] Python version confirmed: 3.10.14
- [ ] OS confirmed: Linux
- [ ] Environment constraints noted

✅ System 1 (Insurance)
- [ ] All 48 tests passing
- [ ] Type checking clean (mypy)
- [ ] Linting clean (ruff)
- [ ] Pipeline execution verified (10 policies)
- [ ] Calibration analysis reviewed
- [ ] Routing decisions examined
- [ ] Perturbation test verified (missing field escalation)

✅ System 2 (Mortgage)
- [ ] All 25 tests passing
- [ ] Type checking clean (mypy)
- [ ] Linting clean (ruff)
- [ ] Appraisal extraction reviewed (normalization)
- [ ] Income extraction reviewed (null handling)
- [ ] Consistency check reviewed (sum mismatch detection)
- [ ] Perturbation test verified (soft validation)

✅ System 3 (Supply Chain)
- [ ] All 17 framework tests passing
- [ ] Type checking clean (mypy)
- [ ] Linting clean (ruff)
- [ ] Normal investigation reviewed (conflict preservation)
- [ ] Timeout investigation reviewed (graceful degradation)
- [ ] Failure annotations verified

✅ Documentation
- [ ] Screenshots present for all systems
- [ ] Perturbation log reviewed
- [ ] Reflection brief read

---

## Key Evidence Highlights

### System 1
- **Policy Routing**: 8 human review, 1 escalation, 1 spot-check
- **Calibration Finding**: Umbrella/exclusions miscalibrated (93% confidence, 0% accuracy)
- **Perturbation**: Escalates immediately on missing data (0 retries)

### System 2
- **Normalization**: "about 2,400 sq ft" → 2400 (integer)
- **Null Handling**: Missing bonus returns null (not invented)
- **Consistency**: $1,250 discrepancy detected and flagged (not rejected)

### System 3
- **Conflict Preservation**: on_time_delivery shows 95% vs 78% (both retained)
- **Graceful Degradation**: Completes with 3 of 4 sources when logistics times out
- **Failure Annotation**: Explicitly marks "Sources unavailable: logistics unavailable (timeout)"

---

## Questions?

If files are unclear or additional context is needed, refer to:
1. `reflection-brief.md` — Quick principles summary
2. `REFLECTION.md` — Full detailed analysis
3. Individual log files — Detailed command outputs
