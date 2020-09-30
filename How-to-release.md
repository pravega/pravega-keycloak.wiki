Here are the instructions on how to release the pravega-keycloak-client library.

To perform a release, you will need the following:

1. A set of GPG signing key and password, which will be used for signing the artifacts. Follow the instructions in https://help.github.com/en/articles/generating-a-new-gpg-key for generating and configuring one. 
2. Sonatype username/password with access to publish artifacts to the `io.pravega` group. 

# Preparing the branch

Preparing the branch consists of making any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

* Bug-fix release: This is a minor release version over an existing release branch
* Feature release or non-backward-compatible release: This is a change to either the first or the middle digit, and it requires a new release branch.

## Bug-fix release

If this is a bug-fix release, then there is no need to create a new branch. First, identify the branch you'll be working on. It will be named `rX.Y`, e.g., `r0.8`. The preparation consists of:

1. Changing `buildVersion` in `gradle.properties` from `X.Y.Z-SNAPSHOT` to `X.Y.Z`. For example, if the current value is `buildVersion=0.8.0-SNAPSHOT`, then change it to `buildVersion=0.8.0`. 
2. Raise a PR with the change and get it merged. [Here's](https://github.com/pravega/pravega-keycloak/pull/26) an example PR. 
3. Tag the commit with `vX.Y.Z-rc0`. For example, `v0.8.0-rc0`.

A couple of observations about step 3:

1. There are two ways to tag:

    *  *Via the command line*:
    ```
       > git checkout rX.Y
       > git tag vX.Y.Z-rc0
       > git push upstream vX.Y.Z-rc0
    ```
    Make sure you have your `upstream` remote set up correctly
    
    *  *Via GitHub releases*: when creating a release candidate, GitHub automatically creates the tag for you in the case one does not exist yet. We will take more about release candidates in a minute.

2. It is possible that a release candidate is problematic and we need to do a new release candidate. In this case, we need to repeat this tagging step as many times as needed. Note that when creating a new release candidate tag, we do not need to update the Pravega  Keycloak Client version.

## Major release

A major release changes either the middle or the most significant digit. In this case, you do need to create a new branch. The process is the following, assuming for the sake of example that the new release is `0.8.0`:

```
  > git checkout master
  > git tag branch-0.8
  > git push upstream branch-0.8
  > git checkout -b r0.8
  > git push upstream r0.8
```

Once the steps above are done, we need to make version changes to both `master` and the release branch (say, `r0.8` branch):

*  In `master`, create an issue and corresponding pull request to do the following (See [example PR for 0.8.0 release](https://github.com/pravega/pravega-keycloak/pull/28)): 
   * Modify the `pravegaVersion` in `gradle.properties` to the latest release version (say, `0.8.0`). 
   * Bump up the `buildVersion` in the same file (say, `0.9.0-SNAPSHOT`). 

* For the release branch (`r0.8`), create an issue and corresponding pull request to do the following (See [example PR for 0.8.0 release](https://github.com/pravega/pravega-keycloak/pull/26)): 
   * Update the `pravegaVersion` in `gradle.properties` to the latest version (say, `0.8.0`). 
   * Remove snapshot from `buildVersion` in the same file to the target version (say, from `buildVersion=0.8.0-SNAPSHOT` to `buildVersion=0.8.0`)

Once the last change is merged, we need to tag the commit point in the same way we described for a bug-fix release. See the instructions in the previous section.

