The core `warc-indexer` package supports a [`java.util.ServiceLoader`](https://docs.oracle.com/javase/9/docs/api/java/util/ServiceLoader.html) plug-in mechanism for plugins and extensions:

- Sub-classes of [AbstractPayloadAnalyser](https://github.com/ukwa/webarchive-discovery/blob/master/warc-indexer/src/main/java/uk/bl/wa/analyser/payload/AbstractPayloadAnalyser.java) can analyze the binary payload.
- Subclasses of [AbstractTextAnalyser](https://github.com/ukwa/webarchive-discovery/blob/master/warc-indexer/src/main/java/uk/bl/wa/analyser/text/AbstractTextAnalyser.java) can analyze the extracted text.

Any declared implementations are executed at runtime if they are on the classpath.  [Here's how the payload analysis works](https://github.com/ukwa/webarchive-discovery/blob/72df09400112de3a9f1c24fbc1be48840c953697/warc-indexer/src/main/java/uk/bl/wa/analyser/WARCPayloadAnalysers.java#L51-L52)

An example is at [this file](https://github.com/ukwa/webarchive-discovery/blob/master/warc-openimaj/src/main/resources/META-INF/services/uk.bl.wa.analyser.payload.AbstractPayloadAnalyser) which declares a [module that does face detection](https://github.com/ukwa/webarchive-discovery/blob/master/warc-openimaj/src/main/java/uk/bl/wa/analyser/payload/FaceDetectionAnalyser.java). You need to add the jar to your run-time classpath, but then it should get picked up.

