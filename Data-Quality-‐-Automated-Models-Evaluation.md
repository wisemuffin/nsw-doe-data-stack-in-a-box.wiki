#  Automated Models Evaluation

We run dbt's project evaluator during CICD which highlights areas of a dbt project that are misaligned with dbt Labs' best practices. Specifically, this package tests for:

[Modeling](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/modeling/) - your dbt DAG for modeling best practices
[Testing](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/testing) - your models for testing best practices
[Documentation](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/documentation) - your models for documentation best practices
[Structure](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/structure) - your dbt project for file structure and naming best practices
[Performance](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/performance) - your model materializations for performance best practices
[Governance](https://dbt-labs.github.io/dbt-project-evaluator/latest/rules/governance) - your best practices for model governance features.

In addition to tests, this package creates the model int_all_dag_relationships which holds information about your DAG in a tabular format and can be queried using SQL in your Warehouse.

source: https://github.com/dbt-labs/dbt-project-evaluator