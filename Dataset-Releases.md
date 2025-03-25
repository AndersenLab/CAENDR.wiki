# Overview

This page describes the workflow for creating a new dataset release for a specific species.

Dataset releases are species-specific and version-specific.  This page makes frequent use of the tokens `SPECIES` and `RELEASE` for these values.  For more information on token values, please see the page [Tokens & Variables](Tokens-&-Variables).

<br/>


***

<br/>


# Data Locations

This section describes the data available through the individual release pages.

<br/>


## Release Version 2

All files are held in the Dataset Release bucket, under the specified release folder.  For more information, see the `V2` instance of the `ReportType` class in the [dataset release file (code link)](../src/pkg/caendr/caendr/models/datastore/dataset_release.py).

### Report Files

| File Name | Filepath |
| :-------- | :------- |
| `release_notes`                     | `release_notes_v2.md` |
| `summary`                           | `summary.md` |
| `methods`                           | `methods.md` |
| `alignment_report`                  | `alignment_report.html` |
| `gatk_report`                       | `gatk_report.html` |
| `concordance_report`                | `concordance_report.html` |

### Divergent Regions

| File Name | Filepath |
| :-------- | :------- |
| `divergent_regions_strain_bed_gz`   | `browser_tracks/{RELEASE}_{SPECIES}_divergent_regions_strain.bed.gz` |
| `divergent_regions_strain_bed`      | `browser_tracks/{RELEASE}_{SPECIES}_divergent_regions_strain.bed` |

### Filters

| File Name | Filepath |
| :-------- | :------- |
| `soft_filter_vcf_gz`                | `variation/WI.{RELEASE}.soft-filter.vcf.gz` |
| `soft_filter_vcf_gz_tbi`            | `variation/WI.{RELEASE}.soft-filter.vcf.gz.tbi` |
| `soft_filter_isotype_vcf_gz`        | `variation/WI.{RELEASE}.soft-filter.isotype.vcf.gz` |
| `soft_filter_isotype_vcf_gz_tbi`    | `variation/WI.{RELEASE}.soft-filter.isotype.vcf.gz.tbi` |
| `hard_filter_vcf_gz`                | `variation/WI.{RELEASE}.hard-filter.vcf.gz` |
| `hard_filter_vcf_gz_tbi`            | `variation/WI.{RELEASE}.hard-filter.vcf.gz.tbi` |
| `hard_filter_isotype_vcf_gz`        | `variation/WI.{RELEASE}.hard-filter.isotype.vcf.gz` |
| `hard_filter_isotype_vcf_gz_tbi`    | `variation/WI.{RELEASE}.hard-filter.isotype.vcf.gz.tbi` |
| `impute_isotype_vcf_gz`             | `variation/WI.{RELEASE}.impute.isotype.vcf.gz` |
| `impute_isotype_vcf_gz_tbi`         | `variation/WI.{RELEASE}.impute.isotype.vcf.gz.tbi` |

### Filter Trees

| File Name | Filepath |
| :-------- | :------- |
| `hard_filter_min4_tree`             | `tree/WI.{RELEASE}.hard-filter.min4.tree` |
| `hard_filter_min4_tree_pdf`         | `tree/WI.{RELEASE}.hard-filter.min4.tree.pdf` |
| `hard_filter_isotype_min4_tree`     | `tree/WI.{RELEASE}.hard-filter.isotype.min4.tree` |
| `hard_filter_isotype_min4_tree_pdf` | `tree/WI.{RELEASE}.hard-filter.isotype.min4.tree.pdf` |

### Haplotypes

| File Name | Filepath |
| :-------- | :------- |
| `haplotype_png`                     | `haplotype/haplotype.png` |
| `haplotype_pdf`                     | `haplotype/haplotype.pdf` |
| `sweep_pdf`                         | `haplotype/sweep.pdf` |
| `sweep_summary_tsv`                 | `haplotype/sweep_summary.tsv` |

### Transposons

| File Name | Filepath |
| :-------- | :------- |
| `transposon_calls`                 | `{RELEASE}_{SPECIES}_transposon_calls.bed` |


<br/>

***

<br/>


# Release Page Rendering

This section describes how the release data is used to render the release page tabs.

<br/>


## Release Notes

The "Release Notes" section is rendered from the Markdown file `release_notes`, and the "Release Summary" section is rendered from the Markdown file `summary`.  For the locations of these files, see the section [Report Files](#report-files).

NOTE: In the Release Summary, the "Genome" value should correspond with the `GENOME` token for this release.  For more information on tokens, please see the page [Tokens & Variables](Tokens-&-Variables).

<br/>


## Other Tabs

### Methods

Rendered from the `methods` Markdown file.
For the location of this file, see the section [Report Files](#report-files).

### Alignment Summary

Rendered from the `alignment_report` Markdown file.
For the location of this file, see the section [Report Files](#report-files).

### Variant Summary

Rendered from the `gatk_report` Markdown file.
For the location of this file, see the section [Report Files](#report-files).

### Concordance

Rendered from the `concordance_report` Markdown file.
For the location of this file, see the section [Report Files](#report-files).

### Haplotypes

Rendered from the `haplotype_png` and `haplotype_pdf` files.
For the locations of these files, see the section [Haplotypes](#haplotypes).

### Swept Haplotypes

Rendered from the `sweep_pdf` and `sweep_summary_tsv` files.
For the locations of these files, see the section [Haplotypes](#haplotypes).

### Species Tree

Rendered from the `hard_filter_isotype_min4_tree_pdf` file.
For the location of this file, see the section [Filter Trees](#filter-trees).

<br/>


***

<br/>


# Deploying a New Release