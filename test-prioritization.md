# Test Prioritization

Generate tests in the following order.

## Priority 1

Business Rules

- Filtering
- Transformations
- Calculations
- Mappings

## Priority 2

Data Quality Rules

- Null handling
- Missing fields
- Invalid values
- Duplicates

## Priority 3

Critical Transformations

- Joins
- Aggregations
- Windows
- Deduplication

## Priority 4

Boundary Conditions

- Empty datasets
- Single records
- Boundary dates
- Boundary values

## Priority 5

Failure Modes

- Invalid inputs
- Custom error handling

## Stop Rule

Stop when critical behavior is protected.

Additional tests must increase confidence, not coverage.