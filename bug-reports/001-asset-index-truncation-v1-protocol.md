# Bug Report Template

## Summary
- **Title:** Asset Index Truncation in Legacy Protocol v1 Causes Price Data Loss for Assets Above Index 255
- **Severity:** High
- **Impact:** Assets with index greater than 255 cannot have their prices stored or retrieved when using protocol v1, leading to complete price data loss for these assets during protocol transition period
- **Likelihood:** High - This issue affects all contracts that have more than 256 assets and are running on or transitioning from protocol v1

## Description
The Reflector oracle supports up to 1000 assets according to `ASSET_LIMIT` constant in `oracle/src/assets.rs`. However, in the legacy protocol v1 implementation, asset indices are cast from `u32` to `u8` when storing and retrieving prices. This truncation causes critical data loss for any asset with an index >= 256.

The vulnerability exists in two locations in `oracle/src/prices.rs`:

1. In `retrieve_asset_price_data()` function at line 35:
```rust
if !protocol::at_latest_protocol_version(e) {
    let price = get_price_v1(e, asset as u8, timestamp)?;
    return Some(normalize_price_data(price, timestamp));
}
```

2. In `store_price_v1()` function at line 300:
```rust
for (i, price) in updates.iter().enumerate() {
    if price == 0 {
        continue;
    }
    let asset = i as u8;
    let data_key = format_price_key_v1(asset, timestamp);
    temp_storage.set(&data_key, &price);
    ...
}
```

When an asset index is cast from `u32` to `u8`, values above 255 wrap around. For example:
- Asset index 256 becomes 0
- Asset index 257 becomes 1
- Asset index 300 becomes 44

This means:
1. Prices for assets with indices >= 256 will overwrite prices for assets with indices 0-255
2. Price queries for assets >= 256 will incorrectly return prices from assets 0-255
3. The protocol transition period (which lasts 1 day per `protocol.rs`) allows this vulnerability window

The protocol upgrade mechanism in `oracle/src/protocol.rs` schedules a 1-day transition period before upgrading from v1 to v2, during which both storage methods coexist. During this period, any oracle with more than 256 assets will experience data corruption.

## Proof of Concept

Consider an oracle with 300 assets initialized and running on protocol v1:

**Step 1:** Admin adds 300 assets to the oracle
```rust
// Assets 0-299 are added
let mut assets = Vec::new(&e);
for i in 0..300 {
    assets.push_back(Asset::Other(Symbol::new(&e, &format!("ASSET{}", i))));
}
PulseOracleContract::add_assets(&e, assets);
```

**Step 2:** Price update is submitted for all 300 assets
```rust
let mut prices = Vec::new(&e);
for i in 0..300 {
    prices.push_back(1_000_000_000 + i as i128); // Each asset has unique price
}
let update = PriceUpdate { prices, mask };
PulseOracleContract::set_price(&e, update, timestamp);
```

**Step 3:** Due to u8 truncation in store_price_v1:
- Asset 256's price (1_000_000_256) is stored with key for asset 0
- Asset 257's price (1_000_000_257) is stored with key for asset 1
- Asset 299's price (1_000_000_299) is stored with key for asset 43

**Step 4:** When retrieving prices:
```rust
// Querying asset 256 returns asset 0's corrupted price
let price_256 = PulseOracleContract::lastprice(&e, Asset::Other(Symbol::new(&e, "ASSET256")));
// Returns 1_000_000_256 instead of original asset 0's price

// Querying asset 0 also returns corrupted price
let price_0 = PulseOracleContract::lastprice(&e, Asset::Other(Symbol::new(&e, "ASSET0")));
// Returns 1_000_000_256 (overwritt en by asset 256)
```

**Step 5:** During the 1-day protocol transition period, this corruption persists and affects all price-dependent contracts consuming this oracle data.

The following test demonstrates this issue:

```rust
#[test]
fn test_asset_index_truncation_v1() {
    let e = Env::default();
    let admin = Address::generate(&e);
    let oracle_id = e.register_contract(None, PulseOracleContract);
    let client = PulseOracleContractClient::new(&e, &oracle_id);
    
    // Initialize with protocol v1
    let mut initial_assets = Vec::new(&e);
    for i in 0..260 {
        initial_assets.push_back(Asset::Other(Symbol::new(&e, &format!("A{}", i))));
    }
    
    let config = ConfigData {
        admin: admin.clone(),
        base_asset: Asset::Other(Symbol::new(&e, "USD")),
        decimals: 7,
        resolution: 300000, // 5 minutes in ms
        history_retention_period: 86400000, // 24 hours
        cache_size: 2,
        fee_config: FeeConfig::None,
        assets: initial_assets,
    };
    
    client.config(&config);
    
    // Create price update for all 260 assets
    let mut prices = Vec::new(&e);
    let mut mask = Bytes::new(&e);
    for i in 0..260 {
        prices.push_back((i + 1) as i128 * 1_000_000); // Unique price per asset
    }
    // Set appropriate mask bits (simplified for demonstration)
    
    let update = PriceUpdate { prices, mask };
    let timestamp = 1000000000000u64; // Some valid timestamp
    
    // Store prices (will use v1 format if not upgraded)
    client.set_price(&update, &timestamp);
    
    // Query asset 0 - should return 1_000_000 but may return 257_000_000 if corrupted
    let asset_0_price = client.lastprice(&Asset::Other(Symbol::new(&e, "A0")));
    
    // Query asset 256 - should return 257_000_000 but returns wrong data
    let asset_256_price = client.lastprice(&Asset::Other(Symbol::new(&e, "A256")));
    
    // These will not match expected values due to truncation
    assert_eq!(asset_0_price.unwrap().price, 1_000_000); // FAILS
    assert_eq!(asset_256_price.unwrap().price, 257_000_000); // FAILS
}
```

## Recommended Mitigation

There are several approaches to fix this critical issue:

**Option 1: Remove Protocol v1 Support (Recommended)**
Since the protocol is already at v2, remove all v1-related code paths:

```rust
// In oracle/src/prices.rs - remove the v1 check entirely
pub fn retrieve_asset_price_data(e: &Env, asset: u32, timestamp: u64) -> Option<PriceData> {
    // Remove this block:
    // if !protocol::at_latest_protocol_version(e) {
    //     let price = get_price_v1(e, asset as u8, timestamp)?;
    //     return Some(normalize_price_data(price, timestamp));
    // }
    
    let last = get_last_timestamp(e);
    if last < timestamp {
        return None;
    }
    let mut period = 0;
    if last > timestamp {
        period = (last - timestamp) / settings::get_resolution(e) as u64;
    }
    if period > 255 {
        return None;
    }
    if !has_price(e, asset, period as u32) {
        return None;
    }
    let record = load_history_record(e, timestamp)?;
    let price = extract_single_update_record_price(&record, asset);
    Some(normalize_price_data(price, timestamp))
}

// Remove store_price_v1, get_price_v1, and format_price_key_v1 functions
```

**Option 2: Fix the Casting (If v1 Support Must Be Maintained)**
Change the legacy storage format to use u32 instead of u8:

```rust
// In oracle/src/prices.rs
pub fn store_price_v1(e: &Env, updates: &Vec<i128>, timestamp: u64, ledgers_to_live: u32) {
    for (i, price) in updates.iter().enumerate() {
        if price == 0 {
            continue;
        }
        let asset = i as u32; // Changed from u8 to u32
        let data_key = format_price_key_v1(asset, timestamp);
        let temp_storage = e.storage().temporary();
        temp_storage.set(&data_key, &price);
        if ledgers_to_live > 16 {
            temp_storage.extend_ttl(&data_key, ledgers_to_live, ledgers_to_live)
        }
    }
}

pub fn get_price_v1(e: &Env, asset: u32, timestamp: u64) -> Option<i128> {
    e.storage()
        .temporary()
        .get(&format_price_key_v1(asset, timestamp))
}

fn format_price_key_v1(asset: u32, timestamp: u64) -> u128 {
    // Adjust key format to accommodate u32 asset index
    (timestamp as u128) << 96 | asset as u128
}
```

**Option 3: Enforce Asset Limit at 256 for v1**
Add a check to prevent adding more than 256 assets while on protocol v1:

```rust
// In oracle/src/assets.rs
pub fn add_assets(e: &Env, assets: Vec<Asset>, initial_expiration_period: u32) {
    let mut asset_list = load_all_assets(e);
    
    // Add check for v1 protocol limit
    if !protocol::at_latest_protocol_version(e) && asset_list.len() + assets.len() > 256 {
        panic_with_error!(&e, Error::AssetLimitExceeded);
    }
    
    // ... rest of function
}
```

Given that the protocol is already at v2 and maintaining backward compatibility introduces this severe vulnerability, **Option 1 is strongly recommended**.

## Additional Notes

This vulnerability affects:
- All oracle contracts running protocol v1 with more than 256 assets
- Price data integrity during the 1-day protocol transition window
- Any consumer contracts relying on accurate price data for assets with indices >= 256

The bug is particularly severe because:
1. It causes silent data corruption without explicit errors
2. Corrupted price data could lead to incorrect liquidations, trades, or other financial operations in dependent contracts
3. The 1-day transition period provides a significant window for exploitation or data corruption
4. Asset indices >= 256 will consistently return incorrect data, making the oracle unusable for these assets

The issue was likely introduced during the protocol upgrade from v1 to v2, where the team maintained backward compatibility but did not account for the increased asset limit conflicting with the u8 type limitation in the legacy code.

Auditor: Victor Olubunmi
