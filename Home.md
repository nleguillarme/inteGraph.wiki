# inteGraph

inteGraph is a semantic data integration pipeline designed to help ecologists make the most of available biodiversity data, regardless of the initial format and location of these data. inteGraph receives data from multiple heterogeneous sources, converts these data into named RDF graphs and loads them into a triplestore to form an biodiversity knowledge graph.

inteGraph relies on generic Python components that are instantiated and assembled into dataset-specific workflows using a set of configuration files and RML mapping rules. Workflows are scheduled and monitored using Apache Airflow for flexibility, scalability and reliability.

## Projects using inteGraph

* inteGraph is used to create a trophic knowledge graph in the [GRATIN](https://github.com/nleguillarme/gratin) project.

## Quick Start

1. Install Docker and Docker Compose
1. Clone the project: `git clone https://github.com/nleguillarme/inteGraph.git`
1. Start inteGraph. In the inteGraph folder: `make up`

## User guide

* About inteGraph
* inteGraph components
* [Setting up your project](Setting-up-your-projet)
* Monitoring your pipeline using Apache Airflow

## Similar projects

* [LDIF – Linked Data Integration Framework](http://ldif.wbsg.de/)
* [ontology-data-pipeline](https://github.com/biocodellc/ontology-data-pipeline)



