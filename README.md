
# OpenDatum - Data Marketplace Smart Contract

A decentralized **Data Marketplace** built on the **Stacks blockchain** that allows users to **list, buy, and manage digital data assets** securely and transparently.
This Clarity smart contract includes **input validation**, **security measures**, **fee management**, and **access control** for buyers and sellers.

---

## 🧩 Overview

The **Data Marketplace Smart Contract** provides a decentralized infrastructure for trading data assets.
Users can:

* List data assets for sale with metadata (description, category, encrypted key)
* Purchase listed assets using STX tokens
* Retrieve access keys (if authorized buyers)
* Manage personal listings (update, deactivate)
* Track user sales, transactions, and marketplace statistics

A small **platform fee** (default 2%) is collected on each transaction, payable to the marketplace owner.

---

## ⚙️ Core Features

| Feature                  | Description                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| 📝 **Create Listing**    | List a new data asset with a price, description, and encrypted access key                 |
| 💰 **Purchase Asset**    | Buyers can purchase assets with STX; payments auto-distribute between seller and platform |
| 🔐 **Access Control**    | Only buyers can retrieve the encrypted access key for purchased assets                    |
| 🔄 **Manage Listings**   | Sellers can update prices or deactivate listings                                          |
| 🧾 **User Profiles**     | Each seller has an automatically updated profile (sales, reputation, activity)            |
| 📈 **Marketplace Stats** | Track total transactions and current fee rate                                             |
| 👑 **Admin Controls**    | Marketplace owner can update the platform fee percentage                                  |

---

## 🧱 Contract Architecture

### Constants

Defines reusable system-wide constants:

* **marketplace-owner** — Contract deployer (admin)
* **error codes** — Standardized error handling

### Data Maps

| Map                         | Key                                   | Value           | Purpose                             |
| --------------------------- | ------------------------------------- | --------------- | ----------------------------------- |
| `data-asset-listings`       | `{ data-asset-id }`                   | Asset details   | Tracks all listed data assets       |
| `marketplace-user-profiles` | `{ marketplace-user }`                | User stats      | Records sales and reputation        |
| `marketplace-transactions`  | `{ asset-buyer, purchased-asset-id }` | Purchase record | Logs transaction data               |
| `data-access-credentials`   | `{ data-asset-id }`                   | Encrypted key   | Stores encrypted access credentials |

### Data Variables

| Variable                         | Type   | Description                            |
| -------------------------------- | ------ | -------------------------------------- |
| `asset-id-counter`               | `uint` | Auto-incrementing asset ID             |
| `marketplace-fee-percentage`     | `uint` | Current platform fee rate (default 2%) |
| `total-marketplace-transactions` | `uint` | Global counter of successful purchases |

---

## 🧩 Public Functions

### 1. **`(create-data-asset-listing ...)`**

Create a new data asset listing.

**Parameters**

* `asset-price (uint)` — Sale price in STX
* `asset-description (string-ascii 256)` — Description of the data asset
* `asset-category (string-ascii 64)` — Asset classification
* `encrypted-access-key (string-ascii 512)` — Encrypted key for off-chain data access

**Returns**

* `(ok uint)` → Newly created asset ID

**Validations**

* Non-empty, valid strings
* Price > 0
* Asset ID not already in use

---

### 2. **`(purchase-data-asset data-asset-id)`**

Purchase a listed data asset.

**Parameters**

* `data-asset-id (uint)` — ID of the listed asset

**Process**

1. Validates listing and buyer identity
2. Calculates seller payout and platform fee
3. Transfers STX accordingly
4. Records the transaction and updates seller profile

**Returns**

* `(ok true)` on success

---

### 3. **`(retrieve-asset-access-key data-asset-id)`**

Retrieve the encrypted access key of a purchased asset.

**Parameters**

* `data-asset-id (uint)` — ID of purchased asset

**Authorization**

* Only buyers who purchased the asset can call this successfully.

**Returns**

* `(ok (string-ascii 512))` → Encrypted access key

---

### 4. **`(update-asset-price data-asset-id updated-price)`**

Update the price of an active listing.

**Authorization**

* Only the asset owner can update.

**Returns**

* `(ok true)` if successful

---

### 5. **`(deactivate-asset-listing data-asset-id)`**

Deactivate (delist) an existing asset.

**Authorization**

* Only the asset owner can deactivate.

**Returns**

* `(ok true)` on success

---

### 6. **`(update-marketplace-fee new-marketplace-fee-percentage)`**

Update the global platform fee percentage.

**Authorization**

* Only the marketplace owner (admin) can call this.

**Returns**

* `(ok true)` if successful

---

## 👁️ Read-Only Functions

| Function                                    | Description                            | Returns              |
| ------------------------------------------- | -------------------------------------- | -------------------- |
| `get-asset-listing-details (data-asset-id)` | Get all details for a specific listing | Asset listing object |
| `get-user-profile (marketplace-user)`       | Retrieve user profile data             | User profile object  |
| `get-total-marketplace-transactions`        | Total number of successful purchases   | `uint`               |
| `get-current-marketplace-fee`               | Current marketplace fee percentage     | `uint`               |

---

## ⚖️ Fee Mechanics

Each purchase triggers automatic fee deduction:

```
seller_payout = asset_price - (asset_price * marketplace_fee_percentage / 100)
platform_fee = (asset_price * marketplace_fee_percentage / 100)
```

* **Seller receives:** 98% (if fee = 2%)
* **Marketplace owner receives:** 2%

---

## 🧠 Security & Validation

* **Input Validation**
  Ensures strings are non-empty and within length limits.
  Ensures numeric inputs (like prices and fees) are within valid ranges.

* **Authorization Checks**

  * Only owners can modify or deactivate their listings
  * Only buyers can access purchased data keys
  * Only admin can change marketplace fee

* **Funds Safety**
  Uses `(stx-transfer?)` to securely transfer funds between buyer, seller, and marketplace owner.

---

## 🧪 Example Usage

### Listing a Data Asset

```clarity
(contract-call? .data-marketplace create-data-asset-listing 
    u1000 
    "High-Resolution Weather Dataset"
    "Meteorology"
    "ENCRYPTED_KEY_123456789")
```

### Purchasing an Asset

```clarity
(contract-call? .data-marketplace purchase-data-asset u1)
```

### Retrieving the Access Key

```clarity
(contract-call? .data-marketplace retrieve-asset-access-key u1)
```

---

## 🧰 Deployment Notes

* Deploy with your Stacks wallet address as the contract deployer — it becomes the **marketplace-owner**.
* Initial marketplace fee is set to **2%** (can be modified by the owner).
* Ensure off-chain storage of data and encryption of access keys before listing.

---

## 📜 Error Codes

| Code       | Error                            | Meaning                        |
| ---------- | -------------------------------- | ------------------------------ |
| `err u100` | `error-unauthorized-owner`       | Caller not authorized as owner |
| `err u101` | `error-listing-not-found`        | Asset listing not found        |
| `err u102` | `error-asset-already-listed`     | Duplicate listing              |
| `err u103` | `error-insufficient-stx-balance` | Insufficient funds             |
| `err u104` | `error-unauthorized-access`      | Unauthorized access attempt    |
| `err u105` | `error-invalid-asset-price`      | Invalid price or fee value     |
| `err u106` | `error-invalid-input`            | General invalid input error    |

---

## 🪪 License

This contract is provided under the **MIT License**.
You are free to use, modify, and distribute it with attribution.

---
