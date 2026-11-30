# Perturbation Testing Results

## Overview
Perturbation tests verify system behavior under edge cases and failure conditions. Each system was tested with a specific stress condition to validate robustness.

---

## System 1: Validated Insurance Policy Extraction

### Perturbation Test: Missing Required Field Escalation
**Test**: `test_ac_01_04_missing_source_halts_immediately`
**Result**: ✅ PASSED

**Scenario**: Policy document missing required endorsements field
- Extractor attempts extraction, receives null for required field
- Validation flags as `missing_source` (data-sourced failure)
- System escalates immediately without retry
- API Calls: 1 (halt immediately, do not retry)

**Key Finding**:
- Format failures are retried ≤3 times before escalation
- Consistency failures are retried ≤2 times before escalation
- **Missing source: 0 retries** → immediate escalation

**Why This Design**:
- Format and consistency errors are model-correctable (e.g., "premium must be positive")
- Missing data is not correctable by the model ("endorsements field is blank in document")
- Retrying on missing data burns API quota for zero benefit

---

## System 2: Schema-Enforced Mortgage Extraction

### Perturbation Test: Consistency Validation Under Mismatch
**Test**: `test_ac_04_04_real_paystub_with_sum_mismatch_is_flagged`
**Result**: ✅ PASSED

**Scenario**: Real paystub with sum discrepancy
- Extractor processes document with income line items
- Consistency validator detects calculated ≠ stated total
- System returns both values with delta reported ($1,250 discrepancy)
- Document is flagged for underwriter review

**Example Output**:
```json
{
  "income": {
    "base_monthly": 5416.67,
    "bonus_monthly": 1250.0,
    "commission_monthly": 2140.0,
    "overtime_monthly": 385.5,
    "other_monthly": 450.0,
    "stated_monthly_total": 10892.17
  },
  "validation": {
    "consistent": false,
    "discrepancies": [
      {
        "field": "total_monthly_income",
        "calculated": 9642.17,
        "stated": 10892.17,
        "delta": -1250.0
      }
    ]
  }
}
```

**Key Finding**:
- Soft validation: Flags but doesn't reject (underwriter sees the delta)
- Hard validation would reject any mismatch (would lose valid documents)

**Why Soft Validation**:
- Some income documents have intentional rounding differences
- Stated total might include bonus not yet itemized
- Underwriter judgment > automatic rejection

---

## System 3: Multi-Source Supply Chain Synthesis

### Perturbation Test: Source Failure Mid-Run (Timeout Simulation)
**Test**: `supply-chain-investigate meridian --offline --simulate-timeout`
**Result**: ✅ PASSED - Graceful Degradation

**Scenario**: Logistics source fails (timeout)
- Investigation proceeds with 3 of 4 sources (news, compliance, inventory)
- System completes successfully (does not abort)
- Failure explicitly annotated in briefing header
- Metrics using failed source moved to Incomplete category

**Before Timeout**:
```
Contested: on_time_delivery_rate (95% vs 78%)
Well-Established: late_shipment_count
```

**After Timeout**:
```
Contested: (empty—logistics removed from both sources)
Incomplete: late_shipment_count [missing source: timeout reading logistics]
Sources unavailable: logistics unavailable (timeout)
```

**Key Finding**:
- Partial data better than no data (investigate with 3 of 4 sources)
- Annotate what's missing rather than fail silently
- Underwriter sees `Incomplete` and knows to follow up

**Why Graceful Degradation**:
- Production systems depend on multiple sources
- One source failing shouldn't crash the entire pipeline
- Partial results with attribution > complete failure
- Downstream consumers can see what's available vs. what failed

---

## Summary

All perturbation tests passed, demonstrating:

1. **System 1**: Correctly escalates unrecoverable errors (missing data) without wasting retries
2. **System 2**: Detects and flags consistency issues while preserving data for human review
3. **System 3**: Continues operation gracefully when sources fail, annotating gaps explicitly

These tests validate that the systems behave predictably under edge cases and failure conditions.
