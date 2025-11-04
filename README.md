# Reflector Oracle Security Audit Report

**Audit Period:** November 2025  
**Auditor:** Victor Olubunmi  
**Protocol:** Reflector Oracle (Stellar/Soroban)  
**Repository:** code-423n4/2025-10-reflector

---

## Executive Summary

This security audit of the Reflector Oracle protocol identified **2 HIGH severity vulnerabilities** and **5 LOW/Non-Critical issues** across the in-scope contracts. The audit focused on the core oracle pricing mechanisms, asset management, and cross-contract interactions.

### Scope

The audit covered 1,201 lines of Rust code across the following in-scope files:

**Oracle Contract (`oracle/src/`):**
- `prices.rs` (251 nSLOC) - Core price storage and calculation logic
- `assets.rs` (145 nSLOC) - Asset management and TTL extension
- `price_oracle.rs` (186 nSLOC) - Main oracle contract implementation
- `settings.rs` (86 nSLOC) - Configuration management
- `mapping.rs` (99 nSLOC) - Asset resolution and mapping
- `timestamps.rs` (64 nSLOC) - Timestamp handling
- `types.rs` (105 nSLOC) - Data structures and types
- `auth.rs` (66 nSLOC) - Authorization logic
- `events.rs` (55 nSLOC) - Event emissions
- `protocol.rs` (37 nSLOC) - Protocol version management

**Beam Contract (`beam-contract/src/`):**
- `cost.rs` (71 nSLOC) - Fee calculation logic
- `lib.rs` (36 nSLOC) - Main contract

**Pulse Contract (`pulse-contract/src/`):**
- `lib.rs` (No vulnerabilities found)

### Key Findings

| Severity | Count | Description |
|----------|-------|-------------|
| HIGH     | 2     | Critical vulnerabilities with realistic exploitation paths |
| MEDIUM   | 0     | No medium severity issues identified |
| LOW      | 3     | Best practice violations and edge cases |
| NC       | 2     | Code quality and documentation improvements |

---

## High Severity Findings

### [H-01] Asset Index Truncation in v1 Protocol
**File:** `oracle/src/prices.rs`, lines 35, 300  
**Impact:** Data corruption and price retrieval failures for assets with index ≥ 256

The protocol maintains backward compatibility with v1 storage using `u8` asset indices. When assets with indices ≥ 256 are cast to `u8`, truncation occurs causing:
- Incorrect price storage/retrieval
- Data collision between assets
- Potential financial losses for dependent contracts

**Status:** ✓ Verified with mathematical proof

### [H-02] Integer Overflow in Cross-Price Calculation
**File:** `oracle/src/prices.rs`, line 338  
**Impact:** DoS and incorrect pricing for cross-asset calculations

The `fixed_div_floor()` function performs unchecked multiplication when adjusting precision for cross-price calculations. With realistic high-value assets (e.g., BTC at $60,000 with 18 decimals), intermediate calculations overflow i128::MAX, causing panic or incorrect results.

**Calculation:** 6 × 10²² × 10¹⁶ = 6 × 10³⁸ > i128::MAX (1.7 × 10³⁸)

**Status:** ✓ Verified with mathematical proof

---

## Low Severity Findings

### [L-01] Token Burn Before Validation
**File:** `oracle/src/assets.rs`, lines 138-143

The `extend_ttl()` function burns user tokens before validating the extension calculation, potentially causing token loss if validation fails.

### [L-02] Missing Overflow Protection in Cost Calculation
**File:** `beam-contract/src/cost.rs`, line 89

Cost calculation lacks checked arithmetic, though overflow requires extreme parameter values.

### [L-03] TWAP Summation Lacks Overflow Protection
**File:** `oracle/src/prices.rs`, lines 257-258

Time-weighted average price calculation could overflow with extreme values, though highly unlikely in practice.

---

## Non-Critical Findings

### [NC-01] Documentation Inconsistency
**Files:** `README.md` vs `oracle/src/assets.rs`, line 5

Documentation states 256 asset limit while code implements 1000 asset limit.

### [NC-02] Inconsistent Error Handling
**File:** `oracle/src/prices.rs`, line 329

The `fixed_div_floor()` function uses direct `panic!()` instead of the error enum pattern used elsewhere.

---

## Report Structure

```
bug-reports/
├── README.md (this file)
├── 001-asset-index-truncation-v1-protocol.md
├── 004-integer-overflow-cross-price-calculation.md
└── QA-report.md
```

Each bug report contains:
- Detailed vulnerability description
- Proof of Concept (POC) with runnable code
- Mathematical analysis and impact assessment
- Specific remediation recommendations
- Code references with file paths and line numbers

---

## Methodology

1. **Code Review:** Systematic analysis of all in-scope files
2. **Pattern Analysis:** Identification of unsafe arithmetic operations and type conversions
3. **Cross-Reference:** Verification against known issues and protocol invariants
4. **Mathematical Validation:** Calculation of overflow thresholds and edge cases
5. **Test Analysis:** Review of existing test coverage for vulnerabilities
6. **Multi-Level Validation:** Two-stage verification process for accuracy

---

## Recommendations Summary

### Critical (Immediate Action Required)

1. **Fix H-01:** Implement proper validation in v1 compatibility layer or deprecate v1 support
2. **Fix H-02:** Add checked arithmetic to `fixed_div_floor()` function

### High Priority

3. Reorder operations in `extend_ttl()` to validate before token burn
4. Add comprehensive overflow protection across all arithmetic operations
5. Resolve documentation-code discrepancies

### General Improvements

6. Implement consistent error handling patterns
7. Add overflow-specific test cases
8. Consider safe math library for critical calculations
9. Add input validation for user-provided parameters

---

## Audit Limitations

This audit focused exclusively on the in-scope files listed in `info.txt`. The following were explicitly excluded:
- Test files and mock implementations
- Out-of-scope contract files
- Third-party dependencies
- Deployment and infrastructure code

Known issues documented in the protocol's `info.txt` were not re-reported:
- Administrator Mistakes (admin key compromise scenarios)
- Oracle Data Staleness (external data provider issues)

---

## Conclusion

The Reflector Oracle protocol demonstrates solid architecture but contains two critical vulnerabilities requiring immediate attention. The HIGH severity findings involve realistic exploitation scenarios that could lead to data corruption and denial of service.

The protocol maintainers should prioritize:
1. Addressing both HIGH severity bugs before production deployment
2. Implementing comprehensive overflow protection
3. Enhancing test coverage for edge cases
4. Resolving documentation inconsistencies

Upon remediation of the identified issues, the protocol would significantly improve its security posture and reliability.

---

**Contact:** For questions or clarifications regarding this audit, please refer to the individual bug report files for detailed technical information and POCs.

**Date:** November 4, 2025
