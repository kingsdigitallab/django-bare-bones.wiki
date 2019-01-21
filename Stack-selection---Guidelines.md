# Search Engine

If you need faceted search in your project, it is currently recommended to use **Solr** instead of **ElasticSearch** for the indexing (because django-haystack doesn't support ES-5+) and use **Postgresql** instead of ElasticSearch for wagtail searches (so you don't end up with both Solr & ES on the VMs). (GN, Jan 2019)
