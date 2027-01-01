# P01 Issue-to-PR Triage (n8n)

End-to-end n8n workflow that triages issues using mocked `/api/chat` Code nodes, routes conditional branches, reviews outputs, and exports a CSV report (`P01_review.csv`).

## Pipeline
Trigger -> Case -> Plan -> Choose? (IF) -> Choose tool -> Look up -> Draft (IF) -> Draft (Code) -> Review -> Convert to File (CSV)

- Both `false` branches (`Choose?` and the second `Draft` IF node) connect into `Review` so missing or non-compliant runs produce `HOLD` with empty `source_id` and `draft` fields.
- `Convert to File` exports binary `data` as `P01_review.csv` (`status,tool,source_id,draft,question`).

## Verified Scenarios
| Scenario | status | tool | source_id | draft | question |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | PASS | find_owner | P01-find_owner | Storefront owns the missing total label on mobile. | Who owns the cart display bug? |
| B | PASS | read_acceptance_test | P01-read_acceptance_test | Use narrow view, add a product and verify the total and currency. | How should QA reproduce the issue? |
| Missing | HOLD | find_owner | *(empty)* | *(empty)* | Who owns the missing checkout invoice? |

## How to Run
1. Import the exported workflow JSON into n8n.
2. In `Case`, set `scenario` to `"A"`, `"B"`, or `"Missing"`.
3. Click **Execute workflow**, open `Convert to File`, and download `P01_review.csv`.

## Going Live
Swap the mocked `Choose tool` and `Draft` Code nodes for HTTP Request nodes pointing to your live `/api/chat` endpoint.