# Digital Asset Reserve System

A Clarity smart contract for managing a digital asset reserve system with vault storage, trading, deposits, and user certification features.

## Overview

VaultCoin is a comprehensive digital asset management system that allows users to:
- Store assets in personal vaults
- Create and trade asset offers
- Deposit assets to earn yield
- Freeze assets for a specified duration
- Build trust scores through transactions
- Get certified by the contract owner

## Contract Constants

### Error Codes
- `u100` - Unauthorized access
- `u101` - Insufficient balance
- `u102` - Transaction failed
- `u103` - Invalid price
- `u104` - Invalid amount
- `u105` - Invalid percentage
- `u106` - Redemption failed
- `u107` - Cannot transfer to same address
- `u108` - Supply limit reached
- `u109` - Invalid limit
- `u110` - Assets still locked
- `u111` - User not verified
- `u112` - User already verified
- `u113` - Reward distribution error

## Key Features

### 1. Asset Management

#### Vault Balance
Users maintain a vault balance that holds their assets. Assets can be:
- Bought from other users
- Deposited for yield generation
- Frozen for future release
- Redeemed for account balance
- Transferred in batches

#### Account Balance
Separate account balance used for:
- Purchasing assets from offers
- Receiving redemption payouts
- Collecting yield rewards
- Receiving verification bonuses

### 2. Trading System

#### Create Offer
```clarity
(create-offer (amount uint) (price uint))
```
List assets for sale at a specified price. Multiple offers from the same user accumulate.

#### Cancel Offer
```clarity
(cancel-offer (amount uint))
```
Remove assets from your active offers.

#### Buy Assets
```clarity
(buy-assets (seller principal) (amount uint))
```
Purchase assets from another user's offer. Includes:
- Service fee (default 5%)
- Trust score increase for seller
- Automatic vault and account balance updates

### 3. Redemption System

```clarity
(redeem-assets (amount uint))
```
Convert vault assets back to account balance at the redemption rate (default 90% of asset price).

### 4. Deposit & Yield

#### Deposit Assets
```clarity
(deposit-assets (amount uint))
```
Move assets from vault to deposit storage to start earning yield.

#### Withdraw Assets
```clarity
(withdraw-assets (amount uint))
```
Withdraw deposited assets and receive yield bonus calculated as:
```
bonus = (amount × yield-rate × duration) / 10000
```
Where duration is measured in blocks.

### 5. Asset Freezing

#### Freeze Assets
```clarity
(freeze-assets (amount uint) (blocks uint))
```
Lock assets for a specified number of blocks. Useful for:
- Long-term holding commitments
- Collateral requirements
- Forced savings mechanisms

#### Unfreeze Assets
```clarity
(unfreeze-assets)
```
Release frozen assets back to vault after the lock period expires.

### 6. User Certification

```clarity
(certify-user (user principal))
```
Owner-only function to certify users, providing:
- Certification status
- +100 trust score
- Verification bonus to account balance (default 50)

### 7. Batch Transfers

```clarity
(transfer-batch (recipients (list 10 {to: principal, qty: uint})))
```
Transfer assets to up to 10 recipients in a single transaction.

## Configuration Parameters

### Owner-Controlled Variables

| Parameter | Default | Description | Setter Function |
|-----------|---------|-------------|-----------------|
| `asset-price` | 100 | Base price per asset unit | `set-asset-price` |
| `service-fee` | 5 | Trading fee percentage (0-100) | `set-service-fee` |
| `redemption-rate` | 90 | Redemption percentage (0-100) | `set-redemption-rate` |
| `supply-cap` | 1,000,000 | Maximum circulating supply | `set-supply-cap` |
| `holder-limit` | 10,000 | Maximum holders | `set-holder-limit` |
| `yield-rate` | 10 | Deposit yield rate | `set-yield-rate` |
| `verify-bonus` | 50 | Certification reward | `set-verify-bonus` |

## Read-Only Functions

- `get-asset-price` - Current asset price
- `get-service-fee` - Trading fee percentage
- `get-redemption-rate` - Redemption rate percentage
- `get-vault-balance (user)` - User's vault balance
- `get-account-balance (user)` - User's account balance
- `get-asset-offer (user)` - User's active offer
- `get-circulating-supply` - Total assets in offers
- `get-supply-cap` - Maximum supply limit
- `get-deposited-assets (user)` - User's deposits and deposit height
- `get-frozen-assets (user)` - User's frozen assets and release block
- `get-trust-score (user)` - User's trust score
- `is-certified (user)` - User's certification status
- `get-holder-limit` - Maximum number of holders

## Trust Score System

Users build trust through:
- Successful sales (+1 per transaction)
- Certification by owner (+100)

Trust scores can be used by external systems to evaluate user reliability.

## Usage Examples

### Basic Trading Flow
1. User A creates an offer: `(create-offer u100 u150)`
2. User B buys assets: `(buy-assets userA u50)`
3. User B receives 50 assets in vault
4. User A receives payment in account balance
5. Contract owner receives service fee

### Yield Generation Flow
1. User deposits assets: `(deposit-assets u1000)`
2. Wait for blocks to pass
3. Withdraw with bonus: `(withdraw-assets u1000)`
4. Receive original assets + yield bonus

### Redemption Flow
1. User has assets in vault
2. Redeem assets: `(redeem-assets u100)`
3. Receive 90% of asset value in account balance
4. Assets transferred to contract owner's vault

## Security Considerations

- Only contract owner can modify configuration parameters
- All transfers validate sufficient balances before execution
- Supply cap prevents unlimited asset creation through offers
- Frozen assets cannot be accessed until release block
- Same-address trading prevented
- All state changes are atomic within transactions

## Development

Written in Clarity for the Stacks blockchain. Deploy using Clarinet or Stacks CLI.

### Prerequisites
- Stacks blockchain node or testnet access
- Clarity development environment

### Testing
Ensure thorough testing of:
- Edge cases with zero balances
- Supply cap enforcement
- Frozen asset timing
- Batch transfer limits
- Yield calculation accuracy
