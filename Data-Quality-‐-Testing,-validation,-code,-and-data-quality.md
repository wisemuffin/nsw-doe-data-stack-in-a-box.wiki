> [!IMPORTANT]  
> Why do we test? So we can improve `data quality` thus building trust in our data.

# Types of testing and when do we test

### testing during development
- `type annotations` - to improve developer productivity
- `unit testing` - quick tests limited to just one part of your code. Supports test as documentation.
  - pytest - used to unit test pipeline logic
  - dbt unit test - used to test sql functions used in dbt data models

### testing code quality
- we use `ruff` for python and `sqlfluff` for sql during our PRs.
- code quality is assessed at 3 points in time (at each point we are trying to give you feedback as early as possible):
  - when we save code `ruff` will format `.py` files on save. Currently cant do this with `sql-fluff` on `.sql` files when using dbt.
  - when we commit we can run code quality test locally with `pre-commit`.
  - when we make a pull request. This allows us to run all automated tests including code quality.
- code quality covers:
  - `linting`
  - `imports`
  - `formatting` for file types `.sql`, `.py`, `.yaml`

### testing during code review
- `integration testing`
- `unit testing`
- `data quality`
  - dbt tests
  - 🚧 data diff
- `end to end testing`
- `acceptance testing`
- `data model quality` - are we applying our data modeling standards 

### testing during pipeline execution (we want to alert when data quality issues arise)

- `data freshness`
- `data reconciliation` -  has all the required data been loaded in from source?
- `data contracts` / `schema validation`
  - dagster asset checks and type checking
  - dbt data tests
    - relationship tests from fact to dims
    - For dimensions, we can test for the existence of the MD5('-1') (missing) dimension_id, and total row counts.
    - 🚧 For facts, we can test to ensure the number of records/rows is not expanded due to incorrect granularity joins.

### operations after testing (also done during pipeline execution)
  - 🚧 dagster+ `alerts` from annomily detection (this isnt free so wont be available in this soloution)
  - 🚧 `anomily detection`


#  Data model quality

We run dbt's project evaluator during CICD which highlights areas of a dbt project that are misaligned with dbt Labs' best practices. Specifically, this package tests for:

[Modeling](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/modeling/) - your dbt DAG for modeling best practices
[Testing](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/testing) - your models for testing best practices
[Documentation](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/documentation) - your models for documentation best practices
[Structure](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/structure) - your dbt project for file structure and naming best practices
[Performance](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/performance) - your model materializations for performance best practices
[Governance](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/governance) - your best practices for model governance features.

In addition to tests, this package creates the model int_all_dag_relationships which holds information about your DAG in a tabular format and can be queried using SQL in your Warehouse.

source: https://github.com/dbt-labs/dbt-project-evaluator