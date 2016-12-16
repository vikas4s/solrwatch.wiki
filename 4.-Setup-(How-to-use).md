## SolrWatch Setup

* Install the dependecies/prerequisites from [Requirements](https://github.com/vikas4s/solrwatch/wiki/Requirements)
* Download the SolrWatch zip file
* Extract it to any location (e.g. /usr/local)
* Change the config file (config/app.conf) [Configruation](https://github.com/vikas4s/solrwatch/wiki/Configuration)
* Run SolrWatch from bin directory (e.g. ./solrwatch)

## Grafana Setup

* Install and start Grafana
* Configure Elasticsearch data source with name "SolrWatch" with "solrwatch" as index name and DATETIME as datetime field
* Export default dashboard from share/grafana-templates/grafana-template-generic.json
* Configure the template