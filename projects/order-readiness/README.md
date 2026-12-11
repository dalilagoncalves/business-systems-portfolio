# Order readiness checker

## Business problem
Dispatch decisions can be delayed when operational prerequisites are scattered across multiple teams. This independent prototype illustrates a simple, transparent checklist for identifying missing conditions.

## Requirements
- Review production, quality, payment/credit, documentation and delivery details.
- Recommend a hold whenever any condition is missing.
- Recommend readiness for human review only when every condition is checked.
- Reset the result when conditions change.

## Run
[Online demonstration](https://dalilagoncalves.github.io/business-systems-portfolio/projects/order-readiness/), or download `index.html` and open it in a browser.

## Validation
On 11 December 2026, the portfolio owner reported successful functional validation. Individual test results were not separately recorded; no automated test suite has been executed.

### Manual acceptance checklist
1. No conditions checked: HOLD with five outstanding conditions.
2. Four conditions checked: HOLD with one outstanding condition.
3. All five checked: READY FOR REVIEW.
4. Change a condition: previous result is invalidated.
5. Reset: all checkboxes clear and result returns to Not evaluated.

## Limitations
No integration, authentication, persistence or actual shipment release. Production usage would require validated business rules, exception handling, audit trails and access controls.

AI-assisted prototype generated for portfolio purposes using synthetic data.
