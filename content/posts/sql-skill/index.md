---
date: '2026-12-23T18:07:59+05:30'
draft: true
title: 'SQL Skill'
description: 'SQL Skill for Cursor IDE'
cover:
  image: 'cover.jpeg'
  relative: false
# Add this line for better RSS compatibility:
images: ["cover.jpg"]
---
# How I Built a SQL Skill That Generates Production-Ready Liquibase Scripts

Building database scripts for enterprise systems is repetitive, high-stakes work. One missed schema prefix or one guessed data type can break deployments, delay releases, and create avoidable rework.

To solve this, I created a custom SQL Skill that helps generate and review MSSQL Liquibase scripts with strict guardrails.

> Note: This post intentionally masks all sensitive information with fake sample data.

## The Problem

Our team needed a reliable way to:

- Generate MSSQL scripts faster
- Enforce team SQL conventions consistently
- Reduce review cycles for avoidable formatting and standards issues

Manual script writing was slowing delivery and introducing predictable mistakes.

## The Skill Approach

The skill is designed to be deterministic: it reads authoritative sources, follows fixed templates, and applies mandatory rules every time.

### 1) Always read source-of-truth files first

Before script generation, the skill reads:

- A templates document
- A schema reference document

Masked example paths:

- `C:/Users/analyst.user/OneDrive - AcmeHealth/Desktop/Notes/SQL_Templates.md`
- `C:/Users/analyst.user/OneDrive - AcmeHealth/Desktop/Workspace/ANALYTICS_schema.md`

This avoids "best guess" SQL and keeps output aligned with real structures.
I wrote a python script which generates the schema file, I manually run the script to get the updated schema as when required.

### 2) Apply non-negotiable SQL standards

Every generated/reviewed script enforces rules such as:

- Prefix table/view references with `dbo.` or `[dbo].`
- Use `WITH (NOLOCK)` in all `SELECT` and `JOIN` source tables for views and DML
- Restrict references to approved schema objects only
- Ignore disallowed external schema patterns
- Use clear and consistent table aliases

If a review request violates these rules, the skill marks the script as failed.

### 3) Standardize Liquibase formatting

Every output includes a required Liquibase header and strict delimiter handling.

Masked example:

```sql
--liquibase formatted sql
--changeset dev.user:102 endDelimiter:~~~
```

Each logical changeset must end with:

```sql
~~~
```

### 4) Enforce a predictable file naming convention

The skill uses a strict file-name format so files remain traceable across release processes:

```text
{major}_{minor}_MSSQLSERVER_{ACTION}_{OBJECT}_{REL_VERSION}_{WORKITEM}_{AUTHOR}.sql
```

Masked example:

```text
01_19_MSSQLSERVER_BACKUP_CUSTOMER_PROFILE_REL_21_00_00_WI-65172_DEVUSER.sql
```

## Why This Works

This skill reduces variation where variation is expensive:

- **Speed:** less time spent on boilerplate
- **Quality:** fewer review comments on standards
- **Safety:** less risk of invalid object references
- **Consistency:** predictable scripts across contributors

## What Teams Can Reuse

Even if your environment differs, this pattern is portable:

1. Keep templates and schema docs as mandatory inputs
2. Encode review rules as hard checks, not suggestions
3. Standardize naming and change-set metadata
4. Fail fast on policy violations

## Final Thought

A SQL generator is only as good as its guardrails. The biggest win was not just generating scripts faster, it was ensuring every script is aligned with team standards before it reaches deployment.

If you are building similar automation, start with strict rules first and generation second. That order is what makes the output production-ready.
