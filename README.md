# Position Settlement

This document describes how position settlement works in the Ekiden perpetual futures contract, with detailed explanations of funding mechanics, P&L calculations, margin handling, and the payout distribution system for both cross-margin and isolated margin modes.

## Table of Contents

1. Overview
2. Settlement Flow
3. Funding Mechanics
4. Cross-Margin vs Isolated Margin
5. P&L Distribution System
6. Liquidation Checks
7. Examples

## Overview

Position settlement is the core mechanism for updating user positions with new states including:
- Price-based P&L realization
- Funding payments/receipts
- Margin adjustments
- Position closures

The settlement process is triggered via the `settle_position_many` function and handles both cross-margin and isolated margin positions differently, with a sophisticated payout distribution system that prioritizes losses over profits and uses insurance pools for shortfall coverage.

## Settlement Flow

### 1. Entry Point: `settle_position_many`

```move
public entry fun settle_position_many(
    validator_acc: &signer,
    market_addr: address,
    new_positions: vector<vector<u8>>,
    proof: vector<vector<u8>>,
    proof_flags: vector<bool>,
) acquires PerpetualMarketInfo, CrossMarginActiveMarkets
```

This function:
1. Validates merkle proofs for position updates
2. Calls `settle_position_inner` for each position
3. **Immediately processes loss transfers** (users pay losses to collateral)
4. **Batches profit transfers** with insurance pool backing
5. Performs liquidation checks for cross-margin positions

### 2. Two-Phase Settlement Process

The settlement uses a two-phase approach to ensure system solvency:

#### Phase 1: Immediate Loss Collection
```move
// In settle_position_inner - losses transferred immediately
let to_collateral = !margin_delta.is_neg();
let amount = margin_delta.abs().to_u64();
if (to_collateral && amount > 0) {
    // transfer from user vault to collateral
    vault::transfer(
        true,
        market_addr,
        user_addr,
        market.quote_asset_metadata,
        amount
    );
}
```

#### Phase 2: Batch Profit Distribution
```move
// After all positions settled - calculate total payouts needed
let available_payout = if (total_net_payout > 0) {
    prepare_funds_for_payout(market_addr, total_net_payout)
} else { 0 };

// Distribute profits proportionally if shortfall exists
while (i < len) {
    let margin_delta = *margin_deltas.borrow(i);
    if (!margin_delta.is_neg() && amount > 0) {
        let user_payout = math::min(amount, math64::mul_div(amount, available_payout, total_net_payout));
        vault::transfer(false, market_addr, user_addr, quote_asset_metadata, user_payout);
    }
}
```

### 3. Core Settlement: `settle_position_inner`

The settlement logic branches into two main scenarios:

#### Scenario A: Position Closure
When `prev_position.is_some() && new_position.size.is_zero()`

#### Scenario B: Position Creation/Adjustment
When creating new positions or adjusting existing ones

## Funding Mechanics

### Funding Index Accumulation

The funding index accumulates funding rates over time. When the funding rate is positive (mark price > oracle price):
- **Long positions pay funding** (negative P&L impact)
- **Short positions receive funding** (positive P&L impact)

### Funding P&L Calculation

The core funding calculation uses:

```move
public fun compute_total_position_pnl(
    position_price: u64,
    position_size: I64,
    position_funding_index: u64,
    market_mark_price: u64,
    market_funding_index: u64,
    base_asset_scale: u64,
): I64 {
    let price_pnl = compute_pnl(market_mark_price, position_price, position_size, base_asset_scale);
    let funding_pnl = compute_pnl(market_funding_index, position_funding_index, position_size, base_asset_scale).neg();
    
    funding_pnl.add_i64(&price_pnl)
}
```

**Key Formula:**
```
funding_pnl = -((market_funding_index - position_funding_index) * position_size / base_asset_scale)
```

The `.neg()` operation ensures proper funding direction:
- When `market_funding_index > position_funding_index` (positive funding accumulated):
  - Long positions (positive size): `-(positive_diff * positive_size) = negative P&L` ✅
  - Short positions (negative size): `-(positive_diff * negative_size) = positive P&L` ✅

### Funding Examples

#### Example 1: Long Position Pays Funding

```
Initial State:
- Position: 1 BTC long (size = 100_000_000, scaled by 10^8)
- Position funding index: 1000_000000
- Current market funding index: 3000_000000 (funding accumulated)
- Base asset scale: 100_000_000

Calculation:
funding_diff = 3000_000000 - 1000_000000 = 2000_000000
funding_pnl = -((2000_000000 * 100_000_000) / 100_000_000) = -2000_000000
Result: Position loses $2000 to funding
```

#### Example 2: Short Position Receives Funding

```
Same scenario but with short position:
- Position: 1 BTC short (size = -100_000_000)

Calculation:
funding_pnl = -((2000_000000 * -100_000_000) / 100_000_000) = 2000_000000
Result: Position gains $2000 from funding
```

## Cross-Margin vs Isolated Margin

### Cross-Margin Settlement

For cross-margin positions, funding and P&L affect vault balance directly:

#### Position Closure
```move
if (new_position.is_cross) {
    update_cross_margin_active_markets(user_addr, market_addr, false);
    let prev_position = prev_position.destroy_some();
    market_info.positions.remove(position_sid);

    let position_pnl = compute_total_position_pnl(
        prev_position.price,
        prev_position.size,
        prev_position.funding_index,
        close_price,
        new_position.funding_index,
        market.base_asset_scale
    );

    position_pnl.neg() // Negative = user pays, Positive = user receives
}
```

#### Position Adjustment
For cross-margin position adjustments, the system calculates realized P&L based on operation type:

```move
let is_partial_close = prev_position.size.is_neg() == new_position.size.is_neg();
let is_flipping = !is_partial_close && !new_position.size.is_zero();

if (is_partial_close) {
    let closed_size = prev_position.size.sub_i64(&new_position.size);
    let realized_pnl_by_price = compute_pnl(close_price, prev_position.price, closed_size, market.base_asset_scale);
    let realized_pnl_by_funding = compute_pnl(new_position.funding_index, prev_position.funding_index, prev_position.size, market.base_asset_scale).neg();
    
    realized_pnl_by_price.add_i64(&realized_pnl_by_funding)
} else if (is_flipping) {
    // Close full previous position
    compute_total_position_pnl(/* full previous position */)
}
```

### Isolated Margin Settlement

For isolated margin, funding affects position margin directly:

```move
let funding_payment = compute_pnl(
    market.funding_index,
    prev_position_funding_index,
    prev_position_size,
    market.base_asset_scale
).neg();

let prev_position_margin_with_funding = i64::from_u64(prev_position_margin).add_i64(&funding_payment);
let margin_delta = i64::from_u64(new_position.margin).sub_i64(&prev_position_margin_with_funding);
```

**Formula:**
```
adjusted_margin = prev_margin + funding_payment
margin_delta = new_position_margin - adjusted_margin
```

## P&L Distribution System

The contract implements a sophisticated payout system that ensures system solvency through prioritized transfers and insurance pool backing.

### 1. Loss Collection (Immediate)

Losses are collected immediately during position settlement to ensure the system has funds for profit payouts:

```move
// In settle_position_inner
let to_collateral = !margin_delta.is_neg();
let amount = margin_delta.abs().to_u64();
if (to_collateral && amount > 0) {
    // User pays loss immediately - transfer from user vault to collateral
    vault::transfer(
        true,        // to_collateral = true
        market_addr,
        user_addr,
        market.quote_asset_metadata,
        amount
    );
}
```

**Key Characteristics:**
- **Immediate Processing**: Losses transferred during `settle_position_inner`
- **No Shortfall Risk**: Users must have sufficient vault balance or transaction fails
- **Collateral Accumulation**: All losses go to market collateral vault

### 2. Profit Distribution (Batched with Insurance Backing)

Profits are distributed after all positions are settled, with insurance pool backing for shortfalls:

```move
// Calculate total profits needed
let total_net_payout = 0u64;
margin_deltas.for_each_ref(|margin_delta| {
    if (margin_delta.is_neg()) {
        total_net_payout = total_net_payout + margin_delta.abs().to_u64();
    }
});

// Prepare funds with insurance backing
let available_payout = if (total_net_payout > 0) {
    prepare_funds_for_payout(market_addr, total_net_payout)
} else { 0 };

// Distribute profits proportionally
while (i < len) {
    let margin_delta = *margin_deltas.borrow(i);
    if (!margin_delta.is_neg() && amount > 0) {
        let user_payout = math::min(amount, math64::mul_div(amount, available_payout, total_net_payout));
        vault::transfer(false, market_addr, user_addr, quote_asset_metadata, user_payout);
    }
}
```

### 3. Insurance Pool Mechanics

The `prepare_funds_for_payout` function implements a tiered funding approach:

```move
fun prepare_funds_for_payout(market_addr: address, equity_u64: u64): u64 {
    // Take what we can from collateral vault first
    let collateral_balance = vault::total_collateral_vault_balance(market_addr);
    let collateral_payout = math::min(equity_u64, collateral_balance);
    
    let shortfall = equity_u64 - collateral_payout;
    
    // If shortfall exists, use insurance pool
    let insurance_balance = vault::insurance_pool_balance(market_addr);
    
    if (shortfall == 0 || insurance_balance == 0) return collateral_payout;
    
    // Transfer from insurance to collateral to cover shortfall
    let insurance_payout = math::min(shortfall, insurance_balance);
    let asset = vault::withdraw_from_insurance(market_addr, insurance_payout);
    vault::deposit_into_collateral(market_addr, asset);
    
    insurance_payout + collateral_payout
}
```

**Funding Priority:**
1. **Collateral Vault**: Use accumulated collateral from losses first
2. **Insurance Pool**: Cover shortfalls from insurance pool
3. **Proportional Distribution**: If insufficient funds, distribute proportionally

### 4. Shortfall Handling

When total profits exceed available funds (collateral + insurance), users receive proportional payouts:

```move
// Proportional payout calculation
let user_payout = math::min(
    requested_amount,
    math64::mul_div(requested_amount, available_payout, total_net_payout)
);
```

**Example Shortfall Scenario:**
```
Total Profits Requested: $100,000
Available Funds:
- Collateral Vault: $60,000
- Insurance Pool: $30,000
- Total Available: $90,000

Shortfall: $10,000

User A requests $40,000:
- Receives: $40,000 * ($90,000 / $100,000) = $36,000
- Shortfall: $4,000

User B requests $60,000:
- Receives: $60,000 * ($90,000 / $100,000) = $54,000
- Shortfall: $6,000
```

### 5. Transfer Direction Logic

The contract uses boolean flags to determine transfer direction:

```move
// Transfer directions in vault::transfer(to_collateral, market_addr, user_addr, asset, amount)

// Loss: User vault → Market collateral
vault::transfer(true, market_addr, user_addr, quote_asset_metadata, loss_amount);

// Profit: Market collateral → User vault  
vault::transfer(false, market_addr, user_addr, quote_asset_metadata, profit_amount);
```

## Liquidation Checks

### Cross-Margin Liquidation Check
```move
if (is_cross) {
    let (_, _, is_liquidatable) = calculate_cross_margin_account_equity(user_addr, quote_asset_metadata);
    assert!(!is_liquidatable, ERR_POSITION_IS_LIQUIDATABLE);
}
```

### Isolated Margin Liquidation Check
```move
assert!(!is_position_liquidatable_raw(&market, &prev_position), ERR_POSITION_IS_LIQUIDATABLE);
```

**Liquidation Formula:**
```
is_liquidatable = (equity < 0) || (equity < maintenance_margin_requirement)
where maintenance_margin_requirement = position_margin * maintenance_ratio
```

## Examples

### Example 1: Profitable Settlement with Full Payout

```
Settlement Batch:
- User A: +$5,000 profit (cross-margin)
- User B: -$3,000 loss (isolated margin)  
- User C: +$1,500 profit (cross-margin)

Total Profits: $6,500
Total Losses: $3,000
Net Payout Needed: $3,500

Available Funds:
- Collateral Vault (before): $10,000
- Losses Collected: +$3,000
- Collateral Vault (after): $13,000
- Insurance Pool: $5,000

Payout Process:
1. User B pays $3,000 loss immediately → Collateral = $13,000
2. prepare_funds_for_payout($3,500):
   - Collateral covers full amount: $3,500
   - Available payout: $3,500
3. User A receives: $5,000 (full amount)
4. User C receives: $1,500 (full amount)

Final State:
- Collateral Vault: $13,000 - $6,500 = $6,500
- All users receive full payouts
```

### Example 2: Settlement with Insurance Pool Usage

```
Settlement Batch:
- User A: +$15,000 profit
- User B: +$8,000 profit
- User C: -$5,000 loss

Total Profits: $23,000
Total Losses: $5,000
Net Payout Needed: $18,000

Available Funds:
- Collateral Vault (before): $3,000
- Losses Collected: +$5,000
- Collateral Vault (after): $8,000
- Insurance Pool: $12,000

Payout Process:
1. User C pays $5,000 loss → Collateral = $8,000
2. prepare_funds_for_payout($18,000):
   - Collateral provides: $8,000
   - Shortfall: $10,000
   - Insurance covers: $10,000
   - Total available: $18,000
3. Transfer $10,000 from insurance to collateral
4. Users receive full payouts from collateral

Final State:
- Collateral Vault: $8,000 + $10,000 - $23,000 = $-5,000 (temporary)
- Insurance Pool: $12,000 - $10,000 = $2,000
- All users receive full payouts
```

### Example 3: Settlement with Proportional Shortfall

```
Settlement Batch:
- User A: +$20,000 profit
- User B: +$10,000 profit  
- User C: -$8,000 loss

Total Profits: $30,000
Total Losses: $8,000
Net Payout Needed: $22,000

Available Funds:
- Collateral Vault (before): $2,000
- Losses Collected: +$8,000
- Collateral Vault (after): $10,000
- Insurance Pool: $8,000

Payout Process:
1. User C pays $8,000 loss → Collateral = $10,000
2. prepare_funds_for_payout($22,000):
   - Collateral provides: $10,000
   - Insurance provides: $8,000
   - Total available: $18,000
   - Shortfall: $4,000
3. Proportional distribution:
   - User A: $20,000 * ($18,000/$22,000) = $16,364
   - User B: $10,000 * ($18,000/$22,000) = $8,182

Final State:
- Users receive 81.8% of expected profits
- $4,000 shortfall absorbed by users
- System remains solvent
```

### Example 4: Cross-Margin vs Isolated Margin Funding

```
Market State:
- BTC funding index increased from 1000_000000 to 1500_000000
- Positive funding (longs pay shorts)

Cross-Margin User:
- Vault balance: $50,000
- Position: 2 BTC long, margin: $20,000
- Funding payment: -$1,000 (pays funding)
- Settlement: Vault = $50,000 - $1,000 = $49,000
- Position margin: $20,000 (unchanged)

Isolated Margin User:  
- Vault balance: $30,000
- Position: 1 BTC long, margin: $10,000
- Funding payment: -$500 (pays funding)
- Settlement: Position margin = $10,000 - $500 = $9,500
- Vault balance: $30,000 (unchanged)

Result:
- Cross-margin: Funding affects vault directly
- Isolated margin: Funding affects position margin
- Both modes supported in same settlement batch
```

## Key Considerations

1. **Loss Priority**: Losses are collected immediately to ensure system liquidity
2. **Profit Batching**: Profits are distributed after all settlements to enable insurance pool usage
3. **Insurance Backing**: Insurance pools provide automatic shortfall coverage
4. **Proportional Distribution**: Users share shortfall risk proportionally when funds are insufficient
5. **Funding Direction**: The `.neg()` operation ensures correct funding payment direction
6. **Margin Mode Flexibility**: Cross-margin and isolated margin positions can be settled in the same batch
7. **System Solvency**: The two-phase approach prioritizes system solvency over individual profit maximization

This distribution system ensures the perpetual futures protocol remains solvent even during extreme market conditions while providing fair profit distribution and automatic insurance pool utilization.