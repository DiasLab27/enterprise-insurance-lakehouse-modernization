# Business Problem

## Context

An Enterprise Insurance Organization runs its analytical estate on Hadoop: Hive tables, Spark jobs and years of accumulated dependencies. It wants a governed lakehouse for seven domains: insurance policies, claims, risk management, fraud detection, customer 360, regulatory reporting and partner data sharing.

## The real problem is continuity

Moving files is easy. Insurance makes migration hard for four reasons:

| Reason | Effect on migration |
|---|---|
| Figures feed closings, reserves and regulatory reports | A small difference must be explained, not only detected |
| Policies live for decades | History and past business rules must survive |
| Policy and claim records are deeply nested | A naive flattening multiplies amounts |
| Reinsurers, brokers and regulators depend on extracts | A cutover affects people outside the company |

## What is known and what is not

| Topic | Known from sources | Unknown |
|---|---|---|
| Origin platform | Hadoop, batch-heavy | Distribution, version, size, security model, contract end date |
| Workloads | Hive and Spark implied | Count, complexity, schedules, unused share |
| Target | Azure Databricks, ADLS Gen2, medallion layers | Region, landing zone, capacity |
| Sources | Files, PostgreSQL, APIs, event streams | Volumes, change rates |
| Consumers | Reinsurers, brokers, regulators, applications | Service levels, extract sizes |

The unknowns are the reason the study provides an [inventory method](../06-delivery-strategy/hadoop-migration-strategy.md) instead of an invented inventory.

## Central question

> How can a historical data estate move to an enterprise lakehouse without compromising business continuity, data quality, security and cost control?

The short answer: migrate **one business domain at a time**, run both platforms until the business has signed the reconciliation, and pay for the overlap knowingly.
