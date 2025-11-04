# QA Report

## Summary
This report contains low-severity findings and code quality improvements for the Reflector Oracle protocol. These issues do not pose immediate security risks but represent best practices violations or potential edge cases that could cause issues under extreme conditions.

---

## [L-01] Token Burn Occurs Before Calculation Validation in extend_ttl()

### Impact
Users could lose tokens if the extension calculation fails after token burn, though this requires astronomically high token amounts.

### Description
In `oracle/src/assets.rs`, the `extend_ttl()` function burns user tokens before validating that the extension calculation will not overflow:

```rust
// Line 139 - Tokens burned first
TokenClient::new(&e, &xrf).burn(&sponsor, &amount);

// Line 141 - Calculation that could fail
let bump = amount * 86400000 / fee; // in milliseconds

// Line 143 - Validation after burn
if bump <= 0 {
    e.panic_with_error(Error::InvalidAmount);
}
```

If `amount * 86400000` overflows (requires amount > 1.97 × 10^33), the calculation wraps around and may produce a value <= 0, causing panic AFTER tokens are already burned.

### Location
`oracle/src/assets.rs`, lines 138-143

### Recommendation
Validate calculation before burning tokens:

```rust
// Calculate and validate FIRST
let bump_temp = amount.checked_mul(86400000)
    .unwrap_or_else(|| e.panic_with_error(Error::InvalidAmount));
let bump = bump_temp / fee;

if bump <= 0 || bump > u64::MAX as i128 {
    e.panic_with_error(Error::InvalidAmount);
}

// Validate final addition won't overflow
let new_expiration = asset_expiration.checked_add(bump as u64)
    .unwrap_or_else(|| e.panic_with_error(Error::InvalidAmount));

// NOW safe to burn tokens - all validation passed
TokenClient::new(&e, &xrf).burn(&sponsor, &amount);

// Apply the validated extension
expiration.set(asset_index, new_expiration);
```

---

## [L-02] Missing Overflow Protection in Cost Calculation

### Impact
Invocation cost calculation could overflow with extreme parameters, though unlikely in practice.

### Description
In `beam-contract/src/cost.rs`, the cost calculation multiplies large values without overflow protection:

```rust
// Line 89
cost = cost * (SCALE + (periods - 1) as i128 * period_modifier) / SCALE;
```

While overflow requires impossibly large values with default configuration, admin-configurable costs could make this more accessible in edge cases.

### Location
`beam-contract/src/cost.rs`, line 89

### Recommendation
Add checked arithmetic:

```rust
if period_modifier > 0 {
    let periods_minus_one = (periods - 1) as i128;
    
    let period_cost = periods_minus_one
        .checked_mul(period_modifier)
        .expect("Period cost overflow");
    
    let multiplier = SCALE
        .checked_add(period_cost)
        .expect("Multiplier overflow");
    
    let total = cost
        .checked_mul(multiplier)
        .expect("Cost multiplication overflow");
    
    cost = total / SCALE;
}
```

---

## [L-03] TWAP Summation Lacks Overflow Protection

### Impact
TWAP calculation could overflow with extreme price values, though requires unrealistic scenarios.

### Description
In `oracle/src/prices.rs`, the TWAP calculation sums prices without checked arithmetic:

```rust
// Line 257
let sum: i128 = prices.iter().map(|price_data| price_data.price).sum();
Some(sum / prices.len() as i128)
```

For overflow with 20 records (max), each price must exceed 8.5 × 10^36, which is unrealistic. However, defensive programming suggests using checked operations.

### Location
`oracle/src/prices.rs`, lines 257-258

### Recommendation
Use checked addition:

```rust
let mut sum: i128 = 0;
for price_data in prices.iter() {
    sum = sum.checked_add(price_data.price)
        .unwrap_or_else(|| return None); // Return None on overflow
}
Some(sum / prices.len() as i128)
```

---

## [NC-01] Documentation Inconsistency: Asset Limit Mismatch

### Impact
Confusion about actual asset limits; potential deployment with wrong assumptions.

### Description
The README.md states:
> "Each oracle contract can support up to 256 assets and retain up to 256 historical update records"

However, the code in `oracle/src/assets.rs` defines:
```rust
const ASSET_LIMIT: u32 = 1000; //current limit
```

This inconsistency creates confusion about the actual supported asset count.

### Location
- Documentation: `README.md`, invariants section
- Code: `oracle/src/assets.rs`, line 5

### Recommendation
Update README to reflect actual limit:
```markdown
- Each oracle contract can support up to 1000 assets and retain up to 256 historical update records
```

Or if 256 is intended, add enforcement in code:
```rust
const ASSET_LIMIT: u32 = 256; // Protocol maximum
```

---

## [NC-02] Inconsistent Error Handling in Division by Zero

### Impact
Code quality; potential for inconsistent behavior.

### Description
The `fixed_div_floor()` function uses `panic!()` directly instead of the error enum:

```rust
// Line 329
if dividend <= 0 || divisor <= 0 {
    panic!("invalid division arguments")
}
```

Other functions use `panic_with_error!(&e, Error::...)` for consistency.

### Location
`oracle/src/prices.rs`, line 329

### Recommendation
Either:
1. Accept `&Env` parameter and use error enum
2. Document why direct panic is appropriate here
3. Ensure validation happens before calling this function

---

## Additional Recommendations

### 1. Add Comprehensive Input Validation
Consider adding range checks for:
- `decimals` parameter (reasonable max like 18 or 27)
- `resolution` parameter (minimum and maximum values)
- `cache_size` parameter (reasonable limits)

### 2. Consider Using Safe Math Library
For critical arithmetic operations, consider using a safe math library or wrapper functions that consistently use checked operations.

### 3. Add Overflow Tests
Include test cases that specifically target overflow conditions to ensure proper handling.

---

## Conclusion

All issues identified in this QA report are low severity and do not pose immediate security risks. They represent:
- Best practice violations (validate before irreversible operations)
- Defensive programming improvements (checked arithmetic)
- Documentation consistency (README vs code)
- Code quality improvements (consistent error handling)

None of these issues are exploitable under normal operating conditions but addressing them would improve overall code robustness and maintainability.

Auditor: Victor Olubunmi
