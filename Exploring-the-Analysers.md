Assuming you have a local test Solr instance running, as described in the [[Quick Start]], you can easily explore how the [field analysers](https://cwiki.apache.org/confluence/display/solr/Understanding+Analyzers%2C+Tokenizers%2C+and+Filters) work, as shown on the Solr wiki's 
[Explore the analysers](https://cwiki.apache.org/confluence/display/solr/Running+Your+Analyzer) page.

For example, if you pass text through the 'content' field, you should get something like this:

<http://localhost:8080/#/discovery/analysis?analysis.fieldvalue=To%20be%20is%20to%20do.&analysis.fieldname=content&verbose_output=0>

if you switch into verbose mode, you can see more of the details that are being determined for each token:

<http://localhost:8080/#/discovery/analysis?analysis.fieldvalue=To%20be%20is%20to%20do.&analysis.fieldname=content&verbose_output=1>