# Progression of our software through development and testing
* We develop code in the code editor of our choice. We write unit tests for our code.
* To conduct system tests of the specific project being changed, we use synthetic data. Our development environment is entirely free of actual patient data.
* We submit a pull request containing our changes.
* The pull request is peer reviewed.
* The pull request is merged after making any requested changes.
* We create an alpha or beta release. For Java code, we release it to Maven Central using maven.
* We update and re-release any projects that depend on the newly released project.
* We update the current development branch of the provisioning project to depend on the new release(s).
* We release a new alpha or beta version of provisioning.
* We update the current development branch of the vagrant project to depend on the new provisioning release.
* We build VMs to conduct an initial round of integration testing and validation of the new changes.
* We provision the changes to our QA environment, which supports testing with real data. We conduct integration testing and validation with real data.