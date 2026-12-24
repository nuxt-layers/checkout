# Checkout

*Developed with AI assistance under the Nuxt Layers development protocol (the *Development protocol* entry in [RESOURCES.md](RESOURCES.md)).*

Checkout lets a buyer, guest or organisational representative review, confirm and submit a purchase of goods, services, bookings, memberships or subscriptions, and see verified results.

This repository contains the target contract and declarations only, without implementation or release.

## Capabilities

- Purchase sessions from a qualified proposal, with or without a shopping basket.
- Express one-action purchase and guest checkout where the purchase profile permits.
- Attributable confirmation, durable submission and recovery from interrupted or unknown outcomes.
- Seller-separated purchases with per-seller results.
- Operator queues for reconciliation, cancellation and compensation requests.
- Headless use, with optional HTTP interface and customer and operator screens.

It does not set prices, hold stock, accept orders, take payments, raise invoices or fulfil purchases.

## Requirements and integration

The host supplies PostgreSQL, identity and access, qualified time, identifiers, cryptography, configuration, audit, policy, and the commercial, capacity and payment providers its purchase profiles need. It composes Checkout once through `composeCheckout` and, for Nuxt, extends the optional layer. [CONTRACT.md](CONTRACT.md) gives the exports, bindings, settings, operations, permissions and screens, lists provider mappings still outstanding, and says how to build against test substitutes. Declared dependencies are in [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json); toolchain versions are in [toolchain.json](toolchain.json).

## More

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [RESOURCES.md](RESOURCES.md) · [CHANGELOG.md](CHANGELOG.md) · [LICENSE](LICENSE)
