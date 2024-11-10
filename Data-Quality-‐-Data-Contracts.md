# Data Contracts

Data contracts provides a testable interface. With contracts we can improve data quality by have expectations of what data we should receive and when.

How it works:
- use data contracts in dlt or pandera to check data is correct before data is loaded into the raw tables. dlt and dagster integration is a bit clunky for type checking. Pandera works well with dagster types.
- use dbt-expectations for data quality checks after raw data has been ingested. Integrates well with dagster asset checks.
- use dagster asset checks for assets not created by dbt or Pandera/dlt. 

## Testing with data contracts before raw tables loaded 🚧 Future State

We currently load data either via `dlt` or `pandas`.

> [!NOTE]  
> We want to shift our data quality tests left. So doing testing before raw data ingestion would be ideal. This is currently a work in progress 🚧. Will explore [dlt semantic data contracts](https://dlthub.com/blog/semantic-contract) when they come online to solve this.
>
> We have some challenges. As dlt and pandera cant do `dead-letter queue` / `quarantine rows`  we need to wait for data to be loaded in the *raw* layer then do our data quality checks on the *staging* layer to enable us to review which rows failed the contract. See notes on other options below.


### data contracts for dlt

We have a few options for dlt when setting up schemas/contracts:

- Define schemas with the columns setting on a resource (this will also take a pydantic class): https://dlthub.com/docs/general-usage/resource#define-schema
- Enforce existing or provided schemas with schema contracts: https://dlthub.com/docs/general-usage/schema-contracts
- Use pandas dataframes or arrow tables instead of dicts which already include the schema and will make dlt skip most of the normlization stage


Pydantic models work on the extracted data before names are normalized or nested tables are created. Make sure to name model fields as in your input data and handle nested data with nested models.



example contract:

```python
from pydantic import BaseModel
from typing import List, Optional, Union

class Address(BaseModel):
    street: str
    city: str
    postal_code: str

class User(BaseModel):
    id: int
    name: str
    tags: List[str]
    email: Optional[str]
    address: Address
    status: Union[int, str]

@dlt.resource(name="user", columns=User)
def get_users():
    ...
```

> [!WARNING]  
> We currently cant use `pydantic`  classes for `dlt` column schema as we are stuck currently pinned to pydantic>=1.10.0,<1.11.0 due to metric flow. But doing this with 2.9.2 works. Currently we are just passing in a dictionary of columns see `primary enrolement raw` asset.



Limitations: 
- dlt cant quarantine/dead-letter queue records that fail the contract. https://github.com/dlt-hub/dlt/issues/1980
- Contracts are applied after names of tables and columns are normalized.


### data contracts for pandas

> [!WARNING]  
> We am currently moving all the data ingestion to `dlt`.

When loading via 'pandas' we can use the `pandera.DataFrameSchema` to validate schemas and create a data contract.

Limitations:
- with pandera and dagster the schema is past as a `dagster_type` which gets checked but isnt surfaced in dagster UI as an asset check.



## Data contracts after raw layer

We have chosen to do our data quality test in dbt. As it has a simple to use [store_failures | dbt Developer Hub](https://docs.getdbt.com/reference/resource-configs/store_failures) feature.

dbt data tests also integrate niceley with dagster asset checks :)

> [!WARNING]  
> dagster wont pick up test as asset checks for sources e.g. this test doesnt get into the dagster UI. For now just put them in staging.

```yaml
sources:
  - name: raw
    database: |
      {{ env_var('NSW_DOE_DATA_STACK_IN_A_BOX_DB_NAME') }}
    schema: |
      {{ env_var('NSW_DOE_DATA_STACK_IN_A_BOX_TARGET_SCHEMA') }}
    tables:
      - name: raw__nsw_doe_datansw__master_dataset
        loader: Dagster
        loaded_at_field: _load_timestamp
        columns:
          - name: School_Code
            data_tests:
              - dbt_expectations.expect_column_values_to_not_be_null:
                  row_condition: "School_Code is not null" # (Optional)
```

### dbt-expectations

> [!WARNING]  
> `dbt-expectations` test should not be placed on dbt `source()` in this project as we define our raw data with `dlt` we will do testing during ingestion. Ideally we will shift all our source validation to occur before raw tables are loaded (🚧 todo, waiting on better testing integration with dlt).
>
> A few other reasons:
>
> > Tests placed on `source()` wont flow through as dagster asset checks.
>
> > As dlt and pandera cant do `dead-letter queue` / `quarantine rows`  we need to wait for data to be loaded in the *raw* layer then do our data quality checks on the *staging* layer. See notes on other options below.

`dbt-expectations` is an extension package for [dbt](https://github.com/dbt-labs/dbt), inspired by the [Great Expectations package for Python](https://greatexpectations.io/). The intent is to allow dbt users to deploy GE-like tests in their data warehouse directly from dbt, vs having to add another integration with their data warehouse.

We are using expectations 

<img width="1321" alt="image" src="https://github.com/user-attachments/assets/9a5dbe3d-1225-495a-b66c-456d5fa13c31">


### dbt store failures (quarantine / dead letter)
[store_failures | dbt Developer Hub](https://docs.getdbt.com/reference/resource-configs/store_failures) 

from the data test in transformation/transformation_nsw_doe/data_tests/assert_example_master_dataset.sql

example of me storing a failure

<img width="1520" alt="image" src="https://github.com/user-attachments/assets/be8d9625-7bc5-43f0-8642-bdc446fdfd9f">

this gets reported as a dagster asset check against the ref() in the test. If more than one ref then you can choose with meta config which asset the test belongs to.


## Notes on other Data Quality tools for Dead letter queue / data quarantine

recommendation right now is just load data in. then catch issues with dbt tests. Dagster will the run dbt tests as asset checks and you can set failed rows to be stored.

Note dbt data tests cant do on source() needs to be ref. Dagster will then put asset check against the one ref() if multiple you can configure which asset the test should belong to.


dbt has store failures for tests: [store_failures | dbt Developer Hub](https://docs.getdbt.com/reference/resource-configs/store_failures) dbt tests already integrate well with dagster. Not only stores last run (if it failed or didnt).

duckdb csv reject feature: [Reading Faulty CSV Files](https://duckdb.org/docs/data/csv/reading_faulty_csv_files.html#retrieving-faulty-csv-lines)

Here is an example of how databricks handles bad files or records with its badrecords option: [Handle bad records and files](https://docs.databricks.com/en/ingestion/bad-records.html#use-badrecordspath)

also dlt issue raised for dead letter queue i.e. dont just silently remove rows: [Add dead-letter queue functionality when contract mode == `discard_row` · Issue #1980 · dlt-hub/dlt](https://github.com/dlt-hub/dlt/issues/1980)

Another option i was thinking on was just use dlt to load all the data in into your raw layer and then do your data quality checks ontop of the raw layer before moving into stagging. This is what Soda SQL have proposed here: [Test data quality in a Dagster pipeline](https://docs.soda.io/soda/quick-start-dagster.html)
