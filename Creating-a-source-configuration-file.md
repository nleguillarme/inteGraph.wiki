`inteGraph` helps you build a knowledge graph by integrating multiple data sources into a target ontology. Data sources can be (and often are) distributed on several machines, on the local network and/or on the web. To be suitable for automatic processing by `inteGraph`, data must be accessible in a (semi-)structured form, for instance as tabular (e.g. tables in relational databases or in CSV files) or hierarchical data (e.g. data in XML or JSON format).

To add a new data source to your `inteGraph` project, create a new directory in your `sources` directory, and create a file `source.cfg` in this directory.

# The `source.cfg` file

The source configuration file can contain the following sections:

## [core]

| Property | Description | Values
| --- | --- | --- |
| `source_id` | The identifier of the data source. | **(required)** <br /> **Example:** `my_data_source` |

## [extract]

The properties in the `[extract]` section vary depending on the data source type. Currently, `inteGraph` supports the two types of data sources:
* **File-like data sources:** `inteGraph` can download files from remote or local data sources by specifying the local path or URL of the data file. Archive files, including compressed archives, are supported.
* **REST-like data sources:** `inteGraph` can extract data from remote databases exposed through a web-based API by sending HTTP GET requests to the API endpoint. Paginated results are supported, as long as the API is using offset-based pagination (using the `limit` and `offset` query parameters).

### [extract.file]

| Property | Description | Values
| --- | --- | --- |
| `file_path` | The local path or URL of the data file. | **(required)** |

### [extract.api]

| Property | Description | Values
| --- | --- | --- |
| `conn_id` | The connection identifier.<br /> See [[Configuring connections to data sources\|Configuring-connections-to-data sources]]. | **(required)** |
| `endpoint` | The endpoint to be called. | **(required)** |
| `query` | The query. | **(required)** |
| `limit` | The maximum number of results per page in case of paginated results. | **(optional)** |

## [transform]

The properties in the `[transform]` section vary depending on the data format. Currently, `inteGraph` only supports [delimiter-separated formats](https://en.wikipedia.org/wiki/Delimiter-separated_values).

### [transform.cleanse]

This section is **optional**. You can specify the path to an external script (Python or R script) containing dataset-specific data cleansing operations.

| Property | Description | Values
| --- | --- | --- |
| `script` | The path to a Python or R script containing data cleansing operations. | **(required)** |

#### Writing a valid cleansing script

Your script should follow a few rules to be handled correctly by `inteGraph`:
* The script should read input data from the file specified by the command line argument `--integraph_filepath`;
* The script should write the cleansed data into the directory specified by the command line argument `--integraph_outputdir`;
* The script should print the path to the cleansed data file on the standard output.

### [transform.annotate]

### [transform.triplify]
