Creating a new release in the github project will start the process to publish a new version to sonatype maven repository.

1. Merge/push changes to the `main` branch.
   * A [github action](https://github.com/dump247/jupiter-db/actions/workflows/build.yml) is setup to run the tests when a change is pushed to main.
2. If the automated build process is successful, a new draft release is created in github.
   * The draft release version will increment patch value from the previous release version.
3. Edit the draft release
   * If the change is a bug fix or otherwise backward and forward compatible, use the version number as is (i.e. `1.0.4`).
   * If the change is backward compatible, increment the minor version and set patch to 0 (i.e. `1.1.0`).
   * If the change is breaking, increment the major version and set minor and patch to 0 (i.e. `2.0.0`).
4. Publish the release
   * A [github action](https://github.com/dump247/jupiter-db/actions/workflows/publish-mavencentral.yml) is setup to automatically publish the release to Sonatype maven repository when a release is created.
   * If the automated action fails due to an ephemeral issue (e.g. a timeout), it is safe to run it again.
5. It may take 5 minutes or so for the published release to be visible.