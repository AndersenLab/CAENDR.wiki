# Tokens

Tokens are changing values that may be used in strings.  They are typically used in filenames / filepaths, to distinguish e.g. between data files for different species or different releases.

| Token | Description | Values |
| :---- | :---------- | :----- |
| `SPECIES` | The relevant *Caenorhabditis* species for a given dataset or operation. The (unofficial) format is genus initial + underscore + species name -- in our case, this means all valid values begin with `c_`. | `c_elegans`, `c_briggsae`, `c_tropicalis` |
| `RELEASE` | The CaeNDR release that a data file was released in. New values added when new dataset releases are created. | "YYYYMMDD" format |
| `PRJ`     | ... | ... |
| `WB`      | ... | ... |
| `SVA`     | ... | ... |
| `STRAIN`  | ... | ... |
| `GENOME`  | ... | ... |
| `USER_ID` | ... | ... |