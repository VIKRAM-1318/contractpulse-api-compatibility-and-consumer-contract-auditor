# ContractPulse — sample output

> **This is an illustrative example only.** It shows the shape of a ContractPulse audit report. It is not a customer result, and the details below are invented for illustration.

## Example scope

- API: `GET /orders` and `POST /orders`, version 1.4 → 1.5
- Consumers checked: 3 consumer contracts

## Example findings

1. **Breaking, high — field `customer_name` removed from `GET /orders`.** 2 consumer contracts require this field. Action: restore the field, or ship as a new major version with a migration note.
2. **Breaking, medium — `status` value `pending_review` removed.** 1 consumer maps this value to a dashboard state. Action: keep the value or agree a mapping with that consumer.
3. **Non-breaking — new optional field `delivery_estimate` added.** No consumer contract affected. No action needed.

## Example verdict

**Do not ship as-is** — restore `customer_name` or ship as a new major version with a migration note for the affected consumers.

## How to get a real report

Use the ContractPulse skill on Agensi ($9): https://agensi.io/skills/contractpulse-api-compatibility-and-consumer-contract-auditor
