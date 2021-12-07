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

## Loader configuration

The loader configuration file contains all the parameters required to connect inteGraph to your triplestore. For most triplestores, your loader configuration file will contain the following parameters:

| Field                | Description |
| -------------------- | ------------- |
| db            | The name of your triplestore is used to initialize the appropriate loader  |
| db_host       | IP address of the host    |
| db_port       | The triplestore port number |
| user_name     | A valid user name |
| user_password | The user password |

## Graph properties

## Adding a new source <!-- Data Source Configuration -->