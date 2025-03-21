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

These steps describe how to add data to the strain sheet, load it into the site database, then load the strain data, wormbase gene information, and strain variant annotation data into the site's SQL database:

- `Admin -> Strain Sheet`: The google sheet linked here must be populated with the strain data that you want to load into the site's internal database.
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild strain table from Google Sheet'. (No other fields are required)
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild wormbase gene table from external sources' (Wormbase Version number required)
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild Strain Annotated Variant table from .csv.gz file' (Strain Variant Annotation Version number required). This operation expects the .csv.gz source file to already exist in the Cloud Bucket location described below.

<br/>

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

`${MODULE_SITE_BUCKET_PUBLIC_NAME}/dataset_release/c_elegans/${RELEASE_VERSION}`

using the file and directory structure described in the [AndersenLab dry guide](https://andersenlab.org/dry-guide/2021-12-01/cendr/)

<br/>

## Strain Photos

Strain photos should be named using the format `<strain>.jpg` and uploaded to a bucket where the img_thumb_gen module will automatically create thumbnails with the format `<strain>.thumb.jpeg`:

`${MODULE_SITE_BUCKET_PHOTOS_NAME}/c_elegans/<strain>.jpg` -> `${MODULE_SITE_BUCKET_PHOTOS_NAME}/c_elegans/<strain>.thumb.jpg`

<br/>

## BAM/BAI Files

BAM and BAI files are stored in:

`${MODULE_SITE_BUCKET_PRIVATE_NAME}/bam/c_elegans/<strain>.bam`
`${MODULE_SITE_BUCKET_PRIVATE_NAME}/bam/c_elegans/<strain>.bam.bai`

<br/>

***

<br/>

# Configuring the Site

## Create a New User

Create a new user and log in to the site. Once the account has been created, you can manually promote it to admin by editing the `user` entity in Google Cloud Datastore.


## Load Containers

(Nemascan, Heritability, Indel Primer)

Before these tools can be used for the first time, the available container versions must be loaded from docker hub. Visiting the 'Tool Versions' page in the 'Admin' portal will import this data automatically:

`Admin -> Tool Versions`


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

<br/>


## Google Analytics

You must also add the google analytics service account user to the Google Analytics account to view the 'about/statistics' page:
{GOOGLE_ANALYTICS_SERVICE_ACCOUNT_NAME}@{GOOGLE_CLOUD_PROJECT_ID}.iam.gserviceaccount.com

<br/>

## Sentry

...