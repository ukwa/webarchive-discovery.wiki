## Pre-requisites

### Java - we use latest Oracle Java 7 JDK

​http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

We use Jetty which comes with Solr. In the past we've used Apache Tomcat, mainly because many of our other services (wayback service, access service) use Tomcat. However, Tomcat provides another service layer which means another layer of potential problem cause. As Jetty comes with Solr and is pre-configured, it's easier to just use Jetty. Plus, if anything, in our experience it's a bit quicker than Tomcat.

### Maven

Required to build the webarchive-discovery war-indexer code - not necessary for Solr.

### Individual CPU core and disk per shard

For us, the large size of our dataset means that I/O speed is a major performance factor. Dedicating a CPU core and a hard disk per shard is a simple way to get an optimal setup.

### Memory is the critical issue

The amount of RAM available per Solr shard and available for the Operating System is critical. We generally choose 5GB Xmx (and Xms) with 24 shards = 120GB RAM. Even at 256GB RAM our servers run with ~0GB free (because the OS uses up the rest for disk I/O cache.)

Also, as recently commented upon on the Solr mailing list (details at http://lucene.apache.org/solr/resources.html#community), on *nix systems it is best not to employ Transparent Huge Pages (THP). Information about how to disable Huge Pages can be found at http://oracle-base.com/articles/linux/configuring-huge-pages-for-oracle-on-linux-64.php. It should also be noted that some services, including `tuned` and `ktune` enable Huge Pages so care must be taken to not enable THP after disabling it via the boot configuration.