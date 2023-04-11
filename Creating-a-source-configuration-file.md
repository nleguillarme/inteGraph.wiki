`inteGraph` helps you build a knowledge graph by integrating multiple data sources into a target ontology. Data sources can be (and often are) distributed on several machines, on the local network and/or on the web. To be suitable for automatic processing by `inteGraph`, data must be accessible in a (semi-)structured form, for instance as tabular (e.g. tables in relational databases or in CSV files) or hierarchical data (e.g. data in XML or JSON format).

The current version of `inteGraph` supports the following types of data sources:
* **File-like data sources:** `inteGraph` can download files from remote or local data sources by specifying the local path or URL of the data file. Archive files, including compressed archives, are supported.
* **HTTP data sources:** `inteGraph` can extract data from remote databases exposed through a web-based API by sending HTTP GET requests to the API endpoint. Paginated results are supported, as long as the API is using offset-based pagination (using the `limit` and `offset` query parameters).

# The `source.cfg` file

To integrate a new source to your knowledge graph, create a new directory in your sources directory, and create a file `source.cfg`in this directory. The structure of your project should look like the following:

```
root/
|-- graph.cfg
|-- connections.json
|-- sources.ignore
|
|-- sources/
|   |-- source_1/
|   |   |-- source.cfg
|   |   |-- mapping.xlsx
|   |   
|   |-- source_2/
|   |   |-- source.cfg
|   |   |-- mapping.xlsx
```

