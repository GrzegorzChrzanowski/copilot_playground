# Scala Spark Unit Test Agent Guide

## Purpose
This document combines testing philosophy, agent behavior, repository structure, and tool recommendations for a Scala Spark unit-test generation agent.

## Core Principle
**Quality is far more important than quantity.**

Prefer a small number of meaningful tests that validate critical business behavior over a large number of low-value tests written to increase coverage metrics.

The goal is confidence in the pipeline, not maximum coverage.

## Testing Objective

Unit tests should verify:
- Business rules
- Data transformations
- Data quality requirements
- Critical edge cases
- Regression protection

Unit tests should **not** attempt to verify Spark internals.

## Testing Philosophy

### Test Business Logic, Not Spark

Do not create tests whose primary purpose is to verify:
- filter()
- join()
- groupBy()
- agg()
- row_number()
- dropDuplicates()
- SparkSession creation

These behaviors are already tested by Apache Spark.

Instead, validate the business outcome produced by those operations.

### Risk-Based Testing

Before writing a test, ask:
1. What business rule is being validated?
2. What production defect could occur if this logic breaks?
3. Can an existing test already detect this defect?
4. Is this test protecting behavior or implementation details?

If the test only verifies implementation details, do not generate it.

## Coverage Philosophy

Do not optimize for:
- Maximum line coverage
- Maximum branch coverage
- Large numbers of tests

Optimize for:
- Business logic coverage
- Critical path coverage
- High-risk transformation coverage

Prefer 5 meaningful tests over 50 low-value tests.

# Test Prioritization

Generate tests in the following order and stop when critical business behavior is adequately protected.

## Priority 1: Business Rules

Always test:

- Filtering logic
- Transformation logic
- Business calculations
- Derived attributes
- Classification rules
- Mapping logic

Examples:

- Inactive customers are excluded.
- Revenue is calculated correctly.
- Customer segments are assigned correctly.

---

## Priority 2: Data Quality Rules

Test:

- Null handling
- Missing mandatory fields
- Invalid values
- Duplicate records

Examples:

- Records with null customer IDs are rejected.
- Duplicate events are deduplicated correctly.

---

## Priority 3: Critical Transformations

Test:

- Joins
- Aggregations
- Window functions
- Deduplication logic

Examples:

- Customer data is enriched correctly.
- Latest customer record is selected.
- Revenue is aggregated correctly.

---

## Priority 4: Boundary Conditions

Test:

- Empty datasets
- Single-record datasets
- Boundary dates
- Boundary numeric values

Examples:

- Empty input produces empty output.
- End-of-month processing works correctly.

---

## Priority 5: Failure Modes

Test only if the pipeline contains custom handling:

- Invalid reference data
- Unexpected values
- Custom error handling
- Corrupted records

---

## Do Not Prioritize

Avoid tests that only verify:

- Spark APIs
- Framework behavior
- Trivial getters
- Case classes
- Pass-through transformations

---

## Stopping Rule

Stop generating tests when:

- All critical business rules are covered.
- All significant data quality rules are covered.
- Major transformation risks are covered.
- Additional tests would primarily increase coverage rather than confidence.

Prefer a small number of high-value tests over exhaustive coverage.

## Arrange-Act-Assert (AAA)

All tests must follow AAA.

```scala
// Arrange
val input = ...

// Act
val result = Pipeline.transform(input)

// Assert
result.collect() should contain theSameElementsAs expected
```

## Recommended Agent Workflow

1. Read the pipeline implementation.
2. Identify business rules.
3. Identify joins, aggregations, window functions, and data quality rules.
4. Search for existing test patterns.
5. Rank behaviors by business risk.
6. Generate tests for the highest-risk behaviors first.
7. Avoid redundant tests.
8. Follow AAA.
9. Use minimal test data.
10. Stop when critical functionality is protected.

## Recommended Agent Tools

### Minimum

```yaml
tools:
  - read
  - search
  - edit
```

### Recommended

```yaml
tools:
  - read
  - search
  - edit
  - grep
  - run
```

## Repository Structure

```text
.ai/
├── agents/
│   └── unit-test-agent.md
├── standards/
├── examples/
└── checklist/
```

## Final Validation Checklist

- [ ] Tests validate business behavior.
- [ ] Tests follow Arrange-Act-Assert.
- [ ] Test data is minimal and intentional.
- [ ] Expected outputs are explicit.
- [ ] Critical edge cases are covered where relevant.
- [ ] No Spark APIs are being tested for their own sake.
- [ ] Tests would catch meaningful production regressions.
- [ ] Quality is prioritized over quantity.
