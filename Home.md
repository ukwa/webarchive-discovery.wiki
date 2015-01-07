The primary goal of this project to provide full-text search for our web archives. To achieve this, the warc-indexer component is used to parse the (W)ARC files and, for each resource, it posts a record into one or more Apache Solr servers. We then use client facing tools that allow researchers to query the Solr index and explore the collections.

* [[Quick Start]]
* [[Overview]]
* [Overview](#overview)
* [[Roadmap]]
* [[Features]]
* [[Structure]]
* [[Configuration]]
* [[Front-ends]]
* [[Similar Systems]]
* [IIPC Solr Workshop (Jan 2014)](#iipc-solr-training-workshop-jan-2014)

Overview
--------
The simplest way to use webarchive-discovery as as a command-line tool, as described in the [[Quick Start]].

[WARC & ARC files] -> [indexer] -> [Solr cluster] -> [front-end UI]

Currently, our experimental front-end is based on [Drupal Sarnia](https://drupal.org/project/sarnia), but we are starting to build our own, called [shine](https://github.com/ukwa/shine), that is more suited to the needs of our users.

For moderate collections, the stand-alone warc-indexer tool can be used to populate a suitable Solr server. However, we need to index very large collections (tens of TB of compressed ARCs/WARCs, containing billions of resources), and so much of the rest of the codebase is concerned with running the indexer at scale. We use the ‘warc-hadoop-recordreaders’ to process (W)ARC records in a Hadoop Map-Reduce job that posts the content to the Solr servers.

[WARC & ARC files on HDFS] -> [map-reduce indexer] -> [Solr cluster] -> [front-end UI]

While search is the primary goal, the fact that we are going through and parsing every byte means that this is a good time to perform any other analysis or processing of interest. Therefore, we have been exploring a range of additional content properties to be exposed via the Solr index. These include format analysis (Apache Tika and DROID), some experimental preservation risk scanning, link extraction, metadata extraction, and so on (see [[Features]] for more details).

IIPC Solr Training Workshop (Jan 2014)
-----------------------------------
The schedule for this event is [here](https://docs.google.com/document/d/1f6ei9-am8z_bNLwKSCyhk99WjBUTJP7Kiy4L3hBku6E).

### Workshop Activities ###

* [[Getting started with webarchive-discovery (Quick Start)|Quick Start]]
    * Setting up a test server
    * Indexing your ARCs or WARCs
    * Browsing the results, basic queries, the schema browser, etc.
* Using the Solr administration UI:
    * [Explore the analysers](https://cwiki.apache.org/confluence/display/solr/Running+Your+Analyzer)
* [[Installing SolrCloud]] (towards a production environment)
* Benchmarking and performance analysis

