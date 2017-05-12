# Java code editors
* We do not require any particular code editor, but we have the most experience with NetBeans and IntelliJ. They both tend to work well with larger maven projects. While we do not store editor/IDE-specific configuration files in GitHub, we can provide help with how to configure NetBeans and IntelliJ.

# Java code formatting
* Configure indentation in your code editor to convert tabs to spaces, 4 spaces per tab. The one exception is the eureka project, which for historical reasons uses actual tabs for indentation.
* We follow typical Java code style conventions. Sun used to maintain a style guide, now found at http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html

# Java project structure
We use the default maven project structure.

# .gitignore
Configure a global .gitignore to ignore any IDE-specific files or other files that are specific to your machine. While each project has its own .gitignore, we reserve it just for byproducts of the maven build process.