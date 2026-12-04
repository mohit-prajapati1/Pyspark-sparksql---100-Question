<p align="center"><img src="assets/spark-practice.svg" alt="PySpark and Spark SQL — 100 hands-on Databricks challenges" width="100%"></p>

# PySpark & Spark SQL — 100 Interview Questions

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-PySpark-3776AB?logo=python&logoColor=white">
<img alt="Apache Spark" src="https://img.shields.io/badge/Apache%20Spark-SQL-E25A1C?logo=apachespark&logoColor=white">
<img alt="Databricks" src="https://img.shields.io/badge/Databricks-Notebooks-FF3621?logo=databricks&logoColor=white">
<img alt="Delta Lake" src="https://img.shields.io/badge/Delta%20Lake-ETL-1676D2">
<img alt="100 notebooks" src="https://img.shields.io/badge/Practice-100%20notebooks-16836B">
</p>

A hands-on data engineering interview preparation repository that goes beyond syntax. Solve the same business problem with **PySpark DataFrame APIs and Spark SQL**, verify correctness, and learn how Apache Spark executes distributed workloads using **Databricks Spark UI**.

[Start Q001](Pyspark%26sparksql%20-%20100%20Question/Q001.ipynb) · [Question index](#question-index) · [Getting started](#getting-started) · [Spark-ui guide](#spark-ui-guide) · [Practice log](PRACTICE_LOG.md)

> **Practice-first:** notebooks contain problem statements, dataset setup, Spark internals topics and solution cells. This is a learning workspace, not a claim that every question is solved, tested or verbatim from an employer interview.

## What you will learn

- Write equivalent DataFrame and SQL transformations, from cleaning and aggregation to windows and complex types.
- Handle realistic edge cases: duplicates, NULLs, ties, missing keys, nested JSON and out-of-order changes.
- Build production-style incremental ETL, CDC, SCD and Delta MERGE workflows.
- Read logical and physical plans; diagnose shuffle, skew, spills, join strategies and adaptive execution.
- Compare results and measured performance rather than assuming one API is faster.

## Learning workflow

```mermaid
flowchart LR
 A["Read problem + run dataset"] --> B["PySpark solution"]
 A --> C["Spark SQL solution"]
 B --> D["Validate expected output"]
 C --> D
 D --> E["Learn relevant Spark concepts"]
 E --> F["Explain plans + Spark UI"]
 F --> G["Optimize + record observations"]
```

## Roadmap

| Questions | Topic | Internals focus | Start |
|---|---|---|---|
| 1–10 | Data cleaning, filtering & transformations | Nulls, duplicates, expressions | [Q001](Pyspark%26sparksql%20-%20100%20Question/Q001.ipynb) |
| 11–20 | GroupBy & aggregations | Partial/final aggregation, shuffle | [Q011](Pyspark%26sparksql%20-%20100%20Question/Q011.ipynb) |
| 21–30 | Joins & set operations | Join strategies, cardinality | [Q021](Pyspark%26sparksql%20-%20100%20Question/Q021.ipynb) |
| 31–45 | Window functions | Partitioning, sorting, frames | [Q031](Pyspark%26sparksql%20-%20100%20Question/Q031.ipynb) |
| 46–55 | Date & time problems | Date expressions, gaps and islands | [Q046](Pyspark%26sparksql%20-%20100%20Question/Q046.ipynb) |
| 56–65 | Pivot, arrays, explode & JSON | Complex types, Generate | [Q056](Pyspark%26sparksql%20-%20100%20Question/Q056.ipynb) |
| 66–80 | Advanced business scenarios | Sessionization, retention, skew | [Q066](Pyspark%26sparksql%20-%20100%20Question/Q066.ipynb) |
| 81–90 | ETL, CDC, SCD & Delta Lake | MERGE, history, incremental loads | [Q081](Pyspark%26sparksql%20-%20100%20Question/Q081.ipynb) |
| 91–100 | Performance & Spark internals | AQE, caching, spills, Photon | [Q091](Pyspark%26sparksql%20-%20100%20Question/Q091.ipynb) |

## Getting started

1. Use a Databricks workspace with running All-Purpose Compute and appropriate permissions. A compatible Spark/Delta environment may also work with notebook adjustments.
2. In the workspace, create a Git folder (or import individual Jupyter notebooks) using:
   ```text
   https://github.com/mohit-prajapati1/Pyspark-sparksql---100-Question.git
   ```
3. Open a notebook, attach compute, read the problem statement, then run its dataset setup cell.
4. Implement the PySpark solution and the SQL solution separately. If setup does not register a temporary view, create it explicitly using the DataFrame and view name specified by that question.
5. Validate both results, inspect the execution plans and record findings in the [practice log](PRACTICE_LOG.md).

> [!WARNING]
> Advanced notebooks may contain hard-coded catalog/schema names, table overwrite operations, large generated datasets and intentionally inefficient baselines. Replace catalog/schema settings with an isolated, authorized practice location before running setup. Q100 generates millions of rows; scale down initially to control cost. Reset mutable targets between PySpark and SQL runs. Do not run these exercises against production tables. Terminate compute when finished.

## Repository structure

```text
.
├── README.md
├── PRACTICE_LOG.md
├── assets/
│   └── spark-practice.svg
└── Pyspark&sparksql - 100 Question/
    ├── Q001.ipynb
    ├── Q002.ipynb
    ├── ...
    └── Q100.ipynb
```

### Inside a notebook

Each exercise is intended to be self-contained: a problem statement, dataset or setup instructions, internals concepts and separate practice cells. Advanced notebooks may also include a deliberately inefficient baseline or persistent Delta tables.

For example, [Q001](Pyspark%26sparksql%20-%20100%20Question/Q001.ipynb) contains an employee dataset with exact duplicate rows, NULL keys and salaries, and conflicting records for the same employee ID. [Q060](Pyspark%26sparksql%20-%20100%20Question/Q060.ipynb) covers nested customer JSON, while [Q085](Pyspark%26sparksql%20-%20100%20Question/Q085.ipynb) introduces Delta MERGE. [Q100](Pyspark%26sparksql%20-%20100%20Question/Q100.ipynb) is an end-to-end performance diagnosis challenge.

## How Spark executes your code

```mermaid
flowchart TD
 P["PySpark DataFrame API"] --> L["Logical plan"]
 S["Spark SQL"] --> L
 L --> A["Analysis and Catalyst optimization"]
 A --> X["Physical plan"]
 X --> R["Runtime execution / AQE where applicable"]
 R --> J["Jobs"]
 J --> T["Stages"]
 T --> K["Tasks processing partitions"]
 K --> O["Results and execution metrics"]
 R -. "inspect" .-> U["Spark UI"]
```

Conceptual execution model: actual operators, jobs and stage counts depend on runtime, Photon, configuration and data distribution.

## Spark UI guide

On All-Purpose Compute, open **Compute → your compute → Spark UI**. Identify the execution corresponding to your solution, not the dataset setup or validation jobs.

| Tab | Inspect |
|---|---|
| Jobs | Job IDs, duration, status |
| Stages | Task distribution, shuffle read/write, spill, skipped stages |
| SQL / DataFrame | Physical operators, output rows, initial/final adaptive plan |
| Executors | Cores, tasks, GC, shuffle and memory metrics |
| Storage | Cached partitions and storage consumption |
| Environment | Relevant Spark configuration |

For a small result DataFrame (assign your own solution to these names):

```python
pyspark_result.explain("extended")
sql_result.explain("extended")

pyspark_result.explain("formatted")
pyspark_result.collect()  # small results only
pyspark_result.explain("formatted")
```

Repeat for SQL. For large outputs, use an appropriate bounded or distributed action instead of collecting everything to the driver. Use the same workload and settings for performance comparisons; avoid mistaking setup, cache warm-up or validation time for query runtime.

### Validate equivalent results

```python
# For small, unordered, exact-result exercises:
assert pyspark_result.dtypes == sql_result.dtypes
assert pyspark_result.exceptAll(sql_result).count() == 0
assert sql_result.exceptAll(pyspark_result).count() == 0
```

Also compare both results to the independently expected output. Validate ordering separately and apply suitable tolerances for floating-point aggregates. For Delta exercises, compare isolated target tables instead.

## Question index

All 100 notebooks are linked below.

### Data cleaning, filtering & transformations (1–10)

[Q001](Pyspark%26sparksql%20-%20100%20Question/Q001.ipynb) · [Q002](Pyspark%26sparksql%20-%20100%20Question/Q002.ipynb) · [Q003](Pyspark%26sparksql%20-%20100%20Question/Q003.ipynb) · [Q004](Pyspark%26sparksql%20-%20100%20Question/Q004.ipynb) · [Q005](Pyspark%26sparksql%20-%20100%20Question/Q005.ipynb) · [Q006](Pyspark%26sparksql%20-%20100%20Question/Q006.ipynb) · [Q007](Pyspark%26sparksql%20-%20100%20Question/Q007.ipynb) · [Q008](Pyspark%26sparksql%20-%20100%20Question/Q008.ipynb) · [Q009](Pyspark%26sparksql%20-%20100%20Question/Q009.ipynb) · [Q010](Pyspark%26sparksql%20-%20100%20Question/Q010.ipynb)

### GroupBy & aggregations (11–20)

[Q011](Pyspark%26sparksql%20-%20100%20Question/Q011.ipynb) · [Q012](Pyspark%26sparksql%20-%20100%20Question/Q012.ipynb) · [Q013](Pyspark%26sparksql%20-%20100%20Question/Q013.ipynb) · [Q014](Pyspark%26sparksql%20-%20100%20Question/Q014.ipynb) · [Q015](Pyspark%26sparksql%20-%20100%20Question/Q015.ipynb) · [Q016](Pyspark%26sparksql%20-%20100%20Question/Q016.ipynb) · [Q017](Pyspark%26sparksql%20-%20100%20Question/Q017.ipynb) · [Q018](Pyspark%26sparksql%20-%20100%20Question/Q018.ipynb) · [Q019](Pyspark%26sparksql%20-%20100%20Question/Q019.ipynb) · [Q020](Pyspark%26sparksql%20-%20100%20Question/Q020.ipynb)

### Joins & set operations (21–30)

[Q021](Pyspark%26sparksql%20-%20100%20Question/Q021.ipynb) · [Q022](Pyspark%26sparksql%20-%20100%20Question/Q022.ipynb) · [Q023](Pyspark%26sparksql%20-%20100%20Question/Q023.ipynb) · [Q024](Pyspark%26sparksql%20-%20100%20Question/Q024.ipynb) · [Q025](Pyspark%26sparksql%20-%20100%20Question/Q025.ipynb) · [Q026](Pyspark%26sparksql%20-%20100%20Question/Q026.ipynb) · [Q027](Pyspark%26sparksql%20-%20100%20Question/Q027.ipynb) · [Q028](Pyspark%26sparksql%20-%20100%20Question/Q028.ipynb) · [Q029](Pyspark%26sparksql%20-%20100%20Question/Q029.ipynb) · [Q030](Pyspark%26sparksql%20-%20100%20Question/Q030.ipynb)

### Window functions (31–45)

[Q031](Pyspark%26sparksql%20-%20100%20Question/Q031.ipynb) · [Q032](Pyspark%26sparksql%20-%20100%20Question/Q032.ipynb) · [Q033](Pyspark%26sparksql%20-%20100%20Question/Q033.ipynb) · [Q034](Pyspark%26sparksql%20-%20100%20Question/Q034.ipynb) · [Q035](Pyspark%26sparksql%20-%20100%20Question/Q035.ipynb) · [Q036](Pyspark%26sparksql%20-%20100%20Question/Q036.ipynb) · [Q037](Pyspark%26sparksql%20-%20100%20Question/Q037.ipynb) · [Q038](Pyspark%26sparksql%20-%20100%20Question/Q038.ipynb) · [Q039](Pyspark%26sparksql%20-%20100%20Question/Q039.ipynb) · [Q040](Pyspark%26sparksql%20-%20100%20Question/Q040.ipynb) · [Q041](Pyspark%26sparksql%20-%20100%20Question/Q041.ipynb) · [Q042](Pyspark%26sparksql%20-%20100%20Question/Q042.ipynb) · [Q043](Pyspark%26sparksql%20-%20100%20Question/Q043.ipynb) · [Q044](Pyspark%26sparksql%20-%20100%20Question/Q044.ipynb) · [Q045](Pyspark%26sparksql%20-%20100%20Question/Q045.ipynb)

### Date & time problems (46–55)

[Q046](Pyspark%26sparksql%20-%20100%20Question/Q046.ipynb) · [Q047](Pyspark%26sparksql%20-%20100%20Question/Q047.ipynb) · [Q048](Pyspark%26sparksql%20-%20100%20Question/Q048.ipynb) · [Q049](Pyspark%26sparksql%20-%20100%20Question/Q049.ipynb) · [Q050](Pyspark%26sparksql%20-%20100%20Question/Q050.ipynb) · [Q051](Pyspark%26sparksql%20-%20100%20Question/Q051.ipynb) · [Q052](Pyspark%26sparksql%20-%20100%20Question/Q052.ipynb) · [Q053](Pyspark%26sparksql%20-%20100%20Question/Q053.ipynb) · [Q054](Pyspark%26sparksql%20-%20100%20Question/Q054.ipynb) · [Q055](Pyspark%26sparksql%20-%20100%20Question/Q055.ipynb)

### Pivot, arrays, explode & JSON (56–65)

[Q056](Pyspark%26sparksql%20-%20100%20Question/Q056.ipynb) · [Q057](Pyspark%26sparksql%20-%20100%20Question/Q057.ipynb) · [Q058](Pyspark%26sparksql%20-%20100%20Question/Q058.ipynb) · [Q059](Pyspark%26sparksql%20-%20100%20Question/Q059.ipynb) · [Q060](Pyspark%26sparksql%20-%20100%20Question/Q060.ipynb) · [Q061](Pyspark%26sparksql%20-%20100%20Question/Q061.ipynb) · [Q062](Pyspark%26sparksql%20-%20100%20Question/Q062.ipynb) · [Q063](Pyspark%26sparksql%20-%20100%20Question/Q063.ipynb) · [Q064](Pyspark%26sparksql%20-%20100%20Question/Q064.ipynb) · [Q065](Pyspark%26sparksql%20-%20100%20Question/Q065.ipynb)

### Advanced business scenarios (66–80)

[Q066](Pyspark%26sparksql%20-%20100%20Question/Q066.ipynb) · [Q067](Pyspark%26sparksql%20-%20100%20Question/Q067.ipynb) · [Q068](Pyspark%26sparksql%20-%20100%20Question/Q068.ipynb) · [Q069](Pyspark%26sparksql%20-%20100%20Question/Q069.ipynb) · [Q070](Pyspark%26sparksql%20-%20100%20Question/Q070.ipynb) · [Q071](Pyspark%26sparksql%20-%20100%20Question/Q071.ipynb) · [Q072](Pyspark%26sparksql%20-%20100%20Question/Q072.ipynb) · [Q073](Pyspark%26sparksql%20-%20100%20Question/Q073.ipynb) · [Q074](Pyspark%26sparksql%20-%20100%20Question/Q074.ipynb) · [Q075](Pyspark%26sparksql%20-%20100%20Question/Q075.ipynb) · [Q076](Pyspark%26sparksql%20-%20100%20Question/Q076.ipynb) · [Q077](Pyspark%26sparksql%20-%20100%20Question/Q077.ipynb) · [Q078](Pyspark%26sparksql%20-%20100%20Question/Q078.ipynb) · [Q079](Pyspark%26sparksql%20-%20100%20Question/Q079.ipynb) · [Q080](Pyspark%26sparksql%20-%20100%20Question/Q080.ipynb)

### ETL, CDC, SCD & Delta Lake (81–90)

[Q081](Pyspark%26sparksql%20-%20100%20Question/Q081.ipynb) · [Q082](Pyspark%26sparksql%20-%20100%20Question/Q082.ipynb) · [Q083](Pyspark%26sparksql%20-%20100%20Question/Q083.ipynb) · [Q084](Pyspark%26sparksql%20-%20100%20Question/Q084.ipynb) · [Q085](Pyspark%26sparksql%20-%20100%20Question/Q085.ipynb) · [Q086](Pyspark%26sparksql%20-%20100%20Question/Q086.ipynb) · [Q087](Pyspark%26sparksql%20-%20100%20Question/Q087.ipynb) · [Q088](Pyspark%26sparksql%20-%20100%20Question/Q088.ipynb) · [Q089](Pyspark%26sparksql%20-%20100%20Question/Q089.ipynb) · [Q090](Pyspark%26sparksql%20-%20100%20Question/Q090.ipynb)

### Performance & Spark internals (91–100)

[Q091](Pyspark%26sparksql%20-%20100%20Question/Q091.ipynb) · [Q092](Pyspark%26sparksql%20-%20100%20Question/Q092.ipynb) · [Q093](Pyspark%26sparksql%20-%20100%20Question/Q093.ipynb) · [Q094](Pyspark%26sparksql%20-%20100%20Question/Q094.ipynb) · [Q095](Pyspark%26sparksql%20-%20100%20Question/Q095.ipynb) · [Q096](Pyspark%26sparksql%20-%20100%20Question/Q096.ipynb) · [Q097](Pyspark%26sparksql%20-%20100%20Question/Q097.ipynb) · [Q098](Pyspark%26sparksql%20-%20100%20Question/Q098.ipynb) · [Q099](Pyspark%26sparksql%20-%20100%20Question/Q099.ipynb) · [Q100](Pyspark%26sparksql%20-%20100%20Question/Q100.ipynb)

## Further reading

- [Apache Spark documentation](https://spark.apache.org/docs/latest/)
- [PySpark API reference](https://spark.apache.org/docs/latest/api/python/)
- [Spark SQL reference](https://spark.apache.org/docs/latest/sql-ref.html)
- [Databricks documentation](https://docs.databricks.com/)
- [Delta Lake documentation](https://docs.delta.io/latest/)

## Project status

The repository is a practice collection; solution completion and measured execution results are tracked separately in the [practice log](PRACTICE_LOG.md). Question notebooks are preserved as the source of truth for datasets and problem statements.
