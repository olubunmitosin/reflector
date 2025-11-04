# Bug Report Template

## Summary
- **Title:** Integer Overflow in fixed_div_floor Cross-Price Calculation Can Cause Panic or Incorrect Prices
- **Severity:** High
- **Impact:** Cross-price calculations can panic or return incorrect prices when dealing with large price values, causing DoS for price queries and potential financial losses for contracts relying on these prices
- **Likelihood:** Medium - Occurs with high-value assets or when price precision is high, which is common in crypto markets

## Description
The `fixed_div_floor()` function in `oracle/src/prices.rs` (lines 328-345) performs division with precision adjustment for cross-price calculations. The function multiplies the dividend by powers of 10 to maintain precision before dividing:

```rust
pub fn fixed_div_floor(dividend: i128, divisor: i128, decimals: u32) -> i128 {
    if dividend <= 0 || divisor <= 0 {
        panic!("invalid division arguments")
    }
    let ashift = core::cmp::min(38 - dividend.ilog10(), decimals);
    let bshift = core::cmp::max(decimals - ashift, 0);

    let mut vdividend = dividend;
    let mut vdivisor = divisor;
    if ashift > 0 {
        vdividend *= 10_i128.pow(ashift);  // LINE 338 - VULNERABLE - Can overflow i128
    }
    if bshift > 0 {
        vdivisor /= 10_i128.pow(bshift);
    }
    vdividend / vdivisor
}
```

**Vulnerable Location:** `oracle/src/prices.rs`, line 338

The vulnerability exists in the line `vdividend *= 10_i128.pow(ashift)`. When the original dividend is large and ashift is non-zero, this multiplication can overflow i128::MAX without any checked arithmetic, causing panic or wrap-around.

This function is used in `load_cross_price()` (lines 289-303) to calculate the ratio between two asset prices:

```rust
pub fn load_cross_price(
    e: &Env,
    asset_pair_indexes: (u32, u32),
    timestamp: u64,
    decimals: u32,
) -> Option<PriceData> {
    let (base_asset, quote_asset) = asset_pair_indexes;
    
    if base_asset == quote_asset {
        return Some(normalize_price_data(10i128.pow(decimals), timestamp));
    }
    
    let base_asset_price = retrieve_asset_price_data(e, base_asset, timestamp)?;
    let quote_asset_price = retrieve_asset_price_data(e, quote_asset, timestamp)?;

    // VULNERABLE CALL
    Some(normalize_price_data(
        fixed_div_floor(base_asset_price.price, quote_asset_price.price, decimals),
        timestamp,
    ))
}
```

This affects all cross-price queries in both PulseOracleContract and BeamOracleContract:
- `x_last_price()` - Most recent cross price
- `x_price()` - Cross price at specific timestamp  
- `x_prices()` - Multiple cross price records
- `x_twap()` - Time-weighted average cross price

## Proof of Concept

**Scenario 1: Overflow with high-value asset prices**

```rust
#[test]
#[should_panic(expected = "invalid division arguments")]
fn test_cross_price_overflow() {
    let e = Env::default();
    let contract_id = e.register_contract(None, PulseOracleContract);
    let client = PulseOracleContractClient::new(&e, &contract_id);
    
    let admin = Address::generate(&e);
    
    // Setup with two assets
    let btc = Asset::Other(Symbol::new(&e, "BTC"));
    let low_value = Asset::Other(Symbol::new(&e, "SHIB")); // Low value token
    
    let config = ConfigData {
        admin: admin.clone(),
        base_asset: Asset::Other(Symbol::new(&e, "USD")),
        decimals: 18, // High precision
        resolution: 300000,
        history_retention_period: 86400000,
        cache_size: 2,
        fee_config: FeeConfig::None,
        assets: vec![&e, btc.clone(), low_value.clone()],
    };
    
    client.config(&config);
    
    // Set prices where BTC is very high value and SHIB very low
    // With 18 decimals precision:
    // BTC price: $60,000 = 60_000 * 10^18 = 6 × 10^22
    // SHIB price: $0.000001 = 1 * 10^12 (in 18 decimal format)
    
    let btc_price = 60_000_000_000_000_000_000_000i128; // 60k with 18 decimals
    let shib_price = 1_000_000_000_000i128; // 0.000001 with 18 decimals
    
    // Create price update
    let mut prices = Vec::new(&e);
    let mut mask = Bytes::new(&e);
    prices.push_back(btc_price);
    prices.push_back(shib_price);
    // Set mask appropriately
    
    let update = PriceUpdate { prices, mask };
    let timestamp = e.ledger().timestamp() * 1000;
    
    client.set_price(&update, &timestamp);
    
    // Query cross price BTC/SHIB
    // This will call fixed_div_floor(btc_price, shib_price, 18)
    // dividend = 6 × 10^22
    // divisor = 1 × 10^12
    // decimals = 18
    
    // In fixed_div_floor:
    // ashift = min(38 - log10(6 × 10^22), 18)
    //        = min(38 - 22, 18) 
    //        = min(16, 18)
    //        = 16
    
    // vdividend = 6 × 10^22 * 10^16 = 6 × 10^38
    // This is close to i128::MAX (1.7 × 10^38) and will overflow with slightly larger values!
    
    let result = client.x_last_price(&btc, &low_value);
    // If values are large enough, this will panic
}
```

**Scenario 2: Demonstration of overflow threshold**

```rust
#[test]
fn test_fixed_div_floor_overflow_boundary() {
    // Test the fixed_div_floor function directly
    use oracle::prices::fixed_div_floor;
    
    let decimals = 18u32;
    
    // i128::MAX = 170,141,183,460,469,231,731,687,303,715,884,105,727
    // Let's say dividend = 10^22 (large but reasonable for 18 decimal precision)
    let dividend = 10_000_000_000_000_000_000_000i128; // 10^22
    let divisor = 1_000_000_000_000i128; // 10^12
    
    // Calculate ashift
    // dividend.ilog10() = 22
    // ashift = min(38 - 22, 18) = min(16, 18) = 16
    
    // vdividend would be: dividend * 10^16 = 10^22 * 10^16 = 10^38
    // 10^38 = 100,000,000,000,000,000,000,000,000,000,000,000,000
    // This is less than i128::MAX, so it works
    
    let result1 = fixed_div_floor(dividend, divisor, decimals);
    println!("Result 1: {}", result1); // Should succeed
    
    // Now with a larger dividend
    let large_dividend = 50_000_000_000_000_000_000_000i128; // 5 × 10^22
    
    // ashift = min(38 - 22, 18) = 16 (same)
    // vdividend = 5 × 10^22 * 10^16 = 5 × 10^38
    // 5 × 10^38 = 500,000,000,000,000,000,000,000,000,000,000,000,000
    // This exceeds i128::MAX (1.7 × 10^38) and will overflow!
    
    let result2 = fixed_div_floor(large_dividend, divisor, decimals);
    // This will either panic or return incorrect value due to overflow
}
```

**Practical Real-World Example:**

Consider calculating BTC/SATS cross-price where:
- BTC price: $60,000 with 18 decimals = 60,000 × 10^18 = 6 × 10^22
- SATS price: $0.00000001 with 18 decimals = 10^10
- Oracle decimals: 18

In `fixed_div_floor(6 × 10^22, 10^10, 18)`:
```
dividend.ilog10() = 22
ashift = min(38 - 22, 18) = min(16, 18) = 16

vdividend = 6 × 10^22 × 10^16 = 6 × 10^38

But i128::MAX ≈ 1.7 × 10^38
```

So we're dangerously close to overflow. If BTC price goes to $100k:
```
dividend = 10^5 × 10^18 = 10^23
ashift = min(38 - 23, 18) = min(15, 18) = 15
vdividend = 10^23 × 10^15 = 10^38 (still close)
```

With multiple high-value assets or higher precision, overflow becomes guaranteed.

## Recommended Mitigation

**Option 1: Use checked arithmetic with error handling**

```rust
pub fn fixed_div_floor(dividend: i128, divisor: i128, decimals: u32) -> i128 {
    if dividend <= 0 || divisor <= 0 {
        panic!("invalid division arguments")
    }
    
    let ashift = core::cmp::min(38 - dividend.ilog10(), decimals);
    let bshift = core::cmp::max(decimals - ashift, 0);

    let mut vdividend = dividend;
    let mut vdivisor = divisor;
    
    if ashift > 0 {
        let shift_multiplier = 10_i128.pow(ashift);
        // Use checked multiplication to detect overflow
        vdividend = vdividend
            .checked_mul(shift_multiplier)
            .expect("fixed_div_floor: dividend overflow");
    }
    
    if bshift > 0 {
        vdivisor /= 10_i128.pow(bshift);
    }
    
    vdividend / vdivisor
}
```

**Option 2: Use safer calculation approach with i256 or BigInt**

For Stellar/Soroban, consider using higher precision types:

```rust
use soroban_sdk::U256;

pub fn fixed_div_floor(e: &Env, dividend: i128, divisor: i128, decimals: u32) -> i128 {
    if dividend <= 0 || divisor <= 0 {
        panic!("invalid division arguments")
    }
    
    // Convert to U256 for safe large number arithmetic
    let div_u256 = U256::from_i128(e, dividend);
    let divisor_u256 = U256::from_i128(e, divisor);
    
    // Calculate shift
    let ashift = core::cmp::min(38 - dividend.ilog10(), decimals);
    let shift_multiplier = U256::from_i128(e, 10_i128.pow(ashift));
    
    // Perform calculation in U256 space (no overflow)
    let scaled_dividend = div_u256.mul(&shift_multiplier);
    let result_u256 = scaled_dividend.div(&divisor_u256);
    
    // Convert back to i128, checking bounds
    result_u256.try_into_i128()
        .expect("fixed_div_floor: result out of range")
}
```

**Option 3: Adjust precision calculation to prevent overflow**

```rust
pub fn fixed_div_floor(dividend: i128, divisor: i128, decimals: u32) -> i128 {
    if dividend <= 0 || divisor <= 0 {
        panic!("invalid division arguments")
    }
    
    // Calculate safe shift that won't overflow
    let dividend_digits = dividend.ilog10();
    let max_safe_shift = (127 - dividend_digits.ilog2()) as u32; // i128 has 127 bits for magnitude
    let ashift = core::cmp::min(core::cmp::min(38 - dividend_digits, decimals), max_safe_shift);
    let bshift = core::cmp::max(decimals - ashift, 0);

    let mut vdividend = dividend;
    let mut vdivisor = divisor;
    
    if ashift > 0 {
        let shift_multiplier = 10_i128.pow(ashift);
        // Now safe because we calculated max_safe_shift
        vdividend *= shift_multiplier;
    }
    
    if bshift > 0 {
        vdivisor /= 10_i128.pow(bshift);
    }
    
    vdividend / vdivisor
}
```

**Option 4: Return Option type to handle edge cases gracefully**

```rust
pub fn fixed_div_floor(dividend: i128, divisor: i128, decimals: u32) -> Option<i128> {
    if dividend <= 0 || divisor <= 0 {
        return None;
    }
    
    let ashift = core::cmp::min(38 - dividend.ilog10(), decimals);
    let bshift = core::cmp::max(decimals - ashift, 0);

    let mut vdividend = dividend;
    let mut vdivisor = divisor;
    
    if ashift > 0 {
        // Use checked_mul to safely detect overflow
        vdividend = vdividend.checked_mul(10_i128.pow(ashift))?;
    }
    
    if bshift > 0 {
        vdivisor /= 10_i128.pow(bshift);
    }
    
    Some(vdividend / vdivisor)
}

// Update load_cross_price to handle None
pub fn load_cross_price(
    e: &Env,
    asset_pair_indexes: (u32, u32),
    timestamp: u64,
    decimals: u32,
) -> Option<PriceData> {
    let (base_asset, quote_asset) = asset_pair_indexes;
    
    if base_asset == quote_asset {
        return Some(normalize_price_data(10i128.pow(decimals), timestamp));
    }
    
    let base_asset_price = retrieve_asset_price_data(e, base_asset, timestamp)?;
    let quote_asset_price = retrieve_asset_price_data(e, quote_asset, timestamp)?;

    let cross_price = fixed_div_floor(
        base_asset_price.price, 
        quote_asset_price.price, 
        decimals
    )?; // Propagate None if overflow
    
    Some(normalize_price_data(cross_price, timestamp))
}
```

## Additional Notes

This vulnerability is particularly concerning because:

1. **Silent Failure**: Integer overflow in release mode wraps around silently, producing incorrect prices rather than failing explicitly
2. **Cross-Asset Contagion**: One high-value asset can cause failures for all cross-price queries involving it
3. **DeFi Impact**: Incorrect cross-prices can lead to:
   - Incorrect liquidations in lending protocols
   - Bad trades in DEXes
   - Mispriced derivatives
   - Arbitrage exploitation
4. **Precision Requirements**: Higher precision (more decimals) makes overflow more likely
5. **Market Volatility**: During bull markets when asset prices surge, previously safe calculations become vulnerable

The vulnerability affects:
- `x_last_price()` - Returns wrong price or panics
- `x_price()` - Returns wrong price or panics
- `x_prices()` - Fails or returns array with wrong prices
- `x_twap()` - Incorrect TWAP calculation from wrong cross prices

Real-world vulnerable combinations with 18 decimals:
- BTC ($60k) / SHIB ($0.000001) - Ratio ~10^14
- Any expensive asset / microcap token
- Assets with very different order of magnitudes

The issue was likely introduced because:
1. Cross-price calculation was tested with similar-magnitude asset pairs
2. No stress testing with extreme price ratios
3. Fixed precision arithmetic wasn't validated for overflow at boundaries
4. No consideration for bull market scenarios with 10x-100x price increases

The recommended fix is Option 1 (checked arithmetic) or Option 4 (return Option) for immediate deployment, with consideration of Option 2 (U256) for a more robust long-term solution.

Auditor: Victor Olubunmi
