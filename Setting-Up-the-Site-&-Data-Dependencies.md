# Overview

This page outlines how to set up the site, including all the external data dependencies.



# Initial Setup

Create a new user and log in to the site. Once the account has been created, you can manually promote it to admin by editing the `user` entity in Google Cloud Datastore.



# Tool Dependencies

## Containerized Tools (Nemascan, Heritability, Indel Primer)
-------------------------------------------------------------------
Before these tools can be used for the first time, the available container versions must be loaded from docker hub. Visiting the 'Tool Versions' page in the 'Admin' portal will import this data automatically:

`Admin -> Tool Versions`

## Nemascan
-------------------------------------------------------------------
Nemascan requires species data to be manually uploaded to cloud storage to make it accessible to the pipeline:

`${MODULE_SITE_BUCKET_PRIVATE_NAME}/NemaScan/input_data`



# Data Dependencies

This section outlines external data sources that are required for CaeNDR functionality.


##  Strain Orders Google Sheet

To allow the website to write to the google sheet where orders are recorded, you must add the Google Sheets service account as an editor for the sheet specified by the environment variable `ANDERSEN_LAB_ORDER_SHEET`.  The service account will be constructed from the following environment variables:
```
{ GOOGLE_SHEETS_SERVICE_ACCOUNT_NAME }@{ GOOGLE_CLOUD_PROJECT_ID }.iam.gserviceaccount.com
```


## SQL Database

These steps describe how to add data to the strain sheet, load it into the site database, then load the strain data, wormbase gene information, and strain variant annotation data into the site's SQL database:

- `Admin -> Strain Sheet`: The google sheet linked here must be populated with the strain data that you want to load into the site's internal database.
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild strain table from Google Sheet'. (No other fields are required)
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild wormbase gene table from external sources' (Wormbase Version number required)
- `Admin -> ETL Operations`: click 'New Operation' then 'Rebuild Strain Annotated Variant table from .csv.gz file' (Strain Variant Annotation Version number required). This operation expects the .csv.gz source file to already exist in the Cloud Bucket location described below.


## Strain Variant Annotation

The strain variant annotation data is built from a CSV file.  This file should be:
  - versioned with the date of the release, having the format `YYYYMMDD`.  This is referred to with the token `{ RELEASE }`
  - compressed with `gzip`
  - uploaded to:
    ```
    { MODULE_DB_OPERATIONS_BUCKET_NAME }/strain_variant_annotation/{ SPECIES }/{ RELEASE }/WI.strain-annotation.bcsq.{ RELEASE }.csv.gz
    ```


## Release Files
-------------------------------------------------------------------
To add a Dataset Release to the site through the Admin panel, you will first have to upload the release files to:

`${MODULE_SITE_BUCKET_PUBLIC_NAME}/dataset_release/c_elegans/${RELEASE_VERSION}`

using the file and directory structure described in the [AndersenLab dry guide](https://andersenlab.org/dry-guide/2021-12-01/cendr/)


## Strain Photos
-------------------------------------------------------------------
Strain photos should be named using the format `<strain>.jpg` and uploaded to a bucket where the img_thumb_gen module will automatically create thumbnails with the format `<strain>.thumb.jpeg`:

`${MODULE_SITE_BUCKET_PHOTOS_NAME}/c_elegans/<strain>.jpg` -> `${MODULE_SITE_BUCKET_PHOTOS_NAME}/c_elegans/<strain>.thumb.jpg`


## BAM/BAI Files
-------------------------------------------------------------------
BAM and BAI files are stored in:

`${MODULE_SITE_BUCKET_PRIVATE_NAME}/bam/c_elegans/<strain>.bam`
`${MODULE_SITE_BUCKET_PRIVATE_NAME}/bam/c_elegans/<strain>.bam.bai`





# Miscellaneous Service Dependencies

## Google Analytics

You must also add the google analytics service account user to the Google Analytics account to view the 'about/statistics' page:
{GOOGLE_ANALYTICS_SERVICE_ACCOUNT_NAME}@{GOOGLE_CLOUD_PROJECT_ID}.iam.gserviceaccount.com