The following are the prerequisites for using SolrWatch:

## Solr

You need to have a working Solr installation that you want to monitor and the following URLs should be configured and accessible to the server where SolrWatch runs:

**MBeans/JMX Stats**

URL should be something like: http://localhost:8983/solr/admin/mbeans?stats=true

**System Stats**

URL should be something like: http://localhost:8983/solr/admin/system?stats=true

**Luke Stats**

URL should be something like: http://localhost:8983/solr/admin/luke

If any of these are not available, please configure your Solr for these.

## Python

Python should be installed on the machine where SolrWatch will run. This code was tested with python version 2.7. 

The following python packages are also required:

* Elasticsearch: `pip install elasticsearch`
* Schedule: `pip install schedule`

## Elasticsearch

A working elasticsearch cluster is required and it should be accessible to the machine running SolrWatch as well as to the machine running Grafana

## Grafana

Grafana is required to visualize the metrics. It is not a prerequisite for running SolrWatch. You can install and run it anytime. 