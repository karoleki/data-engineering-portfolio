# Urban Data Platform

A data engineering portfolio project focused on collecting, storing, processing, and analyzing urban data from multiple sources.

The project will initially focus on Gdańsk, Poland, and will gradually evolve into an end-to-end data platform as new technologies are introduced throughout the Data Engineering learning roadmap.

## Project Goals

- Collect data from multiple external sources and APIs.
- Design and maintain relational databases using PostgreSQL.
- Practice database normalization and schema migrations.
- Handle large datasets and continuous data ingestion.
- Improve query performance through indexing and optimization.
- Build reliable and repeatable data pipelines.
- Develop an end-to-end data engineering solution using modern tools.

## Planned Data Sources

The platform is intended to integrate several types of urban data:

| Source | Data |
|---|---|
| Open-Meteo API | Weather conditions and historical measurements |
| GIOŚ | Air quality measurements (PM2.5, PM10, etc.) |
| Public transport data | Stops, routes, schedules and transport information |
| OpenStreetMap | Geographic and infrastructure data |
| Synthetic datasets | Traffic intensity, road events and additional measurements |
| Public websites | Selected information collected through web scraping |

Actual sources, APIs, availability, and licensing conditions will be verified during implementation.

## Architecture

The project will gradually develop around the following logical data flow:

```text
External Data Sources
        |
        v
      RAW
        |
        v
    STAGING
        |
        v
      CORE
        |
        v
    ANALYTICS
```

- **RAW** – original data collected from external sources.
- **STAGING** – cleaned, standardized, and validated data.
- **CORE** – structured and normalized data model.
- **ANALYTICS** – datasets and views prepared for analytical queries.

Initially, these layers will be implemented using PostgreSQL schemas. Their implementation may evolve as additional technologies are introduced.

## Current Focus: SQL & PostgreSQL

The first development phase focuses on relational database design, SQL, and PostgreSQL.

### Planned Tasks

- Set up a PostgreSQL development environment using Docker.
- Design an intentionally imperfect legacy database model.
- Populate the database with data from multiple sources.
- Practice SQL fundamentals, joins, aggregations, CTEs, and window functions.
- Identify problems caused by denormalized data structures.
- Design a normalized target database model.
- Perform a database migration while new data continues to arrive.
- Validate migrated data and ensure consistency.
- Analyze query execution plans using `EXPLAIN ANALYZE`.
- Benchmark and optimize queries using indexes and other PostgreSQL features.
- Explore table partitioning where justified by performance measurements.

### Migration Strategy

A key part of this phase is simulating the evolution of an existing database.

The project will begin with a legacy schema containing deliberate design limitations. A new, normalized schema will then be introduced.

The migration process will include:

1. Creating the new database structure.
2. Migrating historical records.
3. Handling incoming data during migration.
4. Validating data consistency and completeness.
5. Switching to the new schema.
6. Documenting rollback considerations.

The objective is to demonstrate practical database migration skills rather than simply creating a database from scratch.

## Planned Technology Stack

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| SQL | Data querying and transformation |
| Docker | Development environment |
| Python | Data ingestion and processing |
| Google Cloud Platform | Cloud infrastructure |
| Google BigQuery | Cloud data warehouse |
| Apache Airflow | Pipeline orchestration |
| dbt | SQL-based data transformations |
| Apache Spark | Distributed data processing |
| Git & GitHub | Version control and collaboration |

Technologies will be introduced progressively as the project develops.

## Repository Structure

The repository structure will evolve throughout development. The initial focus will be on the database and SQL components.

```text
3.sql_oraz_postgresql/
├── README.md
├── database/
│   ├── legacy/
│   ├── migrations/
│   ├── raw/
│   ├── staging/
│   ├── core/
│   └── analytics/
├── ingestion/
│   ├── api/
│   ├── scraping/
│   └── generators/
├── exercises/
├── benchmarks/
├── tests/
└── docs/
```

Directories and files will be added as they become necessary.

## Development Approach

The project is developed incrementally, following the Data Engineering learning roadmap.

Each significant feature or improvement will be implemented in a separate Git branch and merged into the main branch through a Pull Request.

The repository will document not only the final implementation but also important technical decisions, performance measurements, migration strategies, and lessons learned.

I hope to learn a lot.

---

**Project status:** Planning / Initial development  
**Primary focus:** SQL & PostgreSQL  
**Location:** Gdańsk, Poland
