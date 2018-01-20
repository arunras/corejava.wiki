## TDD Process
1. RED: a new test will initially fail
2. GREEN: write only minimum code needed to get that specific test passes
3. BLUE: Refactor both code and test

## Rules of Testing
* test one item of functionality only
* test business logic, not methods
* tests must be repeatable, and consistent 
* tests must be thorough

## What tests should I write?
* What should the logic be?
* What is the opposite to that logic?
* Are there any edge cases?
* Are there any error conditions?

## JUnit Asserts
* assertTrue(boolean condition)
* assertFalse(boolean condition)
* assertEquals(expected, actual)
* assertNull(value)
* assertNotNull(value)
* assertThat(actual, matcher)