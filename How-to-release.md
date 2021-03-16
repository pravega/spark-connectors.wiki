If you are releasing a version of Pravega Spark Connector, then you must read and follow the instructions, preferably read ahead a few steps to avoid errors. The steps here are based on the experience we are building across releases, so if you see any point that requires changes or more detail, feel free to raise it or modify the document.

# Before you Begin
Before you begin, take a moment to ensure that you have the following:
1. Request an account on [Sonatype](https://central.sonatype.org/) that is associated with pravega.io.
    1. Create your [JIRA account](https://issues.sonatype.org/secure/Signup!default.jspa).
    2. Leave a comment under [OSSRH-30708](https://issues.sonatype.org/browse/OSSRH-30708) to request permission.
       ```
       Example: @Joel Orlina Could you add me to the project release?
       ```

2. Prepare GPG signing key and password 
    a. Following [this link](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key) to generate a new GPG key 
    b. GnuPG 2.1 switched to a new keyring format, for which the keys are stored in the ```pubring.kbx``` file. Since the release requires a ```secring.gpg``` file, you could create one like this:
   ```
   # List the keys
   gpg --list-secret-keys --keyid-format LONG

   # Locate the key id, which is of the form `Dg4D421F...`

   # Create the secring.gpg
   gpg --export-secret-key <Your key-id> ~/.gnupg/secring.gpg
   ```

# Perform the release
## Preparing the branch and release notes
First, please make any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:
- Bug-fix release: This is a minor release version over an existing release branch, there is no need to create a new branch.
- Feature release or non-backward-compatible release: This is a major release based on ```master``` branch. This is a version change to either the first or the middle digit, and it requires a new release branch. The process is the following, assuming for the sake of example that the new release is ```0.3.0```:
```
# Tag the branch cut position with `branch-X.Y`
git checkout master
git tag branch-0.3
git push origin branch-0.3

# Create the release branch `rX.Y`
git checkout -b r0.3
git push origin r0.3
```

Finally raise an issue and corresponding pull request to update the master branch to the next major version, i.e. ```0.4.0-SNAPSHOT```. Note that we are bumping up the middle digit because, in our example, we are releasing ```0.3.0```. If we were releasing say ```1.0.0```, then we would change ```connectorVersion``` to ```1.1.0-SNAPSHOT```.

Now the release branch is ready to go.

Days before the release starts, please gather the information of the highlight features and important fixes in the release and prepare the release notes. See previous releases for an example of how to put together notes.

## Making a release candidate
First identify the branch you'll be working on. It will be named ```rX.Y```, e.g., ```r0.2```. The steps are:

1. Create a new temporary release branch on the basis of ```r0.2```, named as ```rc0.2.1-rc0```.
2. Changing ```connectorVersion``` and ```pravegaVersion``` in ```gradle.properties``` from ```X.Y.Z-SNAPSHOT``` to ```X.Y.Z```. For example, if the current value is connectorVersion=```0.2.1-SNAPSHOT```, then change it to ```connectorVersion=0.2.1```.
3. Push this commit
4. Tag the commit with ```vX.Y.Z-rc0``` and push this tag. For example, ```v0.2.1-rc0```.
5. Drop the artifacts in sonatype in the last release candidate if there is one.
6. Publish the release artifacts in the staging maven repository for verification. (Note: 1. Do not click "Release" in this step! 2. For now, we need to 7. publish the recent three Flink versions(on three branches) and two Scala version connector, so there will be totally six artifacts to publish)
Delete this temporary branch.