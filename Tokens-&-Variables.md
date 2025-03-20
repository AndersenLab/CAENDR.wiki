# Tokens

Tokens are changing values that may be used in strings.  They are typically used in filenames / filepaths, to distinguish e.g. between data files for different species or different releases.

For example, some filepaths may be given in the format:
```
... /{ SPECIES }/{ RELEASE }/sample_file_name-{ SPECIES }-{ RELEASE }.txt
```

If we wanted to use the version of this file associated with *C. elegans* from the (made-up) CaeNDR release on Jan 1, 2000, we would look for the file:
```
... /c_elegans/20000101/sample_file_name-c_elegans-20000101.txt
```

## Token List

| Token | Description | Values |
| :---- | :---------- | :----- |
| `SPECIES` | The relevant *Caenorhabditis* species for a given dataset or operation. The (unofficial) format is genus initial + underscore + species name -- in our case, this means all valid values begin with `c_`. | `c_elegans`, `c_briggsae`, `c_tropicalis` |
| `RELEASE` | The CaeNDR release that a data file was released in. New values added when new dataset releases are created. | "YYYYMMDD" format |
| `SVA`     | The CaeNDR release to use for the Strain Variant Annotation table & tool. This has the same format (and possible values?) as the `RELEASE` token, but is kept separate because this tool may lag behind the most recent CaeNDR release - i.e. the `SVA` release and the "main" release may be different. | "YYYYMMDD" format, same as `RELEASE` |
| `GENOME`  | An attached to a given release, relevant for locating the correct FASTA file. I believe this is now a more generic version of the `WB` token, since CaeNDR expanded from using specifically WormBase data to also using lab-produced genomes. Typically 1-to-1 with `RELEASE` values, but (a) it is possible for multiple CaeNDR releases to use the same genome, and (b) the genome value may be lab-internal or lab-specific, i.e. have some meaning within the lab that isn't captured by the CaeNDR release value alone. | Could be anything - `WS276` (from WormBase), `Feb2020` (from Andersen Lab), etc. |
| `STRAIN`  | An identifier for a specific strain. Mostly relevant for the Genome Browser tool's IGV Browser element, which needs to pull files for specific strains. | `BRC20067`, etc. |
| `USER_ID` | The unique internal ID of a CaeNDR user who submitted a given data file, e.g. a phenotype trait file. | GCP Datastore Key |
| `PRJ`     | WormBase project number associated with a dataset or release. Pulled from WormBase. May not be relevant going forward, with new CaeNDR release format. | `PRJNA13758`, etc. |
| `WB`      | WormBase version associated with a dataset or release. Pulled from WormBase. May not be relevant going forward, with new CaeNDR release format. | `WS276`, etc. |

A few notes:
- Probably 85~90% of the time, you only need to care about the `SPECIES` and `RELEASE` tokens.  All the others are pretty niche and context-specific; the `SVA` token, for example, is pretty much only relevant to the Strain Variant Annotation tool.
- The `SVA` token may be referred to with `RELEASE`, if the Strain Variant Annotation versioning scheme isn't relevant from a particular perspective.  (This can be a bit confusing, but also, it's pretty infrequent that we actually care about this difference.)
- The `GENOME` token value is relevant when creating a new dataset release, and will appear on the Dataset Release page. It's mostly used to associate lab-internal versioning with CaeNDR release versioning.  It's possible for multiple releases to use the same `GENOME` value, if they're based on the same FASTA genome file.
- The tokens `PRJ` and `WB` are holdovers from an older dataset versioning system, and don't appear to be very relevant going forward. It may be helpful to know what they meant, though, if dealing with old data.
