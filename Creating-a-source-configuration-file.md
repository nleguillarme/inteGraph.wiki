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

### [extract.api]

## [transform]

### [transform.cleanse]

### [transform.annotate]

### [transform.triplify]
