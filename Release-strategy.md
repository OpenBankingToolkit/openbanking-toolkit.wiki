## Release from master base source
1. Download the base source to create the release
    ```
    git checkout master && git pull
    ```
1. Create a release branch
    ```
    git checkout -b ${BRANCH-RELEASE_NAME}
    ```
1. Push the branch to git
    ```
    git push -f origin ${BRANCH_RELEASE_NAME}
    ```
> The previous steps created a branch base source to release

### Prepare the release
Prepare the releases with default values or specific values
http://maven.apache.org/maven-release/maven-release-plugin/examples/prepare-release.html

* Check that there are no uncommitted changes in the sources
* Check that there are no SNAPSHOT dependencies
* Change the version in the POMs from x-SNAPSHOT to a new version (you will be prompted for the versions to use)
* Transform the SCM information in the POM to include the final destination of the tag
* Run the project tests against the modified POMs to confirm everything is in working order
* Commit the modified POMs
* Tag the code in the SCM with a version name (this will be prompted for)
* Bump the version in the POMs to a new value y-SNAPSHOT (these values will also be prompted for)
* Commit the modified POMs

1. Default values
    ```
    mvn -B release:clean release:prepare
    ```

1. Using given values
    ```
    mvn -B -Dtag=my-proj-1.2 release:clean release:prepare \
    -DreleaseVersion=1.2 \
    -DdevelopmentVersion=2.0-SNAPSHOT
    ```

> -Dtag: Tag name </br> -DreleaseVersion: The current release version </br> -DdevelopmentVersion: The next development version iteration

### Publish the release
Now the release is prepare to be publish, the process create a tag on github releases.
To publish the releases from that tag created in the previous steps we need to edit the created tag and publish the release.
* When the the release is published that even (publish) run the github action release to push the artifact to the artifactory configured on the pom file.