# Initial Setup
* Create Policy & Role for AWS: [Directions Here](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration.html)
```
USE ROLE ACCOUNTADMIN;

CREATE STORAGE INTEGRATION S3_AWS
    TYPE = EXTERNAL_STAGE
    STORAGE_PROVIDER = S3
    ENABLED = TRUE
    STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::xxx'
    STORAGE_ALLOWED_LOCATIONS = ('s3://hts-analytics-prod/');

DESC INTEGRATION S3_AWS;
```
* Configure the SQS. `SHOW EXTERNAL TABLES;` Copy notification ARN and create the SQS in the S3 bucket using the ARN.

## dbt
* Add generate schema macro `generate_schema_name.sql`
```
{% macro generate_schema_name(custom_schema_name, node) -%}

   {%- set default_schema = target.schema -%}
   {%- if custom_schema_name is none
       or target.name == 'dev'
       or target.name == 'ci' -%}

       {{ default_schema }}

   {% else %}

       {{ default_schema }}_{{ custom_schema_name | trim }}

    {% endif %}

{%- endmacro %}
```
* Add folder structure:
```
models
    dw
        dw.yml
    raw
        source_name
            raw_source_name.yml << holds metadata for this source and layer
            src_service_titan.yml << holds information about where to point to sources
```
* Add to dbt_project.yml
```
    dw:
      +schema: dw
      materialized: table
      +transient: false
    raw:
      +schema: raw
      materialized: table
      +transient: false
```
* Create file in project packages.yml and add the latest version of utils [dbt utils](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/)
* Run `dbt deps`

## dbt & Pycharm
Some tips to get Pycharm + dbt Working
* Open Pycharm  AS ADMIN and start a new project from VCS. This should direct you to Github to sign in. You may need to add an SSH key or download python or git if you do not already have these on your machine. 
* Follow the [directions on dbt](https://docs.getdbt.com/dbt-cli/install/pip). For example, use a virtual environment, update pip, etc. before trying to install dbt. 
* [https://docs.getdbt.com/dbt-cli/configure-your-profile#about-the-profilesyml-file](Set Up Your Profile) Example Below
    *This file should go into a folder called '.dbt' that sits outside of your project folder. Typically that would be C:/Username/.dbt
```
hts-data:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: account_name_here

      # User/password auth
      user: username_here
      password: password_here

      role: DEVELOPMENT
      database: HTS_DATA
      warehouse: DEVELOPMENT
      schema: DBT_USER
      threads: 1
      client_session_keep_alive: True
```

# Development

## External Tables
* Create the stage for the schema if it does not exist. If it does, skip this step. Use production role to create stage.
```
USE DATABASE HTS_EXTERNAL; 

CREATE STAGE SERVICE_TITAN 
    STORAGE_INTEGRATION = S3_AWS 
    URL = 's3://hts-analytics-prod/ServiceTitan/';
```
* Create external table. 
```
CREATE EXTERNAL TABLE ENDPOINT_NAME 
    WITH LOCATION = @STAGE/endpoint/ 
    FILE_FORMAT = (TYPE = JSON);
```

## Raw Layer
* Create new branch
* Add freshness check for sources (add to yml file in model directory for source)
* Create flatten SQL w/o config or where clause
* Add last_update_date
* Add surrogate key
* Confirm reference jinja exists
* Add unique key and incremental table constraint to config
* Add CDC where logic to SQL
* Run & test table
* Add test for unique and not null for PK
* Create PR

## DW Layer
* Create new branch
* Create DW table within designated folder: models -> DW .. Create filename dim_tablename.sql or fact_tablename.sql
* Drop columns that are always null or known to be not needed (e.g. modified dates)
* Update data types if needed (string, number, boolean)
* Coalesce all columns, use the default values found within dbt_project.yml unless metric/PK
* Rename columns for clarity (ids = column_id, boolean = column_ind)
* Create SQL, reorder columns: Keys, Foreign Keys, Dates, IDs, Attributes, Flags/Boolean, Metrics
* Change true/false to 'Yes' and 'No'
* Confirm date formats (YYYY-MM-DD) and add key to dim date
* Use surrogate key for primary and foreign keys
* Utilize {{ ref('table') }} in from statement
* Add CDC where logic to SQL
* Add config for incremental table and unique key
* Add last update date
* To Dims Add unknown row. (Union select statement with default values)
* Add key to dw.yml file
* Run & test table
* Add test for unique and not null for PK
* Add any data tests (e.g. counts) to test folder
* Create PR

## Table Naming Convention & Definitions
Using endpoint CALLS from SERVICE TITAN.

* HTS_EXTERNAL.SERVICE_TITAN.CALLS: These are external tables from AWS S3.
* PROD_RAW.SERVICE_TITAN_CALLS: These tables are a 1:1 copy of the source data. For Fivetran we do not need these. For AWS this is where we flatten and insert/update records and actually hold the permanent raw data.
* PROD_DW.FACT_CALL: These tables are structured into Kimball format and can use many raw tables.
* VIEW_LEADS: If SQL is created for reporting or other downstream applications views/tables will be created.

## Conventions & Checklist
Below are conventions used for tables and dbt code.

### dbt
* Use surrogate keys for all tables (dbt_utils.surroage_Key) with naming convention TABLENAME_KEY: {{ dbt_utils.surrogate_key(['column', 'column']) }} AS tablename_key
* Add as config: {{ config( materialized='incremental' ,unique_key = 'XXXX' ) }}
* Add where clause for CDC
* Always use refs and source instead of direct table names: {{ ref('weather_data') }}
* Date format is YYYY-MM-DD
* Materialize models as incremental or tables (unless views in reporting layer)
* Default values are stored as variables in the dbt_project.yml file
* All tables will have schema tests (generic tests) on the yml file (unique, not_null, accepted_values, relationships)
* All logical changes will be tested with a data test (bespoke test) in the test folder
* All source tables will be check for freshness
* Tables aliases should be short but readable. E.g. CUST vs customer or C.
* All words should be singular. E.g. dim_invoice ... raw table names should match the source
* Schema, table and column names should be in snake_case
* Joins should list left table first
* Stay DRY, use macros for code that is repeated often
* Consistency is key! Use the same field names across models where possible, e.g. a key to the customers table should be named customer_id rather than user_id.
* Avoid reserved words as column names
* If a particular configuration applies to all models in a directory, it should be specified in the dbt_project.yml file.
* At a minimum, unique and not_null tests should be applied to the primary key of each model.
* Field names and function names should all be lowercase
* The as keyword should be used when aliasing a field or table
* Always add last updated date to new tables. 

## DW Layer Specific
* Rename columns for clarity (IDs = COLUMN_ID, BOOLEAN = COLUMN_IND)
* Change boolean columns to 'Yes' or 'No' and rename to COLUMN_IND
* Replace all NULL values with default values EXCEPT metrics and surrogate keys (see vars in dbt_project.yml) COALESCE(COLUMN_NAME, {{ var('default_string') }}) AS COLUMN_NAME
* To Dims Add unknown row. (Union select statement with default values).
* General Order of Columns: Keys, Foreign Keys, Dates, IDs, Attributes, Flags, Metrics
* Add column for any date to join to DimDate (keep both date column and number column) TO_NUMBER(TO_VARCHAR(DATE, 'YYYYMMDD')

### Code Review & DoD
Reminders for reviewers of PRs and definition of done:
* Code compiles, runs successfully in schema
* All checklists above for raw or DW is complete
* Generic and data tests are created and succeed
* Reviewers run code from the branch in their schema to view as well as tests

### Environments:
Environments are controlled by changing the schema specified in the job target to "dev" or "prod"
Dev tables are cloned from prod tables in Snowflake

### Jobs:
If possible 1 master job will run all tables once overnight. If this needs to be split up by source then folders will be utilized to do this. Can also utilize tags for this
All dbt run, dbt seed jobs are followed by a test command

Resources:

https://discourse.getdbt.com/t/how-we-structure-our-dbt-projects/355
https://github.com/dbt-labs/corp/blob/master/dbt_style_guide.md
https://github.com/dbt-labs/corp/blob/master/dbt_style_guide.md