For whatever reason, there may be times when a pipeline does not trigger as expected, or a pipeline needs to be manually started to verify a branch is in a good state. This is a straightforward process.

#### 1. Open the FHIR project page.
Navigate to the [FHIR Azure Pipelines Landing Page](https://dev.azure.com/fhir-pipelines/), and select the project containing the pipeline you with to trigger manually.

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/FHIRPipelinesLandingPage.png]]

#### 2. Open the Pipelines Page for that Project.
On the side menu, select the pipelines option from the Pipelines menu icon (it kinda looks like a spaceship)

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/NavigatingToPipelines.png]]

You should see a list of pipelines displayed here:
* **Pull Request Pipeline**
* **Master Branch Pipeline**
* **Release Branch Pipeline**

#### 3. Open the Run Pipeline Menu.
Select the three vertical dots on the right of the pipeline entry. From that drop down menu, select "Run pipeline".

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/PipelineMenu.png]]

#### 4. Select Branch and Run
Ensure that the correct Branch/tag is selected for the pipeline you wish to run. (_release branch for Release Pipeline, master branch for Master Pipeline_), and press "Run".

[[https://github.com/FHIR/fhir-test-cases/blob/master/documentation/images/SelectBranchAndRun.png]]