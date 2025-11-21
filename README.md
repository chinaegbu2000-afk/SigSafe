
# SigSafe - Multi-Signature Wallet (Clarity Smart Contract)

## Overview

This project implements a **multi-signature (M-of-N) wallet** on the Stacks blockchain using the **Clarity** smart contract language. The purpose of this contract is to enable secure, decentralized wallet operations that require approval from multiple designated owners before execution.

The wallet supports creating, signing, executing, and canceling transactions, as well as dynamically adding or removing owners and updating the signature threshold—ensuring both flexibility and strong access-control guarantees.

---

## ✨ Features

### ✔️ Multi-Signature Transaction Flow

* Create *pending* transactions
* Multiple owners sign until the signature threshold is met
* Execute automatically once enough signatures exist

### ✔️ Owner Management

* Add new owners
* Remove existing owners
* Update signature threshold (with safety checks)

### ✔️ Security Checks Built-In

* Only registered owners may create, sign, or execute transactions
* Prevent duplicate signing
* Enforce max owner and signer list sizes
* Ensure threshold validity
* Prevent execution of insufficiently-signed or cancelled transactions
* Optional expiration logic ready for extension

### ✔️ State & Accounting

* Internal nonce to track transaction IDs
* Stores full transaction object: recipient, amount, status, signatures, and signer list
* Read-only methods for querying wallet state

---

## 📁 Contract Structure

### **Data Variables**

* `required-signatures` — minimum signatures needed to execute
* `total-owners` — total number of owners
* `tx-nonce` — incremental transaction ID
* `tx-expiration` — default expiration duration (optional)

### **Maps**

* `owners` — principal → bool
* `transactions` — id → { recipient, amount, status, signatures, signers }
* `transaction-signers` — tracks if a signer has signed a specific tx

### **Core Functions**

#### **Public Entry Points**

* `initialize` — sets owners and threshold
* `submit-transaction` — create a new pending tx
* `sign-transaction` — sign a pending tx
* `execute-transaction` — execute after reaching signature threshold
* `cancel-transaction` — cancel a pending tx
* `add-owner` — add a new owner
* `remove-owner` — remove an owner
* `update-required-signatures` — change M in M-of-N

#### **Read-Only Functions**

* `get-transaction`
* `get-required-signatures`
* `get-total-owners`
* `is-valid-owner`

#### **Private Helpers**

* `is-owner`
* `register-owner`
* `contains-signer?`

---

## 🚀 How to Use

### 1. **Deploy the Contract**

Upload the contract to your Stacks address and deploy it using the Stacks CLI, Hiro Wallet, or a deployment script.

### 2. **Initialize**

Call `initialize` once with:

* A list of owners
* A valid signature threshold

Example:

```
(initialize (list 'SP123...' 'SP456...') u2)
```

### 3. **Create a Transaction**

Owners create pending transactions:

```
(submit-transaction 'SP789...' u1000000)
```

### 4. **Sign**

Owners sign until threshold reached:

```
(sign-transaction u0)
```

### 5. **Execute**

Once sufficient signatures exist:

```
(execute-transaction u0)
```

### 6. **Manage Owners**

Add:

```
(add-owner 'SP999...')
```

Remove:

```
(remove-owner 'SP456...')
```

Update threshold:

```
(update-required-signatures u3)
```

---

## 🛡️ Error Codes

The contract defines explicit error constants such as:

* `ERR-NOT-AUTHORIZED`
* `ERR-INSUFFICIENT-SIGNATURES`
* `ERR-INVALID-THRESHOLD`
* `ERR-ALREADY-SIGNED`
* `ERR-TX-NOT-FOUND`
* Many more

These ensure predictable and maintainable error handling.

---

## 🔧 Extensibility Ideas

You can extend this project with:

* Automatic expiration and cleanup of stale txs
* Multi-asset support (e.g., SIP-10 tokens)
* Off-chain UI or dashboard
* Event indexing for transaction monitoring
* Time-locked transactions

---

## 📜 License

MIT License (recommended for open-source Clarity projects)

---

