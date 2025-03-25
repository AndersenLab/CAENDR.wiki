# Overview

This page describes the site features:

- Submitting strains
- Managing strains
- Requesting strains
- Isotype map

<br/>


***

<br/>


# Managing the Strains List

The source of truth for the set of strains is a set of Google Sheets documents, one for each species on the site.  These documents are used to build a SQL table named `strains`, which in turn populates the strain queries across the site.

<br/>


## Strain Sheets (Google)

The Google Sheets document IDs are specified with a set of GCP secret values, one for each species:
```
ANDERSEN_LAB_STRAIN_SHEET_{ SPECIES }
```

This is the part of the URL that identifies the document, e.g. the URL will be something like:
```
https://docs.google.com/spreadsheets/d/{ SHEET_ID }
```

For more information on these Google Sheets, see the sections [Lab Strain Data](Data-Dependencies#lab-strain-data) and [SQL Database Source Files](Data-Dependencies#sql-database-source-files) of the page [Data Dependencies](Data-Dependencies).  For more information on how this table is used and how to (re)build it, please consult the page [Managing the SQL Database](Managing-the-SQL-Database).

<br/>


## Strain Table (SQL)

