# inteGraph

`inteGraph` is a semantic data integration toolbox designed to help ecologists make the most of available biodiversity data, regardless of the initial format and location of these data. `inteGraph` implements a declarative approach to building ETL pipelines that transform your biodiversity datasets into interoperable RDF graphs, minimizing the amount of manual effort and Semantic Web expertise required to integrate distributed (semi-)structured data sources into a biodiversity knowledge graph.

<p align="center">
<img src="https://i.ibb.co/kKJRxPY/high-level.png" width=80% height=80%>
</p>

## User guide

<!-- In this section, we show how to build a trophic knowledge graph from multiple data sources distributed on the web using `inteGraph`. -->

1. Global configuration
   1. [[Create the graph configuration file|Creating-a-graph-configuration-file]]
   1. [[Create Morph-KGC's configuration file|Configuring-Morph‐KGC]]
   1. (Optional) Configure connections to data sources
1. Data source configuration
   1. Create the source configuration file
   1. Create mapping rules
   1. (Optional) Create a script for data cleansing
1. ETL pipeline execution and monitoring

## Similar projects

* [LDIF – Linked Data Integration Framework](http://ldif.wbsg.de/)
* [ontology-data-pipeline](https://github.com/biocodellc/ontology-data-pipeline)



