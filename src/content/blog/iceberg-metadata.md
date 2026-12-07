---
title: "Iceberg metadata: let it sleep in your bed or keep it out back?"
date: "2026-12-07"
description: "Why listing Iceberg columns gets complicated, and what DuckDB’s eager table resolution changes."
---

I wanted a list of columns. This is usually the boring part.

In DuckDB, I can query `information_schema.columns` and get the names and types of the columns in my tables. But when I attached an Iceberg REST catalog, some tables showed up with a single column called `__`. If I ran `DESCRIBE` on a specific table and tried again, its real columns appeared. Same query, different answer, depending on which table I’d looked at first. [DuckDB Iceberg issue #1289](https://github.com/duckdb/duckdb-iceberg/issues/1289)

This makes sense once you look at the API. An Iceberg REST catalog can list table identifiers in a namespace. Getting a table’s schema means loading that table’s metadata. If an engine has to do that separately for 100 tables, “show me all the columns” can mean 100 table-load requests. You can see why DuckDB would wait until someone actually asks about a table. [Iceberg REST Catalog API](https://iceberg.apache.org/rest-catalog-spec/)

## Where does the metadata sleep?

Snowflake’s catalog-linked databases take one approach. Connect an external Iceberg REST catalog and Snowflake discovers namespaces and registers remote tables in a Snowflake database. You get a familiar interface, and Snowflake does work in the background to maintain it. Snowflake’s docs spell out how that discovery and registration work shows up in usage. I used to think of metadata as the free part. [Snowflake catalog-linked databases](https://docs.snowflake.com/en/user-guide/tables-iceberg-catalog-linked-database)

DuckDB’s default, `lazy`, makes a different choice. It can tell you a table exists and defer loading its schema until you access the table. That works beautifully when you know which table you want. It gets weird when your entire job is finding out what columns are out there. [DuckDB Iceberg options](https://duckdb.org/docs/2.0/core_extensions/iceberg/iceberg_options)

I used to think of those as the two options. Let the metadata sleep in your bed, or make it stay out back. DuckDB now has a third option.

## DuckDB can resolve schemas eagerly

Set `TABLE_RESOLUTION 'eager'` when you attach the Iceberg catalog. DuckDB resolves table schemas as it enumerates tables, so `information_schema.columns` can return the actual columns without a round of `DESCRIBE` calls first. Here’s what that looks like in DuckDB 2.0 with an existing catalog secret. [DuckDB Iceberg options](https://duckdb.org/docs/2.0/core_extensions/iceberg/iceberg_options) · [DuckDB ATTACH example](https://duckdb.org/docs/2.0/quack/troubleshooting)

```sql
LOAD iceberg;

ATTACH 'warehouse' AS lake (
    TYPE iceberg,
    URI 'https://catalog.example.com',
    SECRET iceberg_catalog_secret,
    TABLE_RESOLUTION 'eager'
);

SELECT table_schema, table_name, column_name, data_type
FROM information_schema.columns
WHERE table_catalog = 'lake'
ORDER BY table_schema, table_name, ordinal_position;
```

I like this because the same engine can serve two very different workloads. If I’m querying a handful of known tables, I can leave resolution lazy. If I’m building a schema inventory, I can ask for all the columns in one SQL query and accept that enumerating a large catalog may take longer. The schemas still come from the external catalog. What I get to choose is when DuckDB goes and gets them. [DuckDB Iceberg options](https://duckdb.org/docs/2.0/core_extensions/iceberg/iceberg_options)

## Why I care as a dbt person

Every time we add another branch to a dbt adapter to get a damn list of tables or columns, my first thought is, “This shouldn’t be our problem.”

My second thought is that this is exactly the kind of thing I want a dbt adapter to deal with. Redshift, for example, exposes `SVV_ALL_TABLES` for a combined view and recommends `SHOW TABLES` for discovery across local, datashare, and external catalog contexts. If you maintain tools that work across engines, you have to know which door to knock on. If you’re writing a dbt model, you probably have other things to do. [Redshift SVV_ALL_TABLES](https://docs.aws.amazon.com/redshift/latest/dg/r_SVV_ALL_TABLES.html)

I used to think this was last-mile polish that would disappear once Iceberg support matured. I’ve changed my mind. The REST spec gives engines a common way to list tables and load their metadata. Each engine still has to decide how much work to do when someone asks, “What columns do I have?” Sometimes I want to look up one table. Sometimes I want to inventory the lake. I’m glad DuckDB lets me say which one I’m here for.
