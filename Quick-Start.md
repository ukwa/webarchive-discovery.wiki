First, checkout this repository, change into the root folder, and:

    $ mvn install

Then, in a spare terminal:

    $ cd warc-solr-test-server
    $ mvn jetty:run-exploded

This will fire up a suitable Solr instance, with a UI at [http://localhost:8080/#/discovery](http://localhost:8080/#/discovery). For configuring a front-end client, the Solr endpoint is http://localhost:8080/discovery/select, e.g. [this query should return all results in JSON format](http://localhost:8080/discovery/select?q=*%3A*&wt=json&indent=true).

In the original terminal:

    $ cd warc-indexer
    $ java -jar target/warc-indexer-*-jar-with-dependencies.jar -s http://localhost:8080/discovery/ src/test/resources/wikipedia-mona-lisa/flashfrozen-jwat-recompressed.warc.gz

Which will populate the Solr index with a few resources from a snapshot of the English Wikipedia page about the Mona Lisa.
