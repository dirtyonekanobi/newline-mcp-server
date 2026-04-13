# Newline MCP Server — Agent Guidelines

This project is the **Newline Banking API MCP server**. It exposes 35+ tools for managing
synthetic accounts, transfers, customers, transactions, pools, products, custodial accounts,
line items, returns, and more.

## Available Skills

Ten skills are bundled in `skills/`. Load the appropriate skill before starting any
multi-step banking workflow — they contain the correct tool call sequence, required
parameters, and decision logic for each scenario.

| Skill | When to use it |
|---|---|
| `create-transfer` | User wants to send money, initiate a transfer, or move funds between accounts (Wire, ACH, or Instant Payment) |
| `investigate-transfer` | User wants to debug, trace, audit, or check the status/history of a transfer |
| `new-account-setup` | User wants to open, create, or provision a new synthetic account for a customer |
| `customer-overview` | User wants a summary, profile, or full picture of a customer |
| `account-reconciliation` | User wants to reconcile, audit, or verify that balances match between the synthetic and custodial layers |
| `return-resolution` | User wants to handle, investigate, or understand a returned payment |
| `managing-users-and-accounts` | User wants a broad customer/account setup workflow spanning customer lookup, KYC checks, pool/type selection, and account creation |
| `making-payments` | User wants a broader payment initiation workflow covering source/destination validation and rail-specific transfer requirements |
| `payment-operations` | User wants post-payment operational help such as failures, returns, lifecycle review, and grouped transfer analysis |
| `transaction-reporting` | User wants transaction history, audit timelines, posting evidence, or status reporting |

## How to Invoke a Skill

Force-load a skill by name when the task matches:

```
/skill:create-transfer
/skill:investigate-transfer
/skill:new-account-setup
/skill:customer-overview
/skill:account-reconciliation
/skill:return-resolution
/skill:managing-users-and-accounts
/skill:making-payments
/skill:payment-operations
/skill:transaction-reporting
```

Or simply begin the task — the agent will load the relevant skill automatically based on
the description.

## General Guidelines

- **Always confirm before creating or deleting resources.** Creating transfers,
  synthetic accounts, and deleting accounts are irreversible or financially impactful
  operations. Confirm intent with the user before calling `create-newline-transfer`,
  `create-synthetic-account`, or `delete-synthetic-accounts`.
- **Use sandbox credentials for testing.** The sandbox base URL is
  `https://sandbox.newline53.com/api/v1`. Never use production credentials in a
  development or test context.
- **UIDs are the primary identifiers.** All Newline resources are referenced by `uid`.
  When a user provides a name or email, use the appropriate list tool to resolve it to a
  UID before proceeding.
- **Check KYC status before account operations.** A customer must have an approved
  `kyc_status` before their accounts can be funded or transfers initiated.
- **Transfers are asynchronous.** A newly created transfer will not immediately show
  a `settled` status — inform the user that status updates happen asynchronously.
