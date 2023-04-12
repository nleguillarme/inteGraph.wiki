# inteGraph

`inteGraph` is a semantic data integration toolbox designed to help ecologists make the most of available biodiversity data, regardless of the initial format and location of these data. `inteGraph` implements a declarative approach to building ETL pipelines that transform your biodiversity datasets into interoperable RDF graphs, minimizing the amount of manual effort and Semantic Web expertise required to integrate distributed (semi-)structured data sources into a biodiversity knowledge graph.

<p align="center">
<img src="https://i.ibb.co/kKJRxPY/high-level.png" width=80% height=80%>
</p>

## User guide

The structure of a typical `inteGraph` project looks like the following:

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

We now detail the steps to create a biodiversity knowledge graph from heterogeneous data sources using `inteGraph`.

1. Global configuration
   1. [[Create the graph configuration file|Creating-a-graph-configuration-file]]
   1. (Optional) [[Configure connections to data sources|Configuring-connections-to-data-sources]]
   1. (Optional) Ignore some sources
1. Data source configuration
   1. [[Add a new data source|Creating-a-source-configuration-file]]
   1. (Optional) Create a script for data cleansing
   1. [[Create mapping rules for the data source|Creating-mapping-rules-for-your-data]]
1. ETL pipeline execution and monitoring

## Similar projects

* [LDIF – Linked Data Integration Framework](http://ldif.wbsg.de/)
* [ontology-data-pipeline](https://github.com/biocodellc/ontology-data-pipeline)



