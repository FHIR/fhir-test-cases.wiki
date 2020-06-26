## Publishing a Release

#### 1. Ensure the RELEASE_NOTES.md file is updated with the up-to-date release notes for the upcoming release.
This file is in the base directory of the project, and will look something like this:
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/ReleaseNotesExample.png]]

It is important to ensure this file is up to date, as the release notes are generated directly from this file. Additionally, some of the Zulip notifications regarding the release are formatted to include these notes.

#### 2. Trigger the release pipeline.
* Navigate to the [FHIR Azure Pipelines Landing Page](https://dev.azure.com/fhir-pipelines/), and select the project your are releasing.
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/FHIRPipelinesLandingPage.png]]

* On the side menu, select the pipelines option from the Pipelines menu icon (it kinda looks like a spaceship)
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/NavigatingToPipelines.png]]
* You should see a list of pipelines displayed here:
  * **Pull Request Pipeline**
  * **Master Branch Pipeline**
  * **Release Branch Pipeline**
* Select the `Release Branch Pipeline`, and then [manually trigger a build](https://github.com/FHIR/fhir-test-cases/wiki/Manually-Triggering-a-Pipeline).






