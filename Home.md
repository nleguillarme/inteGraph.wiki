# inteGraph

`inteGraph` is a semantic data integration toolbox designed to help ecologists make the most of available biodiversity data, regardless of the initial format and location of these data. `inteGraph` implements a declarative approach to building ETL pipelines that transform your biodiversity datasets into interoperable RDF graphs, minimizing the amount of manual effort and Semantic Web expertise required to integrate distributed (semi-)structured data sources into a biodiversity knowledge graph.

<p align="center">
<img src="https://i.ibb.co/kKJRxPY/high-level.png" width=80% height=80%>
</p>

## User guide

In this section, we show how to build a trophic knowledge graph from multiple data sources distributed on the web using `inteGraph`.

### Create the graph configuration file

As a declarative approach to building knowledge graphs, `inteGraph` provides control over the creation and execution of semantic data integration pipelines using configuration files. The entrypoint of `inteGraph` is the graph configuration file `graph.cfg` which can contain the following sections:

### [core]

| Property | Description | Values
| --- | --- | --- |
| `base_iri` | The base IRI of the knowledge graph.<br />It will be used to generate a graph label IRI for each data source. | **(required)** |

### [sources]

| Property | Description | Values
| --- | --- | --- |
| `dir` | The path to the directory containing the configuration of the data sources.<br /> It can be absolute or relative to the directory containing `graph.cfg`. | **(required)** |

### [load]

This section contains configuration properties for connecting to the triplestore.. The properties in this section vary depending on the triplestore implementation. The current version of `inteGraph` only supports [GraphDB](https://graphdb.ontotext.com/).

**GraphDB**

The properties to be specified for loading RDF data to a GraphDB repository are listed below. All of the properties are required.

| Property | Description | Values
| --- | --- | --- |
| `id`         | The identifier of the triplestore implementation. | **Values:** `graphdb` |
| `conn_type`  | The type of connection. | **Values:** `http` |
| `host`       | The URL or IP of the host. | |
| `port`       | The port number. | |
| `user`       | The user login. The user should have read/write permissions to the repository. | |
| `password`   | The user password.   | |
| `repository` | The identifier of the target repository. | |

### [ontologies]

### [morph]



## Similar projects

* [LDIF – Linked Data Integration Framework](http://ldif.wbsg.de/)
* [ontology-data-pipeline](https://github.com/biocodellc/ontology-data-pipeline)



