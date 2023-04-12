As a declarative approach to building knowledge graphs from multiple data sources, `inteGraph` provides control over the creation and execution of semantic data integration pipelines using configuration files. The entrypoint of `inteGraph` is the graph configuration file `graph.cfg`.

# The `graph.cfg` file

The graph configuration file can contain the following sections:

## [core]

| Property | Description | Values
| --- | --- | --- |
| `base_iri` | The base IRI of the knowledge graph.<br />It will be used to generate a graph label IRI for each data source. | **(required)** <br /> **Example:** `http://leca.osug.fr/example` |

## [sources]

| Property | Description | Values
| --- | --- | --- |
| `dir` | The path to the directory containing the configuration of the data sources.<br /> It can be absolute or relative to the directory containing `graph.cfg`. | **(required)** <br /> **Default:** `sources` |

## [load]

This section contains configuration properties for connecting to the triplestore. The properties in this section vary depending on the triplestore implementation. The current version of `inteGraph` only supports [GraphDB](https://graphdb.ontotext.com/).

### GraphDB

The properties that need to be specified for loading RDF data into a GraphDB repository are listed below. All properties are **required**.

| Property | Description | Values
| --- | --- | --- |
| `id`         | The identifier of the triplestore implementation. | **Valid:** `graphdb` |
| `conn_type`  | The type of connection. | **Valid:** `http` |
| `host`       | The URL or IP address of the host. | **Valid:** a URL or a IP address <br /> **Example:** `0.0.0.0` |
| `port`       | The port number. | **Example:** `7200` (the default port for GraphDB) |
| `user`       | The user login. <br /> The user should have read/write permissions to the repository. | **Example:** `integraph` |
| `password`   | The user password.   | **Example:** `iNtEgR@pH` |
| `repository` | The identifier of the target repository. | **Example:** `example_repo` |

## [ontologies]

This section is **optional** and declares the ontologies that will be used for semantic annotation. 

Each line in this section is a key-value pair `name=iri` where `name` will be used as the ontology's internal identifier and `iri` is the ontology's IRI or a valid path to the ontology.

**Example:** `sfwo=http://github.com/nleguillarme/soil_food_web_ontology/releases/latest/download/sfwo.owl`

# An example of `graph.cfg`

```
[core]
base_iri=http://leca.osug.fr/example

[sources]
dir=sources

[load]
id=graphdb
conn_type=http
host=0.0.0.0
port=7200
user=integraph
password=iNtEgR@pH
repository=example

[ontologies]
sfwo=http://github.com/nleguillarme/soil_food_web_ontology/releases/latest/download/sfwo.owl
```
