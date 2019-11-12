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
Create a release using the [Releases](https://github.com/pravega/pravega-keycloak/releases) page.
Use a title of "Version x.y.z", and write useful release notes.


## Update Build Version on Master Branch
Update `buildVersion` in `gradle.properties` with the next minor version number and with a `-SNAPSHOT` suffix.

