# Overview

This page outlines how to set up the site, including all the external data dependencies.

<br />

## Data Sources

Data files that must be uploaded to GCP.

| Name | Description | Bucket | Read More |
| --- | --- | --- | --- |
| Containerized Tool Data Files | Data files used by the CaeNDR tools, both on the site page and during tool operation. | multiple | link |
| SQL Database Source Files | Large data files used to build the SQL tables, which in turn allow much more efficient querying of the data. | `DB` | link |
| Dataset Release Files | Species-specific data files included in the periodic CaeNDR dataset releases. | `PUBLIC` | link |
| Strain Photos | Pictures of where specific strains were collected. | `PHOTOS` | link |
| BAM/BAI Files | Genome data files used in some tools & available for user download. | `PRIVATE` | link |

<br />

## Configuring the Site

Setup tasks that can be performed with a running version of the site, local or public.

| Task | Notes | Read More |
| --- | --- | --- |
| Create a new user for yourself | You'll have some trouble using the site unless you do this one... | link |
| Load containers | Pull the available tool container versions. Must be performed for tools to be usable. | link |

<br />

## Configuring External Services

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



### Strain Variant Annotation

The strain variant annotation data is built from a CSV file.  This file should be:
  - versioned with the date of the release, having the format `YYYYMMDD`.  This is referred to with the token `{ RELEASE }`
  - compressed with `gzip`
  - uploaded to:
    ```
    { MODULE_DB_OPERATIONS_BUCKET_NAME }/strain_variant_annotation/{ SPECIES }/{ RELEASE }/WI.strain-annotation.bcsq.{ RELEASE }.csv.gz
    ```

<br/>

## Dataset Release Files

To add a Dataset Release to the site through the Admin panel, you will first have to upload the release files to:
```
{ MODULE_SITE_BUCKET_PUBLIC_NAME }/dataset_release/{ SPECIES }/{ RELEASE }
```

The uploaded `{RELEASE}` folder should use the file and directory structure described in the [AndersenLab dry guide](https://andersenlab.org/dry-guide/2021-12-01/cendr/).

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

## Create a New User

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

This section describes how to (re)build the different tables in the site's SQL database.

The following table lists the SQL table rebuild operations, with links to the data files required by each:

| Database Operation | Tables | Required Files |
| :--- | :--- | :--- |
| "Rebuild strain table from google sheet" | `strains` | [link]() |
| "Rebuild wormbase gene table from external sources" | `wormbase_gene` & `wormbase_gene_summary` | [link]() |
| "Rebuild Strain Annotated Variant table from .csv.gz file" | `strain_annotated_variant` | [link]() |
| "Rebuild all Phenotype trait tables from database" | `phenotype_database`, `phenotype_metadata` | [link]() |
| "Rebuild All Tables" | all tables listed above | [link]() |


To build (or rebuild) a site SQL table, perform the following steps:

1.  Ensure that all require data files / sources exist for the table & species you want to rebuild.  Consult the table above for details.
2.  Log in to the site as an admin user.  If you don't have an admin account, perform the steps [above](#create-a-new-user).
3.  Navigate to the Admin portal. This can be accessed through the profile button in the top right-hand corner, or by navigating directly to the URL `/admin`.
4.  Under the "Tool & Database Administration" section, navigate to "Perform Database Operations".
5.  Click the "New Operation" button (right-hand side above the data table).
6.  Select the database operation for the SQL table(s) you want to rebuild. Consult the table above for details.
7.  Select all species you want to rebuild the table for.
8.  Enter a quick note to identify this operation.
9.  Click "Start". This will begin the operation, and redirect you to the table of operations.
10. Monitor the new operation for a moment to ensure it is set to `RUNNING`.  If it enters an error state, you will need to debug before trying again.

You can monitor the operations page for the operation to complete; you should(?) also receive an email notification when the operation completes.

<br/>


***

<br/>


# Configuring External Services

##  Google Sheets

### Strain Orders

To allow the website to write to the google sheet where orders are recorded, you must add the Google Sheets service account as an editor for the sheet specified by the environment variable `ANDERSEN_LAB_ORDER_SHEET`.  The service account will be constructed from the following environment variables:
```
{ GOOGLE_SHEETS_SERVICE_ACCOUNT_NAME }@{ GOOGLE_CLOUD_PROJECT_ID }.iam.gserviceaccount.com
```
For more information on these variables, see the [Tokens & Variables](Tokens-&-Variables) page.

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