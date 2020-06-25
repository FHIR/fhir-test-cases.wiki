The [fhir-test-cases](https://github.com/FHIR/fhir-test-cases) library relies on [Azure Pipelines](https://dev.azure.com/fhir-pipelines/fhir-test-cases) for both SNAPSHOT and release deployments. These are entirely automated, and all publishing should be done by the pipelines, not manually. 

Built binaries are hosted on [OSSRH](https://oss.sonatype.org/).

### Publishing Locally:
As with most maven projects, running `mvn install` from the root directory will install the built SNAPSHOT version in your local `~/.m2/repository` directory. This will allow you to test your changes locally before pushing to the remote repo.

### How SNAPSHOT Builds are Generated:
All successful merges and pushes to [master](https://github.com/FHIR/fhir-test-cases) branch result in a SNAPSHOT build being published to [OSSRH](https://oss.sonatype.org/). SNAPSHOT version is determined by the artifact `version` specified in the base directory `pom.xml` file.

```xml
    <groupId>org.hl7.fhir.testcases</groupId>
    <artifactId>fhir-test-cases</artifactId>
    <version>1.1.15-SNAPSHOT</version>
    <packaging>jar</packaging>
```

### Publishing Release Builds:
All successful merges to the [release](https://github.com/FHIR/fhir-test-cases/tree/release) branch result in a release build being published to [OSSRH](https://oss.sonatype.org/). The release version is derived from the current `version` in the base directory `pom.xml` file. This value will then be incremented by the deployment pipeline. For example, if the a release is published with the following `pom.xml`:

```xml
    <groupId>org.hl7.fhir.testcases</groupId>
    <artifactId>fhir-test-cases</artifactId>
    <version>1.1.15-SNAPSHOT</version>
    <packaging>jar</packaging>
```

The deployment pipeline will release version `1.1.15` to maven, as a non-SNAPSHOT release, then increment the version number to `1.1.16-SNAPSHOT` and commit the new pom.xml changes to master.

This release is tagged and pushed to GitHub, and the release notes are pulled from the [RELEASE_NOTES](https://github.com/FHIR/fhir-test-cases/blob/master/RELEASE_NOTES.md) file in the base directory of the project. This file is then cleared and committed after each release.

For more details on creating releases, please see the [detailed release instructions](https://github.com/FHIR/fhir-test-cases/wiki/Detailed-Release-Instructions).