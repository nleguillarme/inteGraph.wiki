**Warning:** this documentation is obsolete ! To consult the latest version of the documentation, please visit [the homepage of the inteGraph project](https://nleguillarme.github.io/inteGraph/).

`inteGraph` helps you build a knowledge graph by integrating multiple data sources into a target ontology. Data sources can be (and often are) distributed on several machines, on the local network and/or on the web. To be suitable for automatic processing by `inteGraph`, data must be accessible in a (semi-)structured form, for instance as tabular (e.g. tables in relational databases or in CSV files) or hierarchical data (e.g. data in XML or JSON format).

To add a new data source to your `inteGraph` project, create a new directory in your `sources` directory, and create a file `source.cfg` in this directory.

# The `source.cfg` file

The source configuration file can contain the following sections:

## [core]

| Property | Description | Values
| --- | --- | --- |
| `source_id` | The identifier of the data source. | **(required)** <br /> **Example:** `my_data_source` |

## [extract]

The properties in the `[extract]` section vary depending on the data source type. Currently, `inteGraph` supports the following types of data sources:
* **File-like data sources:** `inteGraph` can download files from remote or local data sources by specifying the local path or URL of the data file. Archive files, including compressed archives, are supported.
* **REST-like data sources:** `inteGraph` can extract data from remote databases exposed through a web-based API by sending HTTP GET requests to the API endpoint. Paginated results are supported, as long as the API is using offset-based pagination (using the `limit` and `offset` query parameters).

### [extract.file]

| Property | Description | Values
| --- | --- | --- |
| `file_path` | The local path or URL of the data file. | **(required)** |

### [extract.api]

| Property | Description | Values
| --- | --- | --- |
| `conn_id` | The connection identifier.<br /> See [[Configuring connections to data sources\|Configuring-connections-to-data-sources]]. | **(required)** |
| `endpoint` | The endpoint to be called. | **(required)** |
| `query` | The query. | **(required)** |
| `limit` | The maximum number of results per page in case of paginated results. | **(optional)** |

## [transform]

The properties in the `[transform]` section vary depending on the data format. Currently, `inteGraph` only supports [delimiter-separated formats](https://en.wikipedia.org/wiki/Delimiter-separated_values).

| Property | Description | Values
| --- | --- | --- |
| `format` | The data format. | **(required)** <br /> **Valid:** `csv` |
| `delimiter` | The field delimiter. | **(required)** <br /> **Example:** `"\t"` |
| `chunksize` | This will split the data in chunks for parallel processing. | **(required)** <br /> **Example:** `1000` |

### [transform.cleanse]

This section is **optional**. You can specify the path to an external script (Python or R script) containing dataset-specific data cleansing operations.

| Property | Description | Values
| --- | --- | --- |
| `script` | The path to a Python or R script containing data cleansing operations. | **(required)** |

#### Writing a valid cleansing script

Your script should follow a few rules to be handled correctly by `inteGraph`:
* The script should read input data from the file specified by the command line argument `--integraph_filepath`;
* The script should write the cleansed data into the directory specified by the command line argument `--integraph_outputdir`;
* The last operation performed by your script should be to print the path to the cleansed data file to standard output.

### [transform.annotate]

This section allows you to associate a semantic annotator (or a sequence of annotators) with a subset of your data describing a specific entity, e.g. a taxonomic entity, an ecological interaction, a trait name or value, etc. The role of semantic annotators is to match the entity with the concept in the target ontology/taxonomy that best capture its semantics, based on its IRI in the source taxonomy/ontology if available, and/or its label.

To annotate an entity, add a new section `[transform.annotate.{entity_name}]` to your `source.cfg` file, with the following properties:

| Property | Description | Values
| --- | --- | --- |
| `target` | A sequence of semantic annotators. | **(required)** <br /> **Valid**: <br />  - a taxonomy: `ncbi`, `gbif`, `ifungorum`, `eol` <br /> - an ontology declared in your `graph.cfg` <br />  - the path to a YAML file containing label-IRI mappings <br /> **Example:** `["ncbi", "sfwo", "mapping.yml"]` |
| `id` | The name of the column containing the IRI of the entity in the source taxonomy/ontology. | **(optional)** |
| `label` | The name of the column containing the label of the entity in the source taxonomy/ontology. | **(optional)** |
| `source` | The name of the source taxonomy/ontology. | **(optional)** <br /> **Valid**: `ncbi`, `gbif`, `ifungorum`, `eol` |
| `with_mapping` | For taxonomic entities, whether to search for matches in different taxonomies. | **(optional)** <br /> **Default**: `false` |

### [transform.triplify]

| Property | Description | Values
| --- | --- | --- |
| `mapping` | The path to the spreadsheet containing mapping rules. <br /> See [[Creating mapping rules for your data\|Creating-mapping-rules-for-your-data]] | **(required)** <br /> **Example:** `mapping.xlsx` |

# An example of `source.cfg`

```
[core]
source_id=funfun

[extract]

[extract.file]
file_path=https://github.com/traitecoevo/fungaltraits/releases/latest/download/funtothefun.csv

[transform]
format=csv
delimiter=","
chunksize=1000

[transform.cleanse]
script="clean.py"

[transform.annotate]

[transform.annotate.taxon]
label=speciesMatched
id=ifungorum_number
source=ifungorum
target=["ncbi"]
with_mapping=true

[transform.annotate.guild]
label=guild_fg
target=["sfwo", "mapping.yml"]
with_mapping=false

[transform.triplify]
mapping=mapping.xlsx
```

This source configuration file defines an `inteGraph` ETL pipeline that consists of the following steps:
1. Fetch the [fun<sup>fun</sup>](https://github.com/traitecoevo/fungaltraits) data file from the project's GitHub repository.
1. Apply the cleansing operations defined in the script `clean.py` to the extracted data.
1. Link taxa, identified by their scientific name (column `speciesMatched`) and Index Fungorum ID (column `ifungorum_number`), to their equivalent in the NCBI Taxonomy Database.
1. Link fungal guild data (colum `guild_fg`) to the corresponding concepts in the [Soil Food Web Ontology](https://github.com/nleguillarme/soil_food_web_ontology). Semantic annotation is done using automatic similarity-based term matching first. The remaining unmatched data are then linked to the concepts in the target ontology using the user-defined mappings provided in the file `mapping.yml`.
1. Transform the annotated data to a RDF knowledge graph using the mapping rules defined in the spreadsheet `mapping.xlsx`.
1. The resulting named RDF graph is loaded to the triplestore specified in the graph configuration file `graph.cfg`.
