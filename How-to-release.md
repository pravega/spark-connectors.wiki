If you are releasing a version of Pravega Spark Connector, then you must read and follow the instructions, preferably read ahead a few steps to avoid errors. The steps here are based on the experience we are building across releases, so if you see any point that requires changes or more detail, feel free to raise it or modify the document.

# Before you Begin
Before you begin, take a moment to ensure that you have the following:
1. Request an account on https://central.sonatype.org/ that is associated with pravega.io. Let Claudio know the steps so that he can also create an account.
    a. Sonatype uses JIRA to manage requests.
        1. Create your [JIRA account](https://issues.sonatype.org/secure/Signup!default.jspa)
        2. Leave a comment under [OSSRH-30708](https://issues.sonatype.org/browse/OSSRH-30708) to request permission
            Example: @Joel Orlina Could you add me to the project release?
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