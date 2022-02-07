Each release should be executed by a Release Manager, who is selected/proposed by the steering committee. This document describes the process that the Release Manager follows to perform a release. Any changes to this process should be discussed and adopted on the dev@ mailing list.

If you are releasing a version of Pravega, then you must read and follow the instructions, preferably read ahead a few steps to avoid errors.

# Overview

The release process consists of several steps:
![release process](https://cwiki.apache.org/confluence/download/attachments/73631092/release-guide-1.png?version=1&modificationDate=1501073770000&api=v2)

Here is the detailed operations that a release manager should follow:
![details steps](https://lists.cncf.io/g/cncf-pravega-dev/attachment/1/0/Brian%20proposal_Major%20release%20flow.jpg)

# Before you Begin
Before you begin, take a moment to ensure that you have the following:

1. A set of GPG signing key and password, which will be used for signing the artifacts. Follow these [Github instructions](https://help.github.com/en/articles/generating-a-new-gpg-key) for generating and configuring one.

GnuPG 2.1 switched to a new keyring format, for which the keys are stored in the `pubring.kbx` file. Since the release requires a `secring.gpg` file, you could create one like this:

```
# List the keys
gpg --list-secret-keys --keyid-format LONG

# Locate the key id, which is of the form `Dg4D421F...`

# Create the secring.gpg
gpg --export-secret-key <Your key-id> > ~/.gnupg/secring.gpg
```
2. Dockerhub username/password with access to the Pravega repository

For setting up docker see: https://docs.docker.com/engine/install/ubuntu/

For configuring to run as a non-root user see: https://docs.docker.com/engine/install/linux-postinstall/, https://docs.docker.com/engine/security/rootless/

3. Sonatype username/password with access to the `io.pravega` group. See this [guide](http://central.sonatype.org/pages/ossrh-guide.html) for how to create an account.

# Announcing the release

When starting the release process, create a new release specific channel on pravega.io slack with name like pravega-release-090 and keep posting the progress on the release on this channel from time to time. You can also ask external contributors to validate the release using this channel.

# Perform the release

In general, the procedure can be demonstrated into this flow chart below.
![Flow chart](https://s3-us-west-1.amazonaws.com/groupsioattachments/96420/87436993/1/0?AWSAccessKeyId=AKIAJECNKOVMCCU3ATNQ&Expires=1643181573&Signature=UEBKck%2BzW2PhI3Uwb2ykUw0BYfc%3D&response-content-disposition=inline%3B+filename%3D%22Brian%2520proposal_Major%2520release%2520flow.jpg%22)

## Preparing the branch and release notes

First, please make any necessary changes to the branch you will be working on as part of releasing. There are two possible situations:

* Bug-fix release: This is a minor release version over an existing release branch, there is no need to create a new branch.
* Feature release or non-backward-compatible release: This is a major release based on `master` branch. This is a version change to either the first or the middle digit, and it requires a new release branch. The process is the following, assuming for the sake of example that the new release is `0.3.0`:

```
# Tag the branch cut position with `branch-X.Y`
git checkout master
git tag branch-0.3
git push origin branch-0.3

# Create the release branch `rX.Y`
git checkout -b r0.3
git push origin r0.3
```

Finally raise an issue and corresponding pull request to update the master branch to the next major version, i.e. `0.4.0-SNAPSHOT`. Note that we are bumping up the middle digit because, in our example, we are releasing `0.3.0`. If we were releasing say `1.0.0`, then we would change `pravegaVersion` to `1.1.0-SNAPSHOT`.

Now the release branch is ready to go.

Days before the release starts, please gather the information of the highlight features and important fixes in the release and prepare the release notes. See previous releases for an example of how to put together notes.

## Making a release candidate
First identify the branch you'll be working on. It will be named `rX.Y`, e.g., `r0.2`. The steps are:

1. Create a new temporary release branch on the basis of `r0.2`, named as `rc0.2.1-rc0`.
2. Change the `pravegaVersion` in `gradle.properties` from `X.Y.Z-SNAPSHOT` to `X.Y.Z`. For example, if the current value is `pravegaVersion=0.2.1-SNAPSHOT`, then change it to `pravegaVersion=0.2.1`.
3. Push this commit
4. Tag the commit with `vX.Y.Z-rc0` and push this tag. For example, `v0.2.1-rc0`.
5. Drop the artifacts in sonatype in the last release candidate if there is one.
6. Publish the release artifacts in the staging maven repository for verification. (*Note*: 1. Do not click "Release" in this step!)
7. Delete this temporary branch.

### Publishing to sonatype maven repository
For step 5, please run the following steps:
* Build with the following command:
```
./gradlew clean assemble publish -PdoSigning=true -Psigning.password=<signing-password> -PpublishUrl=mavenCentral -PpublishUsername=<sonatype-username> -PpublishPassword=<sonatype-password>
```
* Login to Nexus Repository Manager using sonatype credentials with write access to io.pravega group.
* Under Build Promotion -> Staging Repositories, locate the staging repository that was created for the latest publish (format iopravega-XXXX, for example iopravega-1004)
* Select the repository and select the Close button in the top menu bar. This will perform validations to ensure that the contents meets the maven requirements (contains signatures, javadocs, sources, etc). This operation takes a short time to complete, press the Refresh button in the top menu bar occasionally until the operation completes.
* Once the operation completes, locate the URL field in the Summary tab of the newly closed repository (it will be something like https://oss.sonatype.org/content/repositories/iopravega-XXXX where XXXX is the number of the staging repository). This should be tested to ensure that all artifacts are present and functions as expected.

## Verifying and voting the release candidate
The community including the release manager will be responsible for verifying the release candidate. There are a few things to check including

- All the unit and integration tests pass
- Checksums of the artifacts and source code are correct
- Verify that it can locate, build and run with the staging artifacts. For example, use the [Pravega samples](https://github.com/pravega/pravega-samples) and checkout `dev` branch to verify.

It is possible that a release candidate is problematic and we need to do a new release candidate. In this case, we need to repeat the steps above as many times as needed.

Once the community passes the vote, the formal release can go on.

## Formal release

### Step 1: Tagging
```
# Checkout to the latest successful-voted tag
git checkout v0.3.0-rc2
# Tag this commit as `v0.3.0` and push
git tag v0.3.0
git push origin v0.3.0
```

### Step 2: Create a release on GitHub

On the GitHub repository page, go to "Releases" and create a new draft. On the draft, fill out the tag field and select the appropriate branch, and then:

#### Prepare the distribution artifacts

Run the following commands to build the distribution artifacts

```
git checkout r0.3
./gradlew clean distribution
```

The files resulting from the build will be under `build/distributions`. For each one of the `.jar` files in that directory, generate checksums (currently `md5`, `sha1`, and `sha256`). It is easy to do it with a simple bash script along the lines of:

```
#!/bin/bash

for file in ./*.tgz ; do md5sum $file > $file.md5 ; done
for file in ./*.tgz ; do shasum -a 1 $file > $file.sha1 ; done
for file in ./*.tgz ; do shasum -a 256 $file > $file.sha256 ; done
for file in ./*.tgz ; do gpg --armor --output $file.asc --detach-sig $file ; done
for file in ./*.zip ; do md5sum $file > $file.md5 ; done
for file in ./*.zip ; do shasum -a 1 $file > $file.sha1 ; done
for file in ./*.zip ; do shasum -a 256 $file > $file.sha256 ; done
for file in ./*.zip ; do gpg --armor --output $file.asc --detach-sig $file ; done
```
#### Upload the files to the pre-release draft
In the draft on GitHub, upload all the jar files and source code package (and its checksums).

#### Release notes
Create a release notes text file containing the following:
1. The prepared introductory text, highlighting the important changes going in the release.
2. A full list of commits that you can get with the following command:
```
   > git log <commit-id-of-last-release>..<current-commit-id>
```

* `<commit-id-of-last-release>` depends on the kind of release you are doing. If it is bug-fix release, then we can use the tag of the last branch release. For new branches, we have been adding `branch-X.Y` tags at the branch point for convenience. 
* `<current-commit-id>` is the commit point of the release candidate you are working on.

Finally, click the "Publish release" button to publish git github release.

### Step 3: Releasing the artifact to maven central

If release candidate phase is ommitted, please refer to [the above section](#publishing-to-sonatype-maven-repository) to publish the artifact first. Choose the latest release candidate in sonatype and click on the "Release" button in the top menu bar to release the artifact. Wait until it shows up in Maven Central, it takes some [time](http://central.sonatype.org/pages/ossrh-guide.html#SonatypeOSSMavenRepositoryUsageGuide-9.ActivateCentralSync).

### Step 4: Pushing the images to Docker Hub
For this step, you need a Docker Hub account. If your account is not associated to Pravega, then please get in touch with some committer who can grant you access.

Once you are ready, run the following steps:

- `docker login` (using a dockerhub account with write access)
- `./gradlew clean docker dockerPush` (this pushes the specific version tags)
- `docker push pravega/pravega:latest & docker push pravega/bookkeeper:latest` (this updates the latest tags, if desired)
Note: You might need to use `sudo` to run the last two commands.

# After the release
Once the release is done, create an issue and corresponding pull request to change the `pravegaVersion` in `gradle.properties` to `X.Y.(Z+1)-SNAPSHOT` for the release branch.