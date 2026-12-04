# Concordia

Concordia is an open-source entity resolution and data reconciliation framework built with Python, PySpark, and Spark SQL.

It is designed to identify and reconcile records representing the same real-world entity across different data sources, even when the records contain spelling differences, inconsistent formats, missing information, or conflicting values.

The goal is to make entity resolution reusable and configurable, rather than having to build a separate matching pipeline for every dataset.

## What it aims to do

- Accept two or more DataFrames from different sources.
- Inspect schemas and map columns with different names to common attributes.
- Standardise inconsistent data before matching.
- Generate candidate records using configurable blocking strategies.
- Identify exact and approximate matches using similarity algorithms.
- Resolve ambiguous matches and conflicting attribute values.
- Generate consolidated records, also known as golden records.
- Evaluate matching results using relevant quality metrics.

## Technology

- Python
- PySpark
- Apache Spark SQL
- Databricks

## Project Structure

The project currently contains an initial entity resolution prototype and a separate notebook for developing the universal framework.

The framework is being developed incrementally, with the intention of eventually extracting its components into a reusable Python package.

## Development Status

The initial prototype explores synthetic data generation, Soundex-based blocking, Jaro-Winkler similarity, weighted matching, and golden record creation.

The universal framework is currently under development. Its initial components include DataFrame input management, schema inspection, and column mapping.

Future development will focus on standardisation, candidate generation, matching, reconciliation, and packaging the framework for use in other Spark environments.

## Using Concordia

The long-term goal is to allow users to clone or install Concordia in their own Databricks or Apache Spark environments, connect their DataFrames, configure their matching rules, and run the entity resolution workflow.

Installation instructions and usage examples will be added once the reusable package is ready.

## License

MIT License

## COPYRIGHT
Copyright © 2026 Sanya Shaikh. All rights reserved.
