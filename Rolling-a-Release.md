## Requirements

- Recent Maven (>=3.5? - 3.0 is too old.)
- Oracle JDK 8 (not compatible with later versions AFAICT)
- Internet Access
- GPG keys setup
- Access to the release artefact package 'space'

See [OSSRH Guide](https://central.sonatype.org/pages/ossrh-guide.html) for details.

## Steps

1. mvn release:prepare
2. mvn release:perform
3. Log into https://oss.sonatype.org/ and find the release in 'staging repositories'
4. Click 'Close' to finalise it.
5. Click 'Release' to release it.
6. Await replication to https://search.maven.org/search?q=g:uk.bl.wa.discovery