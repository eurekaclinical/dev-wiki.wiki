# Quick start

We provide maven archetypes to build the two primary components of most Eureka! Clinical microservices, the webapp and the service. For details on how to use them, see the README.md file for the following projects:

* Webapp archetype: https://github.com/eurekaclinical/eurekaclinical-webapp-archetype
* Service archetype: https://github.com/eurekaclinical/eurekaclinical-service-archetype

Both will auto-create a project that follows the conventions described below.

# GitHub

When creating a project, create two GitHub repositories in the eurekaclinical organization and in your own GitHub account. We call the former `upstream`, and we call the latter `origin`. The latter is mainly for you to backup your code changes that are not yet ready to contribute to the upstream repository.

The latest changes go into the `master` branch of both repositories. Once there is a non-alpha, non-beta release, we create a `release-branch` branch that tracks changes to the release branch. We call the local tracking branch of upstream master `upstream-master`.

# Build system

We use the maven build system and provide various dependencies and parent poms to simply setting up a project. We use it to deploy releases to Maven central, which our Ansible provisioning scripts uses during the installation process. Maven central places requirements on what must be in the pom (or one of its parent poms). The following pom will set everything up correctly:

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.eurekaclinical</groupId>
    <artifactId><artifact id></artifactId>
    <name>project name</name>
    <version>version</version>
    <packaging>jar</packaging>
    <description>Description
    </description>
    <inceptionYear>the current year</inceptionYear>

    <parent>
        <groupId>org.eurekaclinical</groupId>
        <artifactId>eurekaclinical-parent-standard-deps</artifactId>
        <version>1</version>
    </parent>

    <url>https://github.com/eurekaclinical/<artifact id>.git</url>

    <scm>
        <connection>scm:git:https://github.com/eurekaclinical/<artifact id>.git</connection>
        <developerConnection>scm:git:https://github.com/eurekaclinical/<artifact id>.git</developerConnection>
        <url>https://github.com/eurekaclinical/<artifact id>.git</url>
        <tag>HEAD</tag>
    </scm>
	
    <issueManagement>
        <system>GitHub</system>
        <url>https://github.com/eurekaclinical/<artifact id>/issues</url>
    </issueManagement>
    
    <properties>
        <eurekaclinical-common-version>2.0-Alpha-9</eurekaclinical-common-version>
    </properties>
	
    <build>
        <plugins>
            <plugin>
                <groupId>org.jasig.maven</groupId>
                <artifactId>maven-notice-plugin</artifactId>
                <configuration>
                    <noticeTemplate>etc/NOTICE.template</noticeTemplate>
                    <licenseMapping>
                        <param>etc/license-mappings.xml</param>
                    </licenseMapping>
                </configuration>
            </plugin>
        </plugins>
    </build>
    <dependencies>
        <dependency>
            <groupId>org.eurekaclinical</groupId>
            <artifactId>eurekaclinical-common</artifactId>
            <version>${eurekaclinical-common-version}</version>
        </dependency>
    </dependencies>
</project>
```

Replace `<artifact id>` with the artifact id of the project. Note that we specify version numbers of dependencies as properties, which makes them easier to locate and change.

# Project structure

Eureka! Clinical microservices are split in up to four components, each a separate project:

* `eurekaclinical-<name>-service`: the REST services that the microservice provides. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-webapp`: any user-facing web pages that the microservice provides, and a proxy servlet that provides access to the microservice's REST APIs. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-common`: any common code that the webapp and the service projects share. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-client`: POJOs that correspond to the JSON objects that are specified by the REST APIs, and client classes that provide a simple way for Java programs to access the REST APIs provided by the microservice. `name` is the name of the service in all-lowercase. There are two client classes that should be provided: 
  * `EurekaClinical<Name>ProxyClient.java`: intended to be used by the webapp's proxy servlet and by other Java applications, it directly calls the REST services provided by the service project. `Name` is the name of the service in camel case.
  * `EurekaClinical<Name>Client.java`: intended to be used by client HTML pages, it calls the REST services via the proxy URL provided by the webapp. `Name` is the name of the service in camel case.

For microservices that are specific to a deployment, you may replace the `eurekaclinical` prefix with another prefix that describes the deployment, for example, the name of your organization.

# Database schema specification
The database schema that is used by the service is specified as a liquibase changelog file in XML format. In the compiled warfile, it is found at `WEB-INF/classes/dbmigration/changelog-master.xml`. The `databaseChangeLog` tag should be as follows, which sets the API version to 3.3 and sets a logical file path:
```
<databaseChangeLog xmlns="http://www.liquibase.org/xml/ns/dbchangelog" 
                   xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog-ext                                                                                        
                         http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd                                                                                  
                         http://www.liquibase.org/xml/ns/dbchangelog                                                                                    
                         http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.3.xsd" 
                   logicalFilePath="changelog-master.xml">
```

# Data source name
The data source name follows the convention `EurekaClinical<Name>Service` using camel case.