# Challenge B: Census import

## Problem

To obtain a price quote for an employer's benefits, a benefits advisor needs the employer's
**census**: one row per employee, typically including date of birth, salary, coverage tier and
dependents. Employers provide censuses as spreadsheets in inconsistent formats. Headers may span two
rows, dependents may appear in additional columns, files may include totals rows, and a single
column may contain dates in several formats.

These files are currently cleaned by hand before being sent to insurance carriers for quoting.
Errors at this stage result in inaccurate quotes.

Build a tool that parses a census file, maps each column to a standard schema, and reports data
quality issues before the census is used for quoting.

## Users

An account manager at a benefits advisor. They are knowledgeable about benefits but not about data
processing. They need to upload the employer's file, review a clean result, and identify exactly
which rows require correction.

## Provided materials

- Six census files from three fictional employers, in `data/census/files/`. All individuals are
  fictional.
- The standard schema in `data/census/fields.json`: field types, accepted values, and which fields
  are required for quoting.
- Previously observed header names for each field, in `data/census/aliases.json`.

## Requirements

1. A user uploads any file in `data/census/files/`, and the tool locates the data table, identifying
   header rows and excluding titles, notes, empty columns and totals.
2. Each column is mapped to a standard field or marked as ignored. The user can see each mapping and
   its confidence level, and can change it.
3. The tool distinguishes employees from dependents and links each dependent to an employee.
4. The result shows employee counts by coverage tier and a list of data quality issues, each
   referencing the affected rows. A file missing a required field is blocked from quoting, and the
   user is shown the reason.
5. Importing the same file twice produces the same result and creates no duplicate records.

## Known difficulties

The files intentionally include difficult cases, among them: headers spanning two rows, dependents
in repeated columns, a legacy Windows encoding with accented names, mixed date formats within one
column, and duplicate employees. The list is not exhaustive. Identifying the remaining cases and
deciding how to handle them is part of the challenge.

## Beyond the requirements

Surprise us. The requirements above are the starting point. Research the problem, understand the
users, and take the product in a direction you believe would make a meaningful difference. We are
particularly interested in ideas we have not thought of ourselves.
