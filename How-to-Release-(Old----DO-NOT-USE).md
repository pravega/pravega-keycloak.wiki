Here's instructions on how to release the `pravega-keycloak` library.

_Note: the library is versioned with [semver](https://semver.org/) semantics._

## Update Pravega Dependendency
Update `pravegaVersion in `gradle.properties` to use the latest release version of Pravega.  Leave `buildVersion` as-is.

## Prepare Release Branch
For MAJOR and MINOR releases, create a release branch with name `release-X.Y`.   For PATCH releases, use the existing release branch.

## Update Build Version on Release Branch
Update `buildVersion` in `gradle.properties` with a release version for this library.

## Publish To JCenter
[Travis](https://travis-ci.com/pravega/pravega-keycloak) automatically publishes the library to [JCenter](https://bintray.com/bintray/jcenter).   Whether to publish to the [snapshot](https://oss.jfrog.org/artifactory/oss-snapshot-local/io/pravega/pravega-keycloak-client/) vs [release](https://oss.jfrog.org/artifactory/oss-release-local/io/pravega/pravega-keycloak-client/) repository is determined by the `buildVersion`.   Snapshot builds have a version number with a `-SNAPSHOT` suffix.

## Publish Release Notes to Github

After your pull request with Gradle changes is merged, tag the release using the sample series of steps shown below:
```bash
$ git clone https://github.com/pravega/pravega-keycloak.git
$ cd pravega-keycloak
$ git checkout release-0.6
$ git tag v0.6.1
$ git push origin v0.6.1
```

Then, Create a release using the [Releases](https://github.com/pravega/pravega-keycloak/releases) page. Use the title of "Version x.y.z", and write useful release notes.



## Update Build Version on Master Branch
Update `buildVersion` in `gradle.properties` with the next minor version number and with a `-SNAPSHOT` suffix.

