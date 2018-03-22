# Java code editors
* We do not require any particular code editor, but we have the most experience with NetBeans and IntelliJ. They both tend to work well with larger maven projects. While we do not store editor/IDE-specific configuration files in GitHub, we can provide help with how to configure NetBeans and IntelliJ.

# Java code formatting
* Configure indentation in your code editor to convert tabs to spaces, 4 spaces per tab. The one exception is the eureka project, which for historical reasons uses actual tabs for indentation.
* Configure your code editor and Git to use Unix line endings only (`\n`). See Git configuration below for instructions on how to configure Git.
* We follow typical Java code style conventions. Sun used to maintain a style guide, now found at http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html.

# Git configuration
* Set your commit email address. To set it globally for all repositories, run the following command in your terminal: `git config --global user.email "email@example.com"`. To set it for a single respiratory, set the current working directory to the local repository in your terminal, and type `git config user.email "email@example.com"`.
* Configure a global .gitignore to ignore any IDE-specific files or other files that are specific to your machine. While each project has its own .gitignore, we reserve it just for byproducts of the maven build process. For example, you might create the file at ~/.gitignore_global and add some rules to it. Run the following command in your terminal: `git config --global core.excludesfile ~/.gitignore_global`
* If you are developing on Windows, ensure that Git does not add any CRLF line endings. To set this globally, type  the following in your terminal: `git config --global core.autocrlf false`. To set this for a single repository, set the current working directory to the local repository in your terminal, and type `git config core.autocrlf false`. If you forgot and now have Windows line endings in your code, look at [Set Line Endings to LF instead of CRLF on Windows](https://github.com/eurekaclinical/dev-wiki/wiki/Set-Line-Endings-to-LF-instead-of-CRLF-on-Windows) for how to remove the Windows line endings for a repository.

# Java project structure
We use the default maven project structure. Additionally, we have created three maven archetypes for three common Eureka! Clinical project types: eurekaclinical-client-archetype for REST API clients, eurekaclinical-webapp-archetype for API gateways, and eurekaclinical-service-archetype for REST API services.

# Unit tests
* Unit tests must be completely self-contained. Never make a unit test depend on external servers like database servers.
* If unit tests create temporary files, the temporary files must go in the operating system's standard temp directory. Any temporary files must be cleaned up properly.
* Unit tests must never create files within the source tree.
* Avoid putting multiple assertions within a single test. Ideally, there will be one assertion per test.
* Unit tests involving data must do true data comparisons. They must not compare counts of records, which are difficult to interpret when the actual counts are different from the expected counts, and are hard to update when the expected counts should change. For example, for Java code, use DbUnit.

# Project dependencies
* Always use exact version numbers for dependencies. Never configure build tools to update to new versions automatically, including patch releases. 