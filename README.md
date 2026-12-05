# ContractPulse — API Compatibility and Consumer Contract Auditor

> Check an API change against its consumer contracts before it ships — so a breaking change is caught in review, not by a customer.

## The problem

An API change that looks small — a renamed field, a removed value, a stricter validation rule, a changed error response — can break a consumer that depends on the old behaviour. Without a compatibility check against the actual consumer contracts, those breaks are usually found after deployment, when a client starts failing.

ContractPulse is a structured audit workflow for comparing a proposed API change with the contracts its consumers rely on, and listing exactly what would break, for whom, and how severely.

## Who it is for

- API developers and backend engineers shipping changes to an existing API
- Platform and integration engineers who support multiple API consumers
- QA and release reviewers who need a compatibility verdict before approving a release

## What you get

This repository is the public companion to the ContractPulse skill on Agensi. It documents what the skill does, how to use it, and what its output looks like. It does not contain the paid skill instructions themselves.

| Deliverable | Format |
|---|---|
| API compatibility audit workflow | Agensi skill — structured checklist and evidence prompts |
| Consumer contract comparison: old vs. new API behaviour | Structured audit output (see example below) |
| Breaking and non-breaking changes, ranked by severity | Markdown report |
| Worked example output | `examples/sample-output.md` in this repo |

## Worked sample output — example only

The following is an illustrative example, not a customer result:

> **Example — Compatibility summary**
>
> - Scope: `GET /orders` and `POST /orders`, version 1.4 → 1.5
> - Breaking (high): field `customer_name` removed from the `GET /orders` response; 2 consumer contracts require it
> - Breaking (medium): `status` value `pending_review` removed; 1 consumer maps it to a dashboard state
> - Non-breaking: new optional field `delivery_estimate` added; no consumer contract affected
> - Verdict: **Do not ship as-is** — restore `customer_name` or ship it as a new major version with a migration note for the affected consumers
>
> See the fuller worked example in [examples/sample-output.md](examples/sample-output.md).

## How to use it via Agensi

Use the ContractPulse skill on Agensi: https://agensi.io/skills/contractpulse-api-compatibility-and-consumer-contract-auditor

- **Price:** $9
- **What to supply:** the API change (old vs. new specification or diff) and the consumer contracts or consumer list to check it against. The skill guides the audit step by step and produces a structured report with findings and a ship / do-not-ship verdict.

## Project structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md
```

## Links

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Agensi skill: https://agensi.io/skills/contractpulse-api-compatibility-and-consumer-contract-auditor

## Author

Vikram R — Data Analyst & AI Tools Builder | Python, SQL, Power BI

## License

MIT — see [LICENSE](LICENSE).
