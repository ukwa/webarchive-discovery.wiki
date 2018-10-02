Core Components
---------------

 * [digipres-tika](https://github.com/ukwa/webarchive-discovery/tree/master/digipres-tika) extensions to [Apache Tika](http://tika.apache.org/) for web archives and digital preservation purposes.
 * [warc-indexer](warc-indexer): The core information extraction code is here, along with the Solr schema.
 * [warc-solr-test-server](warc-solr-test-server): A [war overlay](http://maven.apache.org/plugins/maven-war-plugin/overlays.html) that can be used to fire up a test Solr server using the schema held in warc-indexer/src/main/solr. See [[Quick Start]] for details.

Hadoop Support
--------------
 * [warc-hadoop-recordreaders](warc-hadoop-recordreaders): The generic code that parses ARC and WARC files for map-reduce jobs.
 * [warc-hadoop-indexer](warc-hadoop-indexer): The map-reduce version of warc-indexer, combining the record readers and the indexer to run large scale indexing jobs.

User Interface
--------------

The indexing tools do not come with a UI, but a number of different [[Front ends]] exist.
