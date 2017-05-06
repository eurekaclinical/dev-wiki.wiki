# Overview

Eureka! Clinical microservices are split in up to four components, each a separate project:

* `eurekaclinical-<name>-service`: the REST services that the microservice provides. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-webapp`: any user-facing web pages that the microservice provides, and a proxy servlet that provides access to the microservice's REST APIs. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-common`: any common code that the webapp and the service projects share. `name` is the name of the service in all-lowercase.
* `eurekaclinical-<name>-client`: POJOs that correspond to the JSON objects that are specified by the REST APIs, and client classes that provide a simple way for Java programs to access the REST APIs provided by the microservice. `name` is the name of the service in all-lowercase. There are two client classes that should be provided: 
  * `EurekaClinical<Name>ProxyClient.java`: intended to be used by the webapp's proxy servlet and by other Java applications, it directly calls the REST services provided by the service project. `Name` is the name of the service in camel case.
  * `EurekaClinical<Name>Client.java`: intended to be used by client HTML pages, it calls the REST services via the proxy URL provided by the webapp. `Name` is the name of the service in camel case.

For microservices that are specific to a deployment, you may replace the `eurekaclinical` prefix with another prefix that describes the deployment, for example, the name of your organization.

# The service

## REST APIs
REST APIs that are protected by CAS are all on the `/api/protected/` path. REST APIs that are not protected by CAS are all on the `/api/` path.

The noun of a Eureka! Clinical REST API is always plural. For example, an API that accesses user profile information would be called `/api/protected/users` not `/api/protected/user`.

## Standard APIs
Eureka! Clinical provides a set of standard capabilities that should always be implemented using the same REST APIs. They are:

### User profiles

### User roles

## Database schema specification
The database schema that is used by the service is specified as a liquibase changelog file in XML format. In the compiled warfile, it is found at `WEB-INF/classes/dbmigration/changelog-master.xml`. The changelog file should always identify itself with a logical file path, specified using the `logicalFilePath` attribute of the `databaseChangeLog` tag, for example:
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

## Data source name
The data source name follows the convention `EurekaClinical<Name>Service` using camel case.

# The webapp

## Proxying
`/proxy-resource`

## Logging in
`/protected/login`

## Logging out
`/logout`

## Getting a session
`/protected/get-session`

## Destroying a session
`/destroy-session`


# Log file
The log file name follows the convention `ec-<name>-<component>`, where `<name>` is the name of the service in all-lowercase, and `<component>` is `service` or `webapp`.

For microservices that are specific to a deployment, you may replace the `ec` prefix with another prefix that describes the deployment, for example, the name of your organization.

# The client
TODO