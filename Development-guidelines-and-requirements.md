# Java code editors
* We do not require any particular code editor, but we have the most experience with NetBeans and IntelliJ. They both tend to work well with larger maven projects. While we do not store editor/IDE-specific configuration files in GitHub, we can provide help with how to configure NetBeans and IntelliJ.

# Java code formatting
* Configure indentation in your code editor to convert tabs to spaces, 4 spaces per tab. The one exception is the eureka project, which for historical reasons uses actual tabs for indentation.
* We follow typical Java code style conventions. Sun used to maintain a style guide, now found at http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html

# Java project structure
We use the default maven project structure.

# .gitignore
Configure a global .gitignore to ignore any IDE-specific files or other files that are specific to your machine. While each project has its own .gitignore, we reserve it just for byproducts of the maven build process.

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