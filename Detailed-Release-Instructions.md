## Publishing a Release

#### 1. Ensure the RELEASE_NOTES.md file is updated with the up-to-date release notes for the upcoming release.
This file is in the base directory of the project, and will look something like this:
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/ReleaseNotesExample.png]]

It is important to ensure this file is up to date, as the release notes are generated directly from this file. Additionally, some of the Zulip notifications regarding the release are formatted to include these notes.

#### 2. Create a Pull Request Between master and release branches.
Select the 'Pull requests' tab at the top of the project, then create a pull request merging master into the release branch.

For the pull request title, put down the version of the release. For example, for the release of version `5.0.10`, you would put `v5.0.10` as the title of the pull request.

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/OpeningAPullRequest.png]]

Proper naming of the merges assists with debugging (if needed), and allows for a clean git log on the release branch.

As part of the branch checks, you will be required to add at least one reviewer to this request. These reviewers need to approve before the merge to release can take place. If you are unsure of who can do this review, add [grahamegrieve](https://github.com/grahamegrieve), [jamesagnew](https://github.com/jamesagnew), and [markiantorno](https://github.com/markiantorno) as reviewers.

Listed in the pull request, there will also be pending checks being run on Azure Pipelines. The pull request pipeline will run a full maven build for all three mainstream operating systems (Windows, OSX, and Ubuntu). These checks are also required to complete successfully before merging is allowed. 

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/DisplayingChecks.png]]

If any of these checks fail, you can click on the "Details" option to the right of each check. For more detailed assistance with investigating pipeline failures, please refer to the [wiki page](https://github.com/FHIR/fhir-test-cases/wiki/Debugging-Pipeline-Build-Failures)

#### 3. Squash and merge the request.
Ensure that you select "Squash and merge" from the drop down menu or merge options. Please do not select "Create a merge commit", or "Rebase and merge". What we want on the release branch is a list of commits, corresponding to each released version. This way, if there is an issue with a given release, reverting is more straightforward.

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/SelectSquashAndMerge.png]]

#### 4. Verify the Release Branch Pipeline is triggered.
* Navigate to the [FHIR Azure Pipelines Landing Page](https://dev.azure.com/fhir-pipelines/), and select the project your are releasing.
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/FHIRPipelinesLandingPage.png]]

* On the side menu, select the pipelines option from the Pipelines menu icon (it kinda looks like a spaceship)
[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/NavigatingToPipelines.png]]
* You should see a list of pipelines displayed here:
  * **Pull Request Pipeline**
  * **Master Branch Pipeline**
  * **Release Branch Pipeline**
* Verify that a blue, in progress, icon is displayed beside the Release Branch Pipeline. 
(_you may need to refresh this page, or wait 30 seconds for this to trigger_)
  * **N.B.** If you do not check this immediately after merging, there is a chance the pipeline will have already run successfully, and could have a green check-mark displayed beside it (indicating a success). If this is the case, verify that the date and time displayed on the pipeline entry matches the date and time you completed the merge. If not, this means that your build did not trigger.
* If after waiting 2 minutes, the automated build does not trigger for the release branch, you will need to trigger the release branch build manually!!!!! This sometimes happens with Azure. I am not entirely sure why, and am actively looking into a solution.
* Once the Release Branch Pipeline has completed, it will initiate a full release pipeline.






