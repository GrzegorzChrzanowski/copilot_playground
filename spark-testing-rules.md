# Spark Testing Rules

## Test Business Logic

Do not test Spark APIs.

Avoid tests that only verify:

- filter()
- join()
- groupBy()
- agg()
- row_number()
- dropDuplicates()

Test the business outcomes produced by those operations.

## Test Data

Use minimal datasets.

Preferred:

- 3-10 records
- Explicit values
- Deterministic data

Avoid:

- Large fixtures
- Random data
- Production-sized samples

## Assertions

Prefer:

- Explicit expected datasets
- DataFrame equality helpers
- Dataset comparisons

Avoid:

- show() output comparisons
- String comparisons

## Structure

Use Arrange / Act / Assert.