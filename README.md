# 🏦 **VaultLayer Protocol**

*Unlocking Bitcoin’s dormant value through verifiable collateral vaults*

---

## 📘 **Overview**

**VaultLayer Protocol** is a **Clarity-based smart contract system** that enables Bitcoin holders to unlock liquidity without relinquishing ownership or missing out on potential appreciation. Built on the **Stacks blockchain**, VaultLayer leverages **Bitcoin settlement finality** to ensure trustless, transparent, and secure collateral management.

Users can deposit BTC (or STX) into **overcollateralized vaults**, generate **synthetic stablecoin positions**, and benefit from **automated liquidation mechanisms** that protect the protocol’s solvency and maintain risk-adjusted stability.

---

## 🧩 **System Overview**

VaultLayer introduces a **collateralized debt position (CDP)** model inspired by DeFi systems like MakerDAO, but anchored to **Bitcoin settlement** via Stacks’ PoX consensus.

### Core Features

* **Non-custodial BTC-backed lending:** Borrow against your Bitcoin without transferring it to a centralized entity.
* **Dynamic collateral ratios:** Adjustable minimum ratios and liquidation thresholds.
* **On-chain price oracle:** Owner-updated feed for BTC and other supported assets.
* **Transparent loan registry:** Every loan is verifiable and queryable on-chain.
* **Automated liquidation controls:** Under-collateralized loans are detected and liquidated based on BTC price feeds.
* **Composable design:** Can be extended to integrate with stablecoin modules or yield-bearing systems.

---

## 🧱 **Contract Architecture**

### **1. Core Contract Components**

| Component                                  | Description                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| **Platform Configuration**                 | Global settings controlling collateralization and liquidation parameters. |
| **Loan Registry (`loans` map)**            | Tracks individual loan states, collateral, and repayment progress.        |
| **User Loan Index (`user-loans` map)**     | Maintains a list of active loans per borrower.                            |
| **Price Oracle (`collateral-prices` map)** | Stores verified asset price data for collateral valuation.                |
| **Protocol Metrics**                       | Aggregate counters for total BTC locked and loans issued.                 |

---

### **2. Key Data Variables**

| Variable                   | Type   | Purpose                                                   |
| -------------------------- | ------ | --------------------------------------------------------- |
| `platform-initialized`     | `bool` | Indicates whether the protocol has been bootstrapped.     |
| `minimum-collateral-ratio` | `uint` | Enforces minimum overcollateralization (e.g., 150%).      |
| `liquidation-threshold`    | `uint` | Defines when a position becomes eligible for liquidation. |
| `platform-fee-rate`        | `uint` | Reserved for protocol-level fees (future use).            |
| `total-btc-locked`         | `uint` | Total amount of BTC locked in vaults.                     |
| `total-loans-issued`       | `uint` | Cumulative number of loans issued.                        |

---

### **3. Core Public Entry Points**

| Function                       | Description                                                |
| ------------------------------ | ---------------------------------------------------------- |
| `initialize-platform`          | Activates the protocol (admin only).                       |
| `update-collateral-ratio`      | Adjusts system-wide collateral requirements.               |
| `update-liquidation-threshold` | Updates the risk boundary for automatic liquidation.       |
| `update-price-feed`            | Sets or updates the BTC/STX oracle prices.                 |
| `deposit-collateral`           | Locks BTC into the protocol.                               |
| `request-loan`                 | Opens a new loan based on posted collateral and BTC price. |
| `repay-loan`                   | Closes or repays an active loan.                           |

---

### **4. Private Logic & Validation**

| Helper Function              | Description                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------- |
| `calculate-collateral-ratio` | Computes the current collateralization ratio for a position.                      |
| `calculate-interest`         | Accrues interest linearly per block.                                              |
| `check-liquidation`          | Evaluates whether a loan meets liquidation criteria.                              |
| `liquidate-position`         | Marks undercollateralized loans as liquidated and resets borrower’s active loans. |
| `validate-loan-id`           | Ensures loan IDs are within a valid range.                                        |
| `is-valid-asset`             | Confirms whether an asset is supported (BTC, STX).                                |

---

## 🔄 **Data Flow Overview**

### **1. Loan Lifecycle**

1. **Deposit Phase**

   * User deposits BTC or STX as collateral (`deposit-collateral`).
   * System increments `total-btc-locked`.

2. **Loan Creation**

   * User requests a loan (`request-loan`) by specifying collateral and desired amount.
   * System checks BTC price, collateral ratio, and creates a new loan entry.
   * Loan is marked as `"active"`, added to `user-loans`, and increments total loans issued.

3. **Interest Accrual**

   * Interest is calculated per block (`calculate-interest`), though actual computation is deferred until repayment.

4. **Repayment / Closure**

   * Borrower repays (`repay-loan`).
   * Protocol validates loan status, calculates total owed, and releases collateral.

5. **Liquidation (if applicable)**

   * If BTC price drops and collateral ratio falls below threshold, the protocol triggers `check-liquidation` → `liquidate-position`.

---

## ⚙️ **Administrative Operations**

| Operation                      | Access         | Description                               |
| ------------------------------ | -------------- | ----------------------------------------- |
| `initialize-platform`          | Contract Owner | One-time setup for the protocol.          |
| `update-price-feed`            | Contract Owner | Feeds verified asset price data.          |
| `update-collateral-ratio`      | Contract Owner | Adjusts overcollateralization percentage. |
| `update-liquidation-threshold` | Contract Owner | Fine-tunes liquidation sensitivity.       |

---

## 🔒 **Security Considerations**

* **Owner-controlled oracle:** Centralized price input—should be replaced or augmented by decentralized or multi-sig governance.
* **Overcollateralization safeguard:** Ensures the system remains solvent under adverse market conditions.
* **Strict access controls:** Only the contract owner may modify system parameters or oracle feeds.
* **Deterministic liquidation:** Automatically ensures protocol safety by marking risky positions.

---

## 📊 **Example Query Patterns**

```clarity
;; Retrieve user’s active loans
(contract-call? .vaultlayer get-user-loans tx-sender)

;; Check protocol health
(contract-call? .vaultlayer get-platform-stats)

;; Retrieve loan by ID
(contract-call? .vaultlayer get-loan-details u3)
```

---

## 🧠 **Future Enhancements**

* Integration with **decentralized oracles (e.g., Stacks Chainlink)**
* Multi-asset vaults supporting **wrapped BTC derivatives**
* On-chain **governance modules** for risk parameter updates
* **Stablecoin minting module** for seamless liquidity generation

---

## 📜 **License**

MIT License © 2025 VaultLayer Protocol Contributors

---

## 👥 **Maintainers**

**Lead Developer:** Senior Clarity Engineer @ VaultLayer Labs
**Protocol Design:** VaultLayer Core Team
**Blockchain:** [Stacks](https://stacks.co/) — Secured by Bitcoin
