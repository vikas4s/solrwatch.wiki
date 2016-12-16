The config file for SolrWatch is located in config/app.conf. The following configuration options are provided.

## Monitoring URLs

Here you can configure Solr monitoring URLs for MBeans, system and luke.

    `"monitoring_urls": {
        "mbeans" : "http://localhost:8983/solr/admin/mbeans?stats=true&wt=json&json.nl=map",
        "admin"  : "http://localhost:8983/solr/admin/system?stats=true&wt=json&json.nl=map",
        "luke"   : "http://localhost:8983/solr/admin/luke?wt=json" 
    }`

## Metrics

Here you can specify the metrics you want to monitor. Currently the following supported:

**Query handlers**

You can specify any query handler that you have used in you Solr setup. For each query handler, SolrWatch will track throughput, response time, error and timeout rate.

    `"query_handlers" : {
            "MoreLikeThis": "org.apache.solr.handler.MoreLikeThisHandler",
            "Update": "/update",
            "SpellChecker": "/spellchecker",
            "MLT": "/mlt",
            "Select": "/select",
            "Search": "org.apache.solr.handler.component.SearchHandler",
            "Spell": "/spell"
        }'

**Update handlers**

You can specify any update handler that you have used in you Solr setup. For each update handler, SolrWatch will track commits, autocommits, error rate, optimizes and transaction logs.

    `"update_handlers" : {
        "UpdateHandler": "updateHandler"
     }`

**Cache handlers**

You can specify any cache handler that you have used in you Solr setup. For each cache handler, SolrWatch will track hits, misses, inserts and size.

    `"caches" : {
            "QueryResultCache": "queryResultCache",
            "FilterCache": "filterCache",
            "FieldValueCache": "fieldValueCache",
            "DocumentCache": "documentCache"
      }`

## Elasticsearch URL

You can specify the elasticsearch host url here.

    `"elasticsearch": {
        "host": "172.16.3.111",
        "port": "9200",
        "index": "solrwatch",
        "type": "swatch"
    }`
