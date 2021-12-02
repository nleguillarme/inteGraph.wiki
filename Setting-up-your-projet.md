## Scheduler configuration

The scheduler configuration is the top configuration file that references all the other configuration files. The scheduler configuration file is a YAML file with the following content:

```yaml
properties : gratin.properties
sources : sources
loader: loader-config.yml
```

It has the following parameters:

* properties - the path to a YAML file for configuring scheduler properties, see below for more details
* sources - a directory containing the data source configurations
* loader - the path to a YAML file for configuring the data loader

## Loader configuration

## Graph properties

## Adding a new source <!-- Data Source Configuration -->