## Requirements

- Recent Maven (>=3.5? - 3.0 is too old.)
- Oracle JDK 8 (not compatible with later versions AFAICT)
- Internet Access
- GPG keys setup
- Access to the release artefact package 'space', which is `uk.bl.wa.discovery` in this case.

See [OSSRH Guide](https://central.sonatype.org/pages/ossrh-guide.html) for details, including the [documentation on setting up Maven to deploy to OSSRH](https://central.sonatype.org/publish/publish-maven/).



## Steps

1. mvn release:prepare
2. mvn release:perform
3. Log into https://oss.sonatype.org/ and find the release in 'staging repositories'
4. Click 'Close' to finalise it.
5. Click 'Release' to release it.
6. Await replication to https://search.maven.org/search?q=g:uk.bl.wa.discovery