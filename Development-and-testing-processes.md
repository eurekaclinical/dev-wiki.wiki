# Progression of our software through development and testing
* Develop code in the code editor of our choice, following the coding guidelines and requirements. Write unit tests for your code, and make sure all of the tests pass.
* Conduct system tests of the specific project being changed, using synthetic data. The development environment is entirely free of actual patient data. Make at least some of the system tests automated, and all tests must pass. For Java code, for some tests you can launch the project in embedded tomcat to test manually. 
* Submit a pull request containing your changes.
* Get your pull request peer reviewed.
* Get your pull request approved by project owner.
* Project owner merges your pull request.
* Project owner creates an alpha or beta release. For Java code, release it to Maven Central using maven.
* Announce release to project team.
* Project owners of any dependent projects update and re-release their projects if they depend on the newly released project.
* Provisioning owner updates the current development branch of the provisioning project to depend on the new release(s).
* Provisioning owner releases a new alpha or beta version of provisioning.
* Vagrant owner updates the current development branch of the vagrant project to depend on the new provisioning release.
* Build VMs to conduct an initial round of integration testing and validation of the new changes.
* Provisioning owner provisions the changes to our QA environment, which supports testing with real data. Conduct integration testing and validation with real data.