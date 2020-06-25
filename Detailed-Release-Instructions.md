## Publishing a Release

#### 1. Ensure the RELEASE_NOTES.md file is updated with the up-to-date release notes for the upcoming release.
This file is in the base directory of the project, and will look something like this:

#### 2. Create a Pull Request Between master and release branches.
Select the 'Pull requests' tab at the top of the project, then create a pull request merging master into the release branch.

For the pull request title, put down the version of the release. For example, for version `5.0.10`, I would put `v5.0.10` as the title of the pull request.

As part of the branch checks, you will be required to add at least one reviewer to this request. You will need to wait for these reviewers to approve before the merge to release can take place.

Listed in the pull request, you will also see pending checks being run on Azure Pipelines. The pull request pipeline will run a full maven build for all three mainstream operating systems (Windows, OSX, and Ubuntu). These checks will also have to complete successfully before merging is allowed. 

If any of these checks fail, refer to the guide on how to view logs and debug builds in Azure!!!!!

#### 3. Squash and merge the request.
Ensure that you select "Squash and merge" from the drop down menu or merge options. Please do not select "Create a merge commit", or "Rebase and merge". What we want on the release branch is a list of commits, corresponding to each released version. This way, if there is an issue with a given release, reverting is more straightforward.

#### 4. Verify the Release Branch Pipeline is triggered.
* Navigate to the [FHIR Azure Pipelines Landing Page](https://dev.azure.com/fhir-pipelines/), and select the project your are releasing.
* On the side menu, select the pipelines option from the Pipelines menu icon (it kinda looks like a spaceship)
* You should see a list of pipelines displayed here:
  * Pull Request Pipeline
  * Master Branch Pipeline
  * Release Branch Pipeline
* Verify that an blue, in progress, icon is displayed beside the Release Branch Pipeline. 
  * **N.B.** if you do not check this immediately after merging, there is a chance the pipeline will have already run successfully, and could have a green check-mark displayed beside it (indicating a success). If this is the case, verify that the date and time displayed on the pipeline entry matches the date and time you completed the merge. If not, this means that your build did not trigger.
* If the automated build does not trigger for the release branch, you need to trigger the release branch build manually!!!!! This sometimes happens with Azure, I am not entirely sure why, and am looking into a solution.
* Once the Release Branch Pipeline has completed, it will initiate a full release pipeline.






