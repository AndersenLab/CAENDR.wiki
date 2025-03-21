Unfortunately, for historical(?) reasons, there are approximately 3~4 different definitions of "tool" in this project.  Fortunately, we have this guide to disambiguate!  Isn't documentation great.

In practice, these definitions go from more broad to more specific; this is a good rule of thumb, although in principal, they don't have to.


- On the CaeNDR front-end, a "tool" is one of multiple interactive pages that allow front-end users to explore, operate on, and download data.  These will be referred to as "front-end tools" or "tool pages".
- From an account <-> data standpoint, a "tool" is any feature of the CaeNDR site that allows front-end users to generate an output report that is stored to their account.  These will be referred to as "report tools".
- From an infrastructure standpoint, a "tool" is any functionality of the CaeNDR site that runs containerized code in the background, updating the user once this computation is finished.  These are often called "containerized tools".
- From a GitHub project standpoint, a "tool" is any runnable feature with a distinct codebase managed by the Andersen Lab.

Most of the time, the only distinctions that really matter conceptually are "front-end tools" vs. "containerized tools":
- The former each have dedicated CaeNDR pages for access, and are presented as "tools" to front-end users.
- The latter each have dedicated CaeNDR account pages for a user's past reports, and share lots of Python infrastructure through the use of subclassing.

It is also helpful to refer to the "front-end tools" that are NOT "containerized tools" as "browser tools", since both are meant to let users browse genomic data (and were historically referred to as "browsers").


| User-Facing Name        | Preferred Internal Name | Historical Names | Tool Page? | Report? | Containerized? | Separate GitHub? |
| --- | --- | --- | --- | --- | --- | --- |
| Genome Browser          | `genome_browser`             | `gbrowser`                     | :white_check_mark: | - | - | - |
| Variant Annotation      | `variant_annotation`         | `vbrowser`                     | :white_check_mark: | - | - | - |
| Genetic Mapping         | `genetic_mapping`            | `nemascan`, `nemascan_nxf`     | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Pairwise Indel Finder   | `pairwise_indel_finder`      | `indel_primer`, `indel_finder` | :white_check_mark: | :white_check_mark: | :white_check_mark: | - |
| Heritability Calculator | `heritability_calculator`    | `heritability`                 | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Phenotype Database and Analysis | `phenotype_database` |                                | :white_check_mark: | :white_check_mark: | - | - |


Types of Tools:

<table>
  <tr>
    <td colspan="2">Front-End Tools</td>
  </tr>
  <tr>
    <td>Browser Tools</td>
    <td>Report Tools</td>
  </tr>
</table>