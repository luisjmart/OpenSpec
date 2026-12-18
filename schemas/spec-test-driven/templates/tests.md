## Test Strategy

<!-- Levels used and where the boundary sits. Name the runner and the file layout convention. 2-3 sentences. -->

## Fakes & Control Points

<!-- For each thing a test must control (clock, randomness, filesystem, network, env): how. Reference design.md's Testability section. -->

| Dependency | How a test controls it |
|------------|------------------------|
|            |                        |

## Test Cases

<!-- One row per test case. Every `#### Scenario:` in the change's specs MUST appear here at least once. -->

| # | Spec scenario | Test name | Level | Asserts |
|---|---------------|-----------|-------|---------|
| 1 | <!-- capability / scenario name --> | `<!-- test_name -->` | unit | <!-- the observable outcome, one clause --> |
| 2 |                                    |                      |      |                                             |

## Coverage Check

<!-- Confirm every scenario above is mapped. List any scenario left to manual verification and why. -->

- [ ] Every `#### Scenario:` in the change's specs maps to at least one test case above

## Not Covered

<!-- Behavior intentionally out of test scope, with the reason. Write "None." if everything is covered. -->
