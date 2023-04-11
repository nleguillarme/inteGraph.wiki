`inteGraph` uses [Morph-KGC](https://morph-kgc.readthedocs.io/en/latest/) to process RML rules and generate RDF graphs from your input data.

According to Morph-KGC's website:
> Morph-KGC is an engine that constructs [RDF](https://www.w3.org/TR/rdf11-concepts/) and [RDF-star](https://w3c.github.io/rdf-star/cg-spec/2021-12-17.html) knowledge graphs from heterogeneous data sources with the [R2RML](https://www.w3.org/TR/r2rml/), [RML](https://rml.io/specs/rml/) and [RML-star](https://kg-construct.github.io/rml-star-spec/) mapping languages. Morph-KGC is built on top of [pandas](https://pandas.pydata.org/) and it leverages mapping partitions to significantly reduce execution times and memory consumption for large data sources.

The process of using rules to transform data into a RDF knowledge graph is called materialization. Morph-KGC uses an [INI file](https://en.wikipedia.org/wiki/INI_file) to configure the materialization process.

# The `config.ini` file

Save the following configuration in a file `config.ini` at the root of your project, or create a new INI file anywhere on your file system and specifies the path to this file in the `[morph]` section of your [[graph configuration file|Creating-a-graph-configuration-file]] `graph.cfg`.

:warning: Do not change the default values !

```
[DEFAULT]
main_dir = ./
mappings_dir = ./

[CONFIGURATION]
output_file = result.nq
output_format = N-QUADS
chunksize = 100000
```