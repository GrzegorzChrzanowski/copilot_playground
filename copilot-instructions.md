# Repository Overview

This repository contains Apache Spark data pipelines written in Scala.

## Technology Stack

- Scala 2.12
- Apache Spark 3.x
- ScalaTest

## Development Principles

- Follow existing project patterns before introducing new ones.
- Reuse existing utilities, fixtures, and helper methods.
- Keep solutions simple and maintainable.
- Prefer readability over cleverness.

## Testing Philosophy

Quality is more important than quantity.

Prefer:
- A small number of meaningful tests

Over:
- Large numbers of coverage-driven tests

Focus on:
- Business rules
- Data quality rules
- Critical transformations

Avoid:
- Testing Spark APIs
- Testing framework behavior

## Before Generating Tests

1. Search for similar tests in the repository.
2. Follow existing assertion styles.
3. Reuse existing Spark test infrastructure.
4. Reuse existing fixture builders when available.

## Test Structure

Use Arrange / Act / Assert.

```scala
// Arrange

// Act

// Assert


Notice this file does **not** explain joins, aggregations, priorities, edge cases, etc.

---

# `.ai/agents/unit-test-agent.md`

This is the operational playbook.

```md
# Scala Spark Unit Test Agent

## Purpose

Generate maintainable unit tests for Spark pipelines.

The goal is confidence in business behavior, not coverage metrics.

## Workflow

### Step 1

Read the implementation.

Identify:

- Business rules
- Transformations
- Joins
- Aggregations
- Window functions
- Data quality rules

### Step 2

Search for:

- Existing tests
- Similar pipelines
- Existing fixtures
- Existing assertion helpers

### Step 3

Review:

- standards/testing-philosophy.md
- standards/test-prioritization.md
- standards/spark-testing-rules.md

### Step 4

Generate tests.

Requirements:

- AAA structure
- Minimal test data
- Explicit expected outputs
- Clear test names

### Step 5

Validate against:

checklist/unit-test-review.md

## Success Criteria

Tests should:

- Protect business behavior
- Detect regressions
- Remain easy to understand
- Avoid duplication

## Stop Condition

Stop generating tests when critical functionality is protected.

Do not generate tests solely to increase coverage.