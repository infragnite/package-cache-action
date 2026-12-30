# package-cache-action

Sends a GitHub Actions job's downloads through the Infragnite package cache
(`https://maven.infragnite.dev`). The cache keeps every file it fetched from Maven Central, the
Gradle Plugin Portal, Gradle distributions and GitHub releases, and keeps serving them when an
upstream rate-limits or is down.

The action swaps the job's GitHub OIDC token for a cache token (valid 6 hours). Only repositories
on the cache's trust list get one; for any other the action fails.

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: actions/checkout@v4
  - uses: infragnite/package-cache-action@<commit sha>   # pin by full commit SHA
    # with:
    #   maven: 'true'   # also Maven (after setup-java, which rewrites ~/.m2/settings.xml)
  - run: ./gradlew build
```

Inputs:
- `url`: the cache, default `https://maven.infragnite.dev`.
- `gradle` (default `true`): installs an init script that sends Maven Central and Plugin Portal
  repositories to the cache, and puts the token in the Gradle user home's `gradle.properties`
  (`systemProp.gradle.wrapperUser`/`wrapperPassword`) for a wrapper whose `distributionUrl` is on
  the cache, such as `https\://maven.infragnite.dev/gradle-dist/gradle-8.14.3-bin.zip`. Set
  `GRADLE_USER_HOME` before this step if the build uses another home.
- `maven` (default `false`): adds the cache as Central's mirror, and its server, to
  `~/.m2/settings.xml` and keeps the rest of the file. Run it after `actions/setup-java`, which
  rewrites that file. It fails if another mirror already covers Central.
- `publish` (default `false`): also gets a token that may publish our own artifacts, output
  `publish-token` (valid 1 hour). See below.

Outputs `token`, and sets `PACKAGE_CACHE_URL` and `PACKAGE_CACHE_TOKEN` for other downloads:
`curl -u ci:$PACKAGE_CACHE_TOKEN $PACKAGE_CACHE_URL/gradle-dist/gradle-8.10.2-bin.zip`, or
`$PACKAGE_CACHE_URL/github/<owner>/<repo>/releases/download/<tag>/<file>`.

## Publishing

The cache also hosts our own artifacts: Maven ones under `/hosted/maven`, other files under
`/hosted/files`. A repository publishes when the cache's trust list gives it `publish` for the ref
the job runs on. The publish token is only an output, so pass it to the one step that publishes:

```yaml
  - id: cache
    uses: infragnite/package-cache-action@<commit sha>
    with:
      publish: 'true'
  - run: curl -f -u "ci:$PACKAGE_PUBLISH_TOKEN" -T my-tool "$PACKAGE_CACHE_URL/hosted/files/<owner>/my-tool/1.0/my-tool"
    env:
      PACKAGE_PUBLISH_TOKEN: ${{ steps.cache.outputs.publish-token }}
```

Gradle and Maven publish to the repository URL `https://maven.infragnite.dev/hosted/maven`, user
`ci`, with the same token as password. A published file is never replaced: a second upload gets 409.
