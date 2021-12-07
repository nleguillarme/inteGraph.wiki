## inteGraph configuration
This is the top configuration file that references all the other configuration files. The inteGraph configuration file is a YAML file with the following content:

```yaml
properties : project.properties
sources : sources
loader: loader-config.yml
```

It has the following parameters:

| Field         | Description |
| ------------- | ------------- |
| properties    | The path to a YAML file containing project-specific properties, see below for more details  |
| sources       | A directory containing the data source configurations  |
| loader        | The path to a YAML file containing the data loader configuration |

### Project-specific properties for inteGraph

In the inteGraph configuration file you can specify a properties file to further tweak certain parameters concerning the data integration pipeline. Here is a list of the currently supported properties and their default values: 

| Field                | Description |
| -------------------- | ------------- |
| graph_uri            | The URI of the knowledge graph  |
| provenance_graph_uri | The URI of the graph where the provenance information is stored   |
| ontologies           | A list containing the paths to the ontologies the data will be aligned to |

### Loader configuration

The loader configuration file contains all the parameters required to connect inteGraph to your triplestore. For most triplestores, your loader configuration file will contain the following parameters:

| Field                | Description |
| -------------------- | ------------- |
| db            | The name of your triplestore is used to initialize the appropriate loader  |
| db_host       | IP address of the host    |
| db_port       | The triplestore port number |
| user_name     | A valid user name |
| user_password | The user password |

## Adding a new data source <!-- Data Source Configuration -->

Each data source must have its own folder in the *sources* directory. 
In the data source folder, create a new directory called **config**. In this directory, create the source configuration file **config.yml** with the following parameters:

| Field                | Description   |
| -------------------- | ------------- |
| internal_id          | A unique ID, which will be used internally to identify the integration workflow and keep track of data provenance |
| properties           | The path to a YAML file containing parameters for the data transformation components, see below for more details |
| file_location        | The path to the data source. This may be a local file or the URL of a remote file |
| data_format          | The data format (at the moment, only "csv" is supported) |
| delimiter            | If data format is "csv", the character used as field delimiter |
| data_converter       | (Optional) The path to a python script implementing a data conversion function |
| num_processes        | The number of parallel processes for data integration |
| scheduleInterval     | The interval of time at which the source integration workflow gets triggered |

In the same directory, create a file that you can call **properties.yml**. This file will contain source-specific parameters for the data transformation components. Currently

### Taxonomic mapper parameters

```yaml
taxonomic_mapper_conf :
   prefix_file : mappings/prefix.yml
   columns :
     -
        id_column : consumer_id
        name_column : consumer_name
        uri_column : consumer_uri
        target_taxonomy : NCBI
```

### Ontology-based mapper parameters

```yaml
entity_mapper_conf :
   ontology : stwo
   columns :
     -
        column_name : resource_name
        uri_column : resource_uri
     -
        column_name : interaction_type
        uri_column : interaction_type_uri
```

### Manual mapper parameters

```yaml
manual_mapper_conf :
   mapping_file : mappings/resources.yml
   columns :
     -
        column_name : resource_name
        uri_column : resource_uri
```

### Triplifier parameters

```yaml
triplifier_conf :
   mapping_file : mappings/mapping.yml
```