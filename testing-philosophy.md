# Testing Philosophy

Quality is far more important than quantity.

The objective is confidence, not coverage.

Every test should protect:

- A business rule
- A data quality rule
- A transformation contract
- A failure mode

Before writing a test ask:

What production defect would this test prevent?

If the answer is unclear, do not generate the test.

Prefer:

5 meaningful tests

Over:

50 low-value tests