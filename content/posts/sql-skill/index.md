---
date: '2026-12-23T18:07:59+05:30'
draft: false
title: 'How to Build a SQL Skill for MSSQL Liquibase Automation'
description: 'Learn how to build a production-ready SQL skill for MSSQL Liquibase scripts using strict templates, a Python-generated schema.md file, and rule-based SQL validation.'
cover:
  image: 'cover.jpeg'
  relative: false
# Add this line for better RSS compatibility:
images: ["cover.jpg"]
---
# How I Built a Schema-Aware SQL Skill for Cursor

AI coding assistants are good at generating SQL, but there's one problem I kept running into: **AI doesn't know my application's database schema.**

Every time I needed a query, I had to provide the table names, columns, and data types. For simple queries, this was manageable. But when creating views or stored procedures involving multiple tables, providing all that information became tedious.

I wanted to avoid repeating the same context in every prompt, so I built a custom SQL Skill for Cursor.

## 1. Making AI Aware of My Database Schema

I started by writing a Python script that queries SQL Server's `INFORMATION_SCHEMA` to extract table and column metadata.

In our application, table names follow an application-specific prefix. I used this convention to filter the metadata and generate a Markdown file containing only the relevant tables.

For example, the generated `schema.md` contains information like:

```text
ANALYTICS_CUSTOMER
  CUSTOMER_ID     int
  CUSTOMER_NAME   nvarchar(200)
  EMAIL           nvarchar(255)

ANALYTICS_ORDER
  ORDER_ID        int
  CUSTOMER_ID     int
  ORDER_DATE      datetime2
```

*All database objects in this article use fictional names.*

I then configured my Cursor Skill to read this file whenever it generates SQL.

Now, instead of providing table structures, I can simply ask:

> Create a view combining customer details with their orders.

The AI can look up the relevant tables and columns from `schema.md`.

Since our application follows naming conventions for primary and foreign key columns, AI can also infer possible join conditions. Of course, these relationships still need to be verified.

**Why a Markdown file instead of connecting AI directly to the database?**

Our database schema doesn't change frequently, so I didn't see a need to query it for every request. I can regenerate the file whenever the schema changes.

This keeps the approach simple and avoids unnecessary database access.

## 2. Adding SQL Standards and Liquibase Templates

Once I had the schema reference working, I extended the Skill to handle another repetitive task: following our project's SQL and Liquibase conventions.

We already had templates for different types of SQL scripts. I made these templates available to the Skill and added instructions to follow our existing standards.

Some of these include:

- Using `dbo.` prefixes for table and view references.
- Applying `WITH (NOLOCK)` where required by our project conventions.
- Following consistent table alias conventions.
- Restricting references to approved database objects.
- Using predefined Liquibase changeset headers and delimiters.

For example, our Liquibase scripts follow this format:

```sql
--liquibase formatted sql
--changeset dev.user:102 endDelimiter:~~~

-- SQL statements

~~~
```

We also follow a specific file naming convention:

```text
{major}_{minor}_MSSQLSERVER_{ACTION}_{OBJECT}_{REL_VERSION}_{WORKITEM}_{AUTHOR}.sql
```

Instead of remembering or specifying these details every time, I let the Skill reference the existing templates.

The Skill can also help review scripts against these conventions, although generated SQL still requires developer validation.

## 3. How I Use It

My workflow is now straightforward:

1. **Maintain the schema reference:** Run the Python script when database structures change.
2. **Describe the requirement:** Ask Cursor to create or modify a SQL object.
3. **Generate the script:** The Skill uses the schema reference and SQL templates.
4. **Review the output:** Verify the SQL logic, inferred joins, and deployment requirements.

The biggest difference is that my prompts can focus on *what I want to build* rather than explaining *how my database is structured*.

## 4. What I Learned

A few things stood out while building this:

**1. Better context makes AI more useful.**

Instead of writing increasingly detailed prompts, I found it more practical to maintain a reusable reference containing the information AI needs.

**2. Existing templates are worth reusing.**

I didn't need AI to invent SQL conventions. Our project already had them. I just needed a way to make those conventions available consistently.

**3. Simple solutions can be enough.**

I could have connected AI directly to SQL Server for live metadata access, but a locally generated Markdown file solved my problem without additional integration.

## Final Thoughts

What started as a way to avoid repeatedly copying table structures into prompts turned into a reusable SQL Skill for generating MSSQL Liquibase scripts.

It doesn't replace SQL reviews or testing, but it helps me spend less time providing database context and correcting repetitive formatting issues.

**My biggest takeaway: Sometimes, making AI more effective isn't about writing better prompts. It's about giving it the right context to work with.**
