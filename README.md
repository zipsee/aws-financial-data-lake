# aws-financial-data-lake

A file lands in S3 and nobody should have to click anything for it to end up in an
Athena table. That was the bar for this one. It's a proof of concept for a wealth-
management style dataset (customers, accounts, products, portfolios, transactions),
built the way I'd build the real thing at work: S3 layers, Glue PySpark jobs, Step
Functions in the middle, Terraform for the infra.

I stood everything up with the AWS CLI first to see it work, then rewrote it as
Terraform so it could be torn down and rebuilt. Region is `ap-south-1`.

## How it flows

```mermaid
flowchart TD
    SRC[CSV drop] --> LAND[(S3 landing/)]
    LAND -->|ObjectCreated| VAL[Lambda: landing_validator]
    VAL -->|header + row checks pass| BRZ[(bronze/)]
    VAL -->|fail| REJ[(rejected/)]
    LAND -->|ObjectCreated| TRG[Lambda: start_pipeline]
    TRG --> SFN{{Step Functions}}
    SFN --> B2S[Glue: bronze_to_silver]
    B2S -->|valid rows| SLV[(silver/)]
    B2S -->|bad rows| QUA[(quarantine/null, duplicate,<br/>business_rule)]
    SFN --> S2G[Glue: silver_to_gold]
    S2G --> GLD[(gold/ dims + fact)]
    GLD --> CRW[Glue crawler] --> ATH[Athena]
```

The validator is the cheap gate. It only reads headers and counts rows, so a file with
a missing column gets bounced to `rejected/` before a Glue job spins up a cluster for it.
Row-level problems are Glue's job: nulls in key columns, duplicate IDs, and business
rules like negative balances or a transaction with zero quantity. Each failure type
gets its own quarantine prefix so you can tell at a glance what broke, not just that
something did. Bronze is cast to an explicit schema on read, so type problems surface
there too. (Terraform also creates `quarantine/schema/` and `quarantine/datatype/`
prefixes that nothing writes to yet.)

Gold is a small star: `dim_customer`, `dim_account`, `dim_product`, `dim_portfolio`,
`dim_date`, and `fact_transaction`.

## Repo layout

```
glue/            bronze_to_silver.py, silver_to_gold.py
lambdas/         landing_validator.py, start_pipeline.py
stepfunctions/   state machine definition (ASL)
terraform/       everything except the validator Lambda, see below
iam/             the policies I used during the CLI build
s3-notifications/
sample-data/     five entity CSVs plus bad_customer.csv to exercise quarantine
```

## Running it

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # bucket names are global, change it
terraform init && terraform plan
terraform apply
aws s3 cp ../sample-data/customer.csv s3://<your-bucket>/landing/customer/
```

Then watch the execution in the Step Functions console and query `financial_poc` in
the `financial-poc` Athena workgroup. `terraform destroy` tears it down; empty the bucket
first, since versioning is on.

## What broke and how I fixed it

The first Athena query against the fact table failed with `TABLE_NOT_FOUND` for
`financial_poc.fact_transaction`. The crawler was pointed at `gold/dim_customer/`
only, because that was the first table I tested. Pointing it at `gold/` fixed the
missing table, but it also registered a stray table called `gold` from the prefix
itself. Fine for a POC. In a real setup I'd give each Gold table its own crawler target
or skip the crawler and create the tables in Terraform.

The second one was quieter. The Terraform shipped in this repo originally sat in a zip,
and when I unpacked it to clean up the repo, `terraform validate` refused it: every
variable was written as a one-line block with two arguments, which HCL doesn't allow.
It had clearly never been validated from that copy. Rewritten as normal blocks, it
passes now. The same cleanup turned up two versions of `silver_to_gold.py`: the loose
one only built `dim_customer` and the fact table, the one inside the zip built every
dimension. The full one is the one in `glue/` now.

## Gaps I know about

The validator Lambda isn't in Terraform yet, only the trigger, so a fresh `apply` skips
the landing check. There's no CDC or SCD2, no incremental processing (every run reads
the full silver layer), and no alerting beyond Step Functions' own failure state. EMR
isn't used here. Glue was enough at this data size.

## What I would do differently

I'd write Terraform from day one instead of translating CLI commands afterwards. The
translation is where the bad HCL and the missing Lambda crept in. I'd also put the
data quality rules in a config file rather than inline in the Glue script; at 600
lines, `bronze_to_silver.py` is doing too much.
