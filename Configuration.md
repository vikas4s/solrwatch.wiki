The config file for SolrWatch is located in config/app.conf. The following configuration options are provided.

## Monitoring URLs

Here you can configure Solr monitoring URLs for MBeans, system and luke.

## Metrics

Here you can specify the metrics you want to monitor. Currently the following supported:

**Query handlers**

You can specify any query handler that you have used in you Solr setup. For each query handler, SolrWatch will track throughput, response time, error and timeout rate.

**Update handlers**

You can specify any update handler that you have used in you Solr setup. For each update handler, SolrWatch will track commits, autocommits, error rate, optimizes and transaction logs.

**Cache handlers**

You can specify any cache handler that you have used in you Solr setup. For each cache handler, SolrWatch will track hits, misses, inserts and size.

## Elasticsearch URL

You can specify the elasticsearch host url here.


