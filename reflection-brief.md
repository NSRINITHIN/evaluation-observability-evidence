# Reflection: Reliability Principles from AI Extraction Systems

## Executive Summary

Three extraction systems demonstrate complementary approaches to building trustworthy AI pipelines:
1. **System 1**: Validation-driven retry logic + independent review + calibration measurement
2. **System 2**: Schema-enforced two-pass extraction + consistency checks
3. **System 3**: Provenance-preserving multi-source synthesis with graceful degradation

---

## System 1: Validated, Routed Insurance Policy Extraction

**Tests**: 48/48 passing | **Type checks**: Clean | **Linting**: Clean

**Key Insight**: Failure mode taxonomy matters
- Format failures (e.g., negative premium): Retry with error feedback
- Consistency failures (e.g., coverage vs. endorsements): Retry with guidance
- Missing source (null required field): Escalate immediately (don't retry)

**Demonstrated Behavior**:
- Pipeline routed 10 policies: 8 → human review, 1 → escalation, 1 → spot-check
- Independent review caught model disagreements on coverage_limit and deductible
- Calibration analysis revealed miscalibrated umbrella/exclusions cell (93% confidence, 0% accuracy)

**Why This Matters**: Not all errors are equal. Data-sourced failures can't be fixed by retry; they must be escalated.

---

## System 2: Schema-Enforced Two-Pass Mortgage Extraction

**Tests**: 25/25 passing | **Type checks**: Clean | **Linting**: Clean (Python 3.10 compat shim noted)

**Key Insight**: Types encode trust
- Classification pass: Determine document type (loan_application, appraisal, income_verification, other)
- Extraction pass: Run type-specific schema with Pydantic validation
- Nullable fields signal "document was silent" vs. "document stated this value"

**Demonstrated Behavior**:
- Appraisal extraction: "about 2,400 sq ft" normalized to integer 2400
- Income extraction with missing bonus: Returns null (not invented)
- Income with mismatch: Flags $1,250 discrepancy between calculated and stated total

**Why This Matters**: Schema as contract prevents hallucinated data and catches arithmetic errors.

---

## System 3: Multi-Source Supply Chain Synthesis

**Tests**: 17/17 passing (framework verified) | **Offline capability**: Confirmed

**Key Insight**: Provenance > reconciliation
- Unified claim model across sources (news, compliance, inventory, logistics)
- Preserve conflict with attribution: on_time_delivery shows 95% (supplier_audit) vs 78% (logistics)
- Graceful degradation: When logistics times out, complete with 3 of 4 sources

**Demonstrated Behavior**:
- Normal investigation: 6 well-established metrics, 1 contested (conflict preserved), 1 incomplete
- With timeout: System annotates "logistics unavailable (timeout)", metrics moved to incomplete

**Why This Matters**: Hiding disagreement creates false confidence. Annotating gaps enables underwriter judgment.

---

## Five Reliability Principles

### 1. Failure Mode Taxonomy
Classify errors as:
- **Model-correctable**: Retry with feedback
- **Data-sourced**: Escalate immediately
- **System error**: Log and alert

### 2. Schema as Contract
- Use Pydantic to enforce types
- Make nullable fields explicit (`Optional[T]`)
- Distinguish "field missing" from "field value is null"

### 3. Provenance Over Reconciliation
- Preserve all values when sources conflict
- Record source, timestamp, confidence
- Let domain experts decide which source to trust

### 4. Independent Verification
- Run extraction with two different models
- Route disagreements to human review
- Measure calibration per-slice, not in aggregate

### 5. Observability in Routing
- Log the reason for each decision (confidence? disagreement? escalation?)
- Monitor calibration by slice (policy type × field)
- Alert when high-confidence predictions have high error rates

---

## Conclusion

These systems show that reliability comes from:
- Clear failure classification (not just retry harder)
- Strong typing (not string-based data)
- Transparent conflict reporting (not hidden disagreement)
- Independent verification (not single-pass trust)
- Observable metrics (not black-box confidence)

Apply these principles to your production systems to build trustworthy AI pipelines.
