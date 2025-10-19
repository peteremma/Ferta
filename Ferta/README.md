# Ferta: Agricultural Yield Farming Protocol

A decentralized farming protocol for growing digital crops on the Stacks blockchain. CryptoFarm allows users to plant seeds, cultivate crops, and harvest yields in a sustainable digital agriculture ecosystem.

## Overview

Ferta is a Clarity smart contract deployed on the Stacks blockchain that implements a novel yield farming mechanism using agricultural metaphors. The protocol enables farmers to:

- Create and manage multiple crop fields with different growth characteristics
- Plant digital seeds to initiate crop growth
- Harvest crops based on growth rates and time elapsed
- Earn yields distributed through a fertilizer reserve system
- Interact with a transparent, on-chain farming economy

The contract is designed for both casual participants and farm operators, with tiered permissions and comprehensive state management.

## Features

**For Farmers**
- Plant seeds in available fields with minimal seed requirements
- Monitor crop growth through on-chain calculations
- Harvest crops when ready and claim yields
- Uproot seeds early if needed
- Track personal farming statistics

**For Farm Operators**
- Create and configure new crop fields
- Set growth rates, minimum seed requirements, and harvest times
- Maintain a fertilizer reserve for yield distribution
- Update field parameters dynamically
- Control farm status (open/closed operations)
- Transfer farm ownership securely

**System Features**
- Real-time harvest readiness calculations based on block height
- Multiple simultaneous farming operations
- Transparent on-chain treasury management
- Emergency withdrawal capabilities
- Comprehensive error handling with descriptive error codes

## Getting Started

### Prerequisites

- Stacks wallet (Hiro Wallet, Xverse, or similar)
- STX tokens for planting seeds and paying transaction fees
- Access to Stacks testnet or mainnet

### Deployment

1. Deploy the contract to the Stacks blockchain using Clarinet or Stacks CLI
2. Initialize the contract with the deployer account as the farm owner
3. Create initial crop fields using `create-field`
4. Add fertilizer to the reserve using `add-fertilizer`

### First Steps

1. **Check Farm Status**: Query `is-farm-closed` to ensure the farm is accepting new farmers
2. **Review Available Fields**: Use `get-field-info` to view crop configurations and requirements
3. **Plant Seeds**: Call `plant-seeds` with your desired field and seed amount
4. **Monitor Growth**: Track crop progress with `calculate-ready-harvest`
5. **Harvest Crops**: Call `harvest-crops` when ready to claim your yield

## Smart Contract Architecture

### Data Structures

**Farm State**
- `farm-owner`: Principal account that controls farm operations
- `farm-status`: Boolean indicating if farm is open (false) or closed (true)
- `farm-treasury`: Total STX accumulated from seed planting
- `fertilizer-reserve`: Available yield for harvesting
- `field-counter`: Total number of created fields

**Crop Fields** (`crop-fields` map)
- `crop-name`: Display name for the crop
- `growth-rate`: Multiplier applied to seeds for yield calculation
- `min-seeds`: Minimum STX required to plant in this field
- `harvest-time`: Blocks required before harvest is permitted
- `total-planted`: Total seeds currently in this field across all farmers
- `fertile`: Boolean enabling/disabling the field

**Farmer Plots** (`farmer-plots` map)
- `seeds-planted`: Amount of STX invested as seeds
- `plant-time`: Block height when seeds were planted
- `last-harvest`: Block height of last harvest operation
- `crops-grown`: Accumulated harvested crops not yet claimed

### Growth Calculation

Harvest yield is calculated using the formula:

```
ready_harvest = (seeds_planted × growth_rate × season_elapsed) / 52560
```

Where `season_elapsed` is measured in blocks and divided by 52560 (approximately one year in Stacks blocks).

## API Reference

### Read-Only Functions

#### `get-farm-owner`
Returns the principal address of the current farm owner.

```
Response: principal
```

#### `is-farm-closed`
Checks if the farm is currently closed to new operations.

```
Response: boolean (true = closed, false = open)
```

#### `get-field-info (field-id: uint)`
Retrieves configuration and status for a specific crop field.

```
Parameters:
  - field-id: Unique field identifier

Response: 
{
  crop-name: string,
  growth-rate: uint,
  min-seeds: uint,
  harvest-time: uint,
  total-planted: uint,
  fertile: bool
}
or (none) if field doesn't exist
```

#### `get-farmer-plot (farmer: principal) (field-id: uint)`
Retrieves a farmer's plot information in a specific field.

```
Parameters:
  - farmer: Farmer's principal address
  - field-id: Unique field identifier

Response:
{
  seeds-planted: uint,
  plant-time: uint,
  last-harvest: uint,
  crops-grown: uint
}
or (none) if no plot exists
```

#### `calculate-ready-harvest (farmer: principal) (field-id: uint)`
Calculates the amount of crops ready to harvest based on growth metrics.

```
Parameters:
  - farmer: Farmer's principal address
  - field-id: Unique field identifier

Response: uint (amount of ready harvest)
```

#### `get-total-fields`
Returns the total number of crop fields created.

```
Response: uint
```

#### `get-farm-treasury`
Returns the total STX accumulated in the farm treasury from seed planting.

```
Response: uint
```

#### `get-fertilizer-reserve`
Returns the available STX reserve for crop harvesting and yield distribution.

```
Response: uint
```

### Public Functions

#### `create-field (crop-name: string-ascii(32)) (growth-rate: uint) (min-seeds: uint) (harvest-time: uint)`
Creates a new crop field with specified parameters. **Owner only**.

```
Parameters:
  - crop-name: Display name for the crop (max 32 characters)
  - growth-rate: Yield multiplier for seeds planted (must be > 0)
  - min-seeds: Minimum STX required to plant (must be > 0)
  - harvest-time: Blocks required before harvest (must be > 0)

Returns: ok(field-id) on success
Errors: err-farmer-only, err-farm-closed, err-invalid-seeds
```

#### `plant-seeds (field-id: uint) (seeds: uint)`
Plants seeds in a field. Caller must have sufficient STX balance and no existing plot in the field.

```
Parameters:
  - field-id: Target field identifier
  - seeds: Amount of STX to plant (must be ≥ field minimum)

Returns: ok(true) on success
Errors: err-farm-closed, err-invalid-field, err-invalid-seeds, 
        err-insufficient-seeds, err-already-farming, err-field-not-found
```

#### `harvest-crops (field-id: uint)`
Harvests grown crops and claims yield from fertilizer reserve.

```
Parameters:
  - field-id: Field to harvest from

Returns: ok(harvest-amount) on success
Errors: err-farm-closed, err-not-farming, err-invalid-seeds, 
        err-insufficient-seeds
```

#### `uproot-seeds (field-id: uint)`
Removes seeds from a field and returns the planted amount to the farmer. Only allowed after harvest time has elapsed.

```
Parameters:
  - field-id: Field to uproot

Returns: ok(planted-amount) on success
Errors: err-farm-closed, err-not-farming, err-field-not-found, 
        err-crop-not-ready
```

#### `add-fertilizer (amount: uint)`
Adds STX to the fertilizer reserve for yield distribution. **Owner only**.

```
Parameters:
  - amount: STX to add to fertilizer reserve (must be > 0)

Returns: ok(true) on success
Errors: err-farmer-only, err-invalid-seeds, err-insufficient-seeds
```

#### `update-field (field-id: uint) (growth-rate: uint) (fertile: bool)`
Updates field configuration parameters. **Owner only**.

```
Parameters:
  - field-id: Field to update
  - growth-rate: New yield multiplier (must be > 0)
  - fertile: Enable/disable the field

Returns: ok(true) on success
Errors: err-farmer-only, err-field-not-found, err-invalid-seeds
```

#### `toggle-farm-status`
Opens or closes the farm to new operations. **Owner only**.

```
Returns: ok(new-status) on success
Errors: err-farmer-only
```

#### `transfer-farm-ownership (new-farmer: principal)`
Transfers farm operator role to a different principal. **Owner only**.

```
Parameters:
  - new-farmer: Principal address of new farm owner

Returns: ok(true) on success
Errors: err-farmer-only
```

#### `emergency-harvest (amount: uint)`
Withdraws STX from farm treasury in emergencies or for upgrades. **Owner only**.

```
Parameters:
  - amount: STX to withdraw (must be ≤ treasury balance)

Returns: ok(amount) on success
Errors: err-farmer-only, err-insufficient-seeds
```

## Usage Guide

### Creating a Farm

1. Deploy the contract with your address as farm owner
2. Create initial fields:
   ```
   create-field "Wheat" u2 u1000 u10000
   create-field "Corn" u3 u2000 u20000
   create-field "Tomato" u1 u500 u5000
   ```
3. Add fertilizer for harvesting:
   ```
   add-fertilizer u100000
   ```

### Farming Workflow

**Step 1: Plant Seeds**
```
plant-seeds 1 5000
```
This plants 5000 STX in field 1 (Wheat field with 2x growth rate)

**Step 2: Monitor Growth**
```
calculate-ready-harvest YOUR_ADDRESS 1
```
Check how many crops are ready to harvest

**Step 3: Harvest When Ready**
```
harvest-crops 1
```
Claim your crops and receive yield from fertilizer reserve

**Step 4: Uproot or Continue**
After harvest time passes, you can either uproot to recover your seeds or leave them for more growth cycles.

### Farm Management

**Adjust Growth Parameters**
```
update-field 1 u3 true
```
Increase wheat growth rate to 3x

**Add More Fertilizer**
```
add-fertilizer u50000
```

**Close Farm Temporarily**
```
toggle-farm-status
```
Useful for maintenance or emergencies

**Emergency Fund Withdrawal**
```
emergency-harvest u10000
```
Withdraw from treasury if needed

## Error Codes

| Code | Constant | Meaning |
|------|----------|---------|
| u200 | `err-farmer-only` | Only farm owner can perform this action |
| u201 | `err-not-authorized` | Caller lacks required permissions |
| u202 | `err-insufficient-seeds` | Insufficient STX balance or reserves |
| u203 | `err-invalid-seeds` | Seed amount violates field requirements |
| u204 | `err-field-not-found` | Field does not exist |
| u205 | `err-already-farming` | Farmer already has plot in this field |
| u206 | `err-not-farming` | Farmer has no plot in this field |
| u207 | `err-invalid-field` | Field is not fertile or not available |
| u208 | `err-farm-closed` | Farm is closed for operations |
| u209 | `err-invalid-season` | Block height issue with seasonal calculation |
| u210 | `err-crop-not-ready` | Harvest time has not elapsed |

## Security Considerations

### Reentrancy Protection
The contract uses Clarity's built-in transaction atomicity. All state changes within a function are atomic; partial updates cannot occur.

### Authorization Checks
Owner-only functions validate `tx-sender` against stored `farm-owner`. Regular farmers are protected from unauthorized field modifications.

### Minimum Balance Validation
All STX transfers validate sufficient balance before execution using `stx-get-balance`.

### Field State Integrity
Plot information is only modified after successful transfers and state validations to prevent orphaned records.

### Reserve Management
Harvest operations verify fertilizer availability before distributing yields, preventing overdraft scenarios.

### Recommendations

1. **Audit**: Have the contract reviewed by blockchain security auditors before mainnet deployment
2. **Gradual Rollout**: Start with testnet and small treasury amounts
3. **Monitoring**: Implement off-chain monitoring for unusual activity patterns
4. **Upgrade Plan**: Establish procedures for contract migration if vulnerabilities are discovered
5. **Community**: Consider bug bounty programs to encourage security research

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch for your changes
3. Test thoroughly on testnet
4. Submit a pull request with detailed descriptions
5. Ensure all error cases are handled

Areas for contribution:
- Additional crop field types
- Staking and governance mechanisms
- Advanced yield distribution models
- Analytics and monitoring tools
- Documentation improvements