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

The `release:prepare` process will run the below steps:

* It will check that there are no uncommitted changes in the sources
* It will check that there are no SNAPSHOT dependencies
* It will change the version in the POMs from x-SNAPSHOT to a new version (you will be prompted for the versions to use)
* It will transform the SCM information in the POM to include the final destination of the tag
* It will run the project tests against the modified POMs to confirm everything is in working order
* It will commit the modified POMs
* It will tag the code in the SCM with a version name (this will be prompted for)
* It will bump the version in the POMs to a new value y-SNAPSHOT (these values will also be prompted for)
* It will commit the modified POMs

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

### Publish the release
Now the release is prepare to be publish, the process create a tag using the artifact version on github releases.

:warning: The images are only a example!

To publish the releases from that tag created in the previous steps we need to edit the created tag and publish the release.
1. **Navigate to your project**
1. **Go to releases**
![Snapshot Release-1](images/release-1.png)
1. **Select the tag to publish the release**
![release-2](images/release-2.png)
1. **Edit the tag**
![release-3](images/release-3.png)
1. **Publish the release**
    - Fill the form with the release information `Release title` (Release x.x.x) and `Release description content`
    - Publish the release
    ![release-4](images/release-4.png)
1. **Check the github action**
    - When we published the release a github action workflow has been triggered
    - We can check this workflow on `actions`
    ![release-5](images/release-5.png)
    ![release-6](images/release-6.png)
> The github action release will push the builded artifact to the repository configured on the pom file and the builded images to the registry.


### Github UI Release result
![Snapshot Release](images/Result.png)

# Release Rollback
When maven runs `release:prepare` creates some backup files:
- `pom.xml.releaseBackup` in each module and in the parent.
- `release.properties` in the parent.

> These files are ignored in .gitignore file and only will exist on your local environment after run the `mvn release:prepare`.

Thanks to these files it's possible to make a rollback.

## Executing the Rollback
1. Run the rollback
```bash
mvn release:rollback
```
After the execution:
 - All changes made in pom files will have been restored.
 - The tag created on local has been deleted.
 - The tag created on github has been set like a draft.
1. Delete the artifacts pushed into remote repository because if you run again the `release:prepare` you will get an error because doesn't have grant to overwrite the existing artifact on the repository.
    - This happens only when the github actions has been executed and the artifacts have been pushed to the repository.
1. Delete the release draft existing in github.
> After the follow the previous steps you are ready to run again the `mvn -B release:clean release:prepare`