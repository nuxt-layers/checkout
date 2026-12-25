# Changelog

## 2026-12-25 - Adopt the published Product contract

- Require Product, compatibility 1, and map item eligibility to its selection validation.
- Document the target only; nothing is implemented or released.

## 2026-12-25 - Reconcile newly published provider contracts

- Map Payment Gateway, Logistics delivery options and the Shopping Basket conversion lookup in [CONTRACT.md](CONTRACT.md), with `paymentGatewayPayments`, `paymentGatewaySourceEvent` and `basketCheckoutLookup` as target adapter exports.
- Add optional inputs and fields only: provider return data, hand-off form details, Basket intent, and port inputs for the payment source and void reason. Contract identifier stays `1`.
- Record that Events is neither a proposal source nor a commitment owner.
- Set published contract versions for six dependencies in [capability.json](capability.json).
- Document the target only; nothing is implemented or released.

## 2026-12-24 - Complete the target public contract

- Extend [CONTRACT.md](CONTRACT.md) from the UUID Generator binding and Subscription consumption facet to the whole Checkout capability. Both are carried forward with unchanged types, signatures and behaviour.
- State the facet's permissions in `resource:action` form and how native records project onto it.
- Add capability, infrastructure and toolchain declarations, resource index, instructions and shared repository files.
- Document the target only; nothing is implemented or released.

## Earlier

- Reconcile the Subscription consumption facet.
- Reconcile the UUID Generator dependency.
- Create the repository.
