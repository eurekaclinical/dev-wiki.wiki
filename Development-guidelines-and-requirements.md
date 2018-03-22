# Java code editors
* We do not require any particular code editor, but we have the most experience with NetBeans and IntelliJ. They both tend to work well with larger maven projects. While we do not store editor/IDE-specific configuration files in GitHub, we can provide help with how to configure NetBeans and IntelliJ.

# Java code formatting
* Configure indentation in your code editor to convert tabs to spaces, 4 spaces per tab. The one exception is the eureka project, which for historical reasons uses actual tabs for indentation.
* Configure your code editor and Git to use Unix line endings only (`\n`).
* We follow typical Java code style conventions. Sun used to maintain a style guide, now found at http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html.

# Java project structure
We use the default maven project structure.

# .gitignore
Configure a global .gitignore to ignore any IDE-specific files or other files that are specific to your machine. While each project has its own .gitignore, we reserve it just for byproducts of the maven build process.

For example, you might create the file at ~/.gitignore_global and add some rules to it. Run the following command in your terminal:
```
git config --global core.excludesfile ~/.gitignore_global
```

# Unit tests
* Unit tests must be completely self-contained. Never make a unit test depend on external servers like database servers.
* If unit tests create temporary files, the temporary files must go in the operating system's standard temp directory. Any temporary files must be cleaned up properly.
* Unit tests must never create files within the source tree.
* Avoid putting multiple assertions within a single test. Ideally, there will be one assertion per test.
* Unit tests involving data must do true data comparisons. They must not compare counts of records, which are difficult to interpret when the actual counts are different from the expected counts, and are hard to update when the expected counts should change. For example, for Java code, use DbUnit.

# Project dependencies
* Always use exact version numbers for dependencies. Never configure build tools to update to new versions automatically, including patch releases. 