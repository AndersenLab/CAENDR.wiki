# Overview

This page outlines how to set up the site, including all the external data dependencies.

<br />

## Data Sources

Data files that must be uploaded to GCP.

| Name | Description | Bucket | Read More |
| --- | --- | --- | --- |
| Containerized Tool Data Files | Data files used by the CaeNDR tools, both on the site page and during tool operation. | multiple | [link](#containerized-tool-data-files) |
| SQL Database Source Files | Large data files used to build the SQL tables, which in turn allow much more efficient querying of the data. | `DB` | [link](#sql-database-source-files) |
| Dataset Release Files | Species-specific data files included in the periodic CaeNDR dataset releases. | `PUBLIC` | [link](#dataset-release-files) |
| Strain Photos | Pictures of where specific strains were collected. | `PHOTOS` | [link](#strain-photos) |
| BAM/BAI Files | Genome data files used in some tools & available for user download. | `PRIVATE` | [link](#bambai-files) |

<br />

## Configuring the Site

Setup tasks that can be performed on a running version of the site, local or public.

| Task | Notes | Read More |
| --- | --- | --- |
| Create a new admin user | You'll have some trouble using the site unless you do this one... | [link](#create-a-new-admin-user) |
| Load containers | Pull the available tool container versions. Must be performed for tools to be usable. | [link](#load-containers) |
| Build SQL tables | Build the SQL database tables required by the site. | [link](#build-sql-tables) |

<br />

## Configuring External Services

External (non-GCP) data sources & service integrations.

| Service | Notes | Read More |
| --- | --- | --- |
| Google Sheets    | Tracking strain orders, lab strains, etc. | [link](#google-sheets) |
| Google Analytics | Monitoring site usage. | [link](#google-analytics) |
| Sentry           | Monitoring service to track errors, crashes, etc. | [link](#sentry) |


<br/>

***

<br/>



# Data Sources

This section outlines internal data sources (i.e. uploaded to GCP) that are required for CaeNDR functionality.

## Containerized Tool Data Files

### Nemascan

Nemascan requires species data to be manually uploaded to cloud storage to make it accessible to the pipeline:

`${MODULE_SITE_BUCKET_PRIVATE_NAME}/NemaScan/input_data`

<br/>


## SQL Database Source Files

This section describes the data sources required for each of the SQL database tables.  For more information on these tables, please consult the page [Managing the SQL Database](Managing-the-SQL-Database).


### Strains

The strains table is built from species-specific Google Sheet documents.  The document IDs are specified with the GCP secret values:
```
ANDERSEN_LAB_STRAIN_SHEET_{ SPECIES }
```

For more information on linking to these Google Sheets, see the section [Lab Strain Data](#lab-strain-data).  For more information on how this table is used and how to (re)build it, please consult the page [Managing the SQL Database](Managing-the-SQL-Database).


### Wormbase Genes

The wormbase gene & wormbase gene summary tables are linked, and built from the following files:

| File | Table | Bucket | Path (Env Var) | Filename (Env Var) | File Type |
| :--- | :---- | :----- | :------------- | :----------------- | :-------- |
| Gene GFF | `wormbase_gene_summary`     | `DB_OPERATIONS` | `MODULE_DB_OPERATIONS_RELEASE_FILEPATH` | `GENE_GFF_FILENAME`  | Zipped GFF (`.gff3.gz`) |
| Gene GTF | `wormbase_gene`             | `DB_OPERATIONS` | `MODULE_DB_OPERATIONS_RELEASE_FILEPATH` | `GENE_GTF_FILENAME`  | Zipped GTF (`.gtf.gz`)  |
| Gene IDs | `wormbase_gene`             | `DB_OPERATIONS` | `MODULE_DB_OPERATIONS_RELEASE_FILEPATH` | `GENE_IDS_FILENAME`  | Zipped Text (`.txt.gz`) |

For more information on configuring these filenames, consult the page [Tokens & Variables](Tokens-&-Variables#sql-table-source-files).


### Strain Variant Annotation

The strain variant annotation data is built from a CSV file zipped with `gzip`:

| File | Table | Bucket | Path (Env Var) | Filename (Env Var) | File Type |
| :--- | :---- | :----- | :------------- | :----------------- | :-------- |
| SVA CSV  | `strain_variant_annotation` | `DB_OPERATIONS` | `MODULE_DB_OPERATIONS_SVA_FILEPATH`     | `SVA_CSVGZ_FILENAME` | Zipped CSV (`.csv.gz`)  |

For more information on configuring this filename, consult the page [Tokens & Variables](Tokens-&-Variables#sql-table-source-files).


### Phenotype Database

The phenotype database table is build from two sources:

- The `trait_file` datastore entities, recording trait files uploaded (a) by the Andersen Lab or (b) by public CaeNDR users. These can be found under GCP Datastore Studio by querying for the kind `trait_file`.

- The individual CSV trait files in the database.  These are contained in the `DB_OPERATIONS` bucket, in the filepath specified by the `MODULE_DB_OPERATIONS_TRAITFILE_PUBLIC_FILEPATH` environment variable.

For more information on configuring the trait file path, consult the page [Tokens & Variables](Tokens-&-Variables#sql-table-source-files).


<br/>


## Dataset Release Files

To add a Dataset Release to the site through the Admin panel, you will first have to upload the release files to:
```
{ MODULE_SITE_BUCKET_PUBLIC_NAME }/dataset_release/{ SPECIES }/{ RELEASE }
```

Originally, the uploaded `{RELEASE}` folder was required to use the file and directory structure described in the [AndersenLab dry guide](https://andersenlab.org/dry-guide/2021-12-01/cendr/).  I believe this is still the case, but the most up-to-date version of the structure is in the code itself: please consult the `ReportType` object `V2` in the [Dataset Release model file](../blob/development/src/pkg/caendr/caendr/models/datastore/dataset_release.py).

<br/>


## Strain Photos

Strain photos should be uploaded to the `PHOTOS` bucket under the appropriate species folder, and named using the format `{ STRAIN }.jpg`.  If there are multiple photos of one strain, subsequent photos may be named `{ STRAIN }_2.jpg`, `{ STRAIN }_3.jpg`, etc.  The full filename template is:

| Name | Bucket | Filepath |
| :--- | :----- | :------- |
| First Photo | `PHOTOS` | `{ SPECIES }/{ STRAIN }.jpg` |
| Subsequent Photos | `PHOTOS` | `{ SPECIES }/{ STRAIN }_N.jpg` |

For example, if you want to upload two photos of the (fictional) *C. elegans* strain "ABC1234", then you would upload them as:

| Name | Bucket | Filepath |
| :--- | :----- | :------- |
| Picture 1 | `PHOTOS` | `c_elegans/ABC1234.jpg` |
| Picture 2 | `PHOTOS` | `c_elegans/ABC1234_2.jpg` |

When a photo is uploaded to this bucket, the `img_thumb_gen` module will automatically create a thumbnail version of this photo, with the suffix `.thumb` added before the file extension.  Using the above example, `img_thumb_gen` should create the following additional files for you:

| Name | Bucket | Filepath |
| :--- | :----- | :------- |
| Picture 1 Thumbnail | `PHOTOS` | `c_elegans/ABC1234.thumb.jpg` |
| Picture 2 Thumbnail | `PHOTOS` | `c_elegans/ABC1234_2.thumb.jpg` |

For more information on buckets, see __.  For more information on the tokens & variables in these path names, see the [Tokens & Variables](Tokens-&-Variables) page.

<br/>


## BAM/BAI Files

BAM and BAI files are stored in:

| File Type | Bucket | Path |
| :-- | :-- | :-- |
| BAM | `MODULE_SITE_BUCKET_PRIVATE_NAME` | `bam/{ SPECIES }/{ STRAIN }.bam` |
| BAI | `MODULE_SITE_BUCKET_PRIVATE_NAME` | `bam/{ SPECIES }/{ STRAIN }.bam.bai` |

For more information on buckets, see __.  For more information on the tokens & variables in these path names, see the [Tokens & Variables](Tokens-&-Variables) page.

<br/>

***

<br/>

# Configuring the Site

This section outlines setup tasks that can be performed on a running version of the site, local or public.

## Create a New Admin User

To gain admin access to the site, you must first create a new user, then bump this user object to the admin role:

1.  Create a new user by logging in to the site.
2.  Once the account has been created, navigate to Google Cloud Datastore and select the correct database.
3.  Query by the kind `user` and locate the entity you just created. NOTE: Make sure you've got the right user!
4.  Manually edit this `user` entity to promote your new account to the admin role.  This can be accomplished by adding `"admin"` to the `roles` field list.

<br/>


## Load Containers

Before the containerized tools (Nemascan, Heritability, Indel Primer) can be used for the first time, the available container versions must be loaded from docker hub. Visiting the 'Tool Versions' page in the 'Admin' portal will import this data automatically:

1.  Log in to the site as an admin user.  If you don't have an admin account, perform the steps [above](#create-a-new-user).
2.  Navigate to the Admin portal. This can be accessed through the profile button in the top right-hand corner, or by navigating directly to the URL `/admin`.
3.  Under the "Tool & Database Administration" section, navigate to "Manage Tool Containers".  (This might also be titled "Tool Container Versions", or even just "Tool Versions".)
4.  The container versions will be imported automatically on page load.  Double-check the table values to confirm the tool sources, versions, etc.

<br />


## Build SQL Tables

Before you can use many of the site features, you must build the tables in the site's SQL database.  In particular, the `strains` table is used on many pages across the site.

Consult the page [Managing the SQL Database](Managing-the-SQL-Database#building-sql-tables) for instructions on setting up these tables.  Note that this page references the [SQL Database Source Files](#sql-database-source-files) above.

<br/>


***

<br/>


# Configuring External Services

This section outlines external data sources & service integrations (i.e. separate from GCP) that are involved in CaeNDR functionality.

<br/>


##  Google Sheets

### Strain Orders

To allow the website to write to the Google Sheet where orders are recorded, you must add the Google Sheets service account as an editor for the sheet specified by the environment variable `ANDERSEN_LAB_ORDER_SHEET`.  The service account will be constructed from the following environment variables:
```
{ GOOGLE_SHEETS_SERVICE_ACCOUNT_NAME }@{ GOOGLE_CLOUD_PROJECT_ID }.iam.gserviceaccount.com
```
For more information on these variables, see the [Tokens & Variables](Tokens-&-Variables) page.

### Lab Strain Data

The lab collection data for each strain are also hosted in species-specific Google Sheet documents.  The document IDs are specified with the GCP secret values:
```
ANDERSEN_LAB_STRAIN_SHEET_{ SPECIES }
```
The data in these sheets is compiled into the `strains` SQL table.  For more information on loading this data, see the [SQL Database Source Files](#sql-database-source-files) section above.  For more information on how this table is used and how to (re)build it, please consult the page [Managing the SQL Database](Managing-the-SQL-Database).

<br/>


## Google Analytics

To view the `about/statistics` page, you must add the Google Analytics service account user to the Google Analytics account:
```
{ GOOGLE_ANALYTICS_SERVICE_ACCOUNT_NAME }@{ GOOGLE_CLOUD_PROJECT_ID }.iam.gserviceaccount.com
```

For more information on these variables, see the [Tokens & Variables](Tokens-&-Variables) page.

<br/>


## Sentry

...