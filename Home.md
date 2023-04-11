# inteGraph

`inteGraph` is a semantic data integration toolbox designed to help ecologists make the most of available biodiversity data, regardless of the initial format and location of these data. `inteGraph` implements a declarative approach to building ETL pipelines that transform your biodiversity datasets into interoperable RDF graphs, minimizing the amount of manual effort and Semantic Web expertise required to integrate distributed (semi-)structured data sources into a biodiversity knowledge graph.

<p align="center">
<img src="https://i.ibb.co/kKJRxPY/high-level.png" width=80% height=80%>
</p>

## User guide

<!-- In this section, we show how to build a trophic knowledge graph from multiple data sources distributed on the web using `inteGraph`. -->

1. Global configuration
   1. [[Create the graph configuration file|Creating-a-graph-configuration-file]]
   1. Create Morph-KGC's configuration file
   1. (Optional) Configure connections to data sources
1. Data source configuration
   1. Create the source configuration file
   1. Create mapping rules
   1. (Optional) Create a script for data cleansing
1. ETL pipeline execution and monitoring

### Create the graph configuration file

As a declarative approach to building knowledge graphs, `inteGraph` provides control over the creation and execution of semantic data integration pipelines using configuration files. The entrypoint of `inteGraph` is the graph configuration file `graph.cfg` which can contain the following sections:

### [core]

| Property | Description | Values
| --- | --- | --- |
| `base_iri` | The base IRI of the knowledge graph.<br />It will be used to generate a graph label IRI for each data source. | **(required)** <br /> **Example:** `http://leca.osug.fr/trophic_graph` |

### [sources]

| Property | Description | Values
| --- | --- | --- |
| `dir` | The path to the directory containing the configuration of the data sources.<br /> It can be absolute or relative to the directory containing `graph.cfg`. | **(required)** <br /> **Default:** `sources` |

### [load]

This section contains configuration properties for connecting to the triplestore. The properties in this section vary depending on the triplestore implementation. The current version of `inteGraph` only supports [GraphDB](https://graphdb.ontotext.com/).

**GraphDB**

The properties that need to be specified for loading RDF data into a GraphDB repository are listed below. All properties are **required**.

| Property | Description | Values
| --- | --- | --- |
| `id`         | The identifier of the triplestore implementation. | **Valid:** `graphdb` |
| `conn_type`  | The type of connection. | **Valid:** `http` |
| `host`       | The URL or IP address of the host. | **Valid:** a URL or a IP address <br /> **Example:** `0.0.0.0` |
| `port`       | The port number. | **Example:** `7200` (the default port for GraphDB) |
| `user`       | The user login. <br /> The user should have read/write permissions to the repository. | **Example:** `airflow` |
| `password`   | The user password.   | **Example:** `airflow` |
| `repository` | The identifier of the target repository. | **Example:** `test_repo` |

### [ontologies]

This section is **optional** and declares the ontologies that will be used for semantic annotation. 

Each line in this section is a key-value pair `name=iri` where `name` will be used as the ontology's internal identifier and `iri` is the ontology's IRI or a valid path to the ontology.

**Example:** `sfwo=http://github.com/nleguillarme/soil_food_web_ontology/releases/latest/download/sfwo.owl`

### [morph]

| Property | Description | Values
| --- | --- | --- |
| `config` | The path to [Morph-KGC](https://github.com/morph-kgc/morph-kgc)'s configuration INI file. | **(required)** <br /> **Default:** `config.ini` |

## Similar projects

* [LDIF – Linked Data Integration Framework](http://ldif.wbsg.de/)
* [ontology-data-pipeline](https://github.com/biocodellc/ontology-data-pipeline)



