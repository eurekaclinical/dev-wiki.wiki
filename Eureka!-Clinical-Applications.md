# Overview
Eureka! Clinical implements a growing set of microservices that can be composed into scalable applications for assessing clinical trial feasibility, identifying potential participants for clinical studies, reviewing clinical data, and accessing large datasets for analytics and predictive modeling. Here are some applications that we are working on:

# Eureka! Clinical Analytics
Eureka! Clinical Analytics provides tools for electronic health record (EHR) phenotyping, that is, finding patients of interest that match specified patterns in clinical and administrative EHR data. Eureka stores these patterns in computable form, and it computes them rapidly in clinical datasets and databases, including i2b2 clinical data warehouses. It supports building a repository of phenotypes representing best practices in how to find patient populations of interest.

## Architecture
The diagram below illustrates how Eureka! Clinical components are composed to form this application. Each component depends on the components underneath it in the stack.

![Eureka! Clinical Analytics components](https://github.com/eurekaclinical/dev-wiki/blob/master/images/Analytics%20components.png)

### Components
Here are hyperlinks to the projects corresponding to each box:

#### Utility libraries (in light blue):
* [[DataStore|https://github.com/eurekaclinical/datastore]]
* [[Javautil|https://github.com/eurekaclinical/javautil]]
* [[Scribe-up-ext|https://github.com/eurekaclinical/scribe-up-ext]]

#### Data processing (in gray):
* [[Protempa|https://github.com/eurekaclinical/protempa]]
* [[Data Source Backends|https://github.com/eurekaclinical/protempa/blob/master/protempa-framework/src/main/java/org/protempa/backend/dsb/DataSourceBackend.java]]
* [[Destinations|https://github.com/eurekaclinical/protempa/blob/master/protempa-framework/src/main/java/org/protempa/dest/Destination.java]]
* [[Knowledge Source Backends|https://github.com/eurekaclinical/protempa/blob/master/protempa-framework/src/main/java/org/protempa/backend/ksb/KnowledgeSourceBackend.java]]
* [[Abstraction Finder|https://github.com/eurekaclinical/protempa/blob/master/protempa-framework/src/main/java/org/protempa/AbstractionFinder.java]]

#### Database schema (in red):
* [[Backend schema|https://github.com/eurekaclinical/eureka/blob/master/eureka-protempa-etl/src/main/resources/dbmigration/changelog-master.xml]]
* [[Services schema|https://github.com/eurekaclinical/eureka/blob/master/eureka-services/src/main/resources/dbmigration/changelog-master.xml]]
* [[User account schema|https://github.com/eurekaclinical/eurekaclinical-user-service/blob/master/src/main/resources/dbmigration/changelog-master.xml]]

#### Authentication options (in white):
See the [[cas-server README|https://github.com/eurekaclinical/cas/blob/master/README.md]] for descriptions of how to enable various options.

#### APIs (in green):
* [[eureka-protempa-etl REST API|https://github.com/eurekaclinical/eureka/blob/master/eureka-protempa-etl/README.md]]
* [[eureka-services REST API|https://github.com/eurekaclinical/eureka/blob/master/eureka-services/README.md]]
* [[CAS v2 API|https://apereo.github.io/cas/5.0.x/protocol/CAS-Protocol-V2-Specification.html]]
* [[ec-user REST API|https://github.com/eurekaclinical/eurekaclinical-user-service/blob/master/README.md]]

#### Services (in green):
* [[eureka-protempa-etl|https://github.com/eurekaclinical/eureka/blob/master/eureka-protempa-etl]]
* [[eureka-services|https://github.com/eurekaclinical/eureka/blob/master/eureka-services]]
* [[cas-server|https://github.com/eurekaclinical/cas]]
* [[ec-user-service|https://github.com/eurekaclinical/eurekaclinical-user-service]]

#### Webapp proxies (in dark blue):
* [[eureka-webapp proxy|https://github.com/eurekaclinical/eureka/blob/master/eureka-webapp]]
* [[eureka-user-webapp proxy|https://github.com/eurekaclinical/eurekaclinical-user-webapp]]

#### Clients (in purple):
* [[Eureka! Clinical Analytics web client|https://github.com/eurekaclinical/eureka/tree/master/eureka-webapp/src/main/webapp]]
* [[Python REST API client|https://github.com/eurekaclinical/eurekaclinical-python-client]]
* [[Eureka! Clinical User web client|https://github.com/eurekaclinical/eurekaclinical-user-webapp/blob/master/src/main/webapp]]

# Eureka! Clinical Integrated i2b2
This customized version of i2b2 1.7.05 supports login using enterprise authentication systems such as CAS, LDAP and Shibboleth, and it provides for a fully automated user registration process that may include presenting the user with a data use agreement. It is deployed at Emory University for its i2b2 cohort discovery service.

## Architecture
The diagram below illustrates how Eureka! Clinical components are composed to form this application. Each component depends on the components underneath it in the stack.
![Eureka! Clinical Integrated i2b2 components](https://github.com/eurekaclinical/dev-wiki/blob/master/images/Integrated%20i2b2%20components.png)

### Components
Here are hyperlinks to the projects corresponding to each box:

#### Database schema (in red)
* [[User agreement schema|https://github.com/eurekaclinical/eurekaclinical-user-agreement-service/blob/master/src/main/resources/changelog-master.xml]]
* [[i2b2 integration schema|https://github.com/eurekaclinical/eurekaclinical-i2b2 integration-service/blob/master/src/main/resources/changelog-master.xml]]
* [[PM schema|https://www.i2b2.org/software/files/PDF/current/Project_Management_Design.pdf]]
* Hive schema: there is one "lookup" table per cell, and each is described in the corresponding cell's documentation (`CRC_DB_LOOKUP`, `ONT_DB_LOOKUP`, etc.)
* [[Metadata schema|https://www.i2b2.org/software/files/PDF/current/Ontology_Design.pdf]]
* [[CRC schema|https://www.i2b2.org/software/files/PDF/current/CRC_Design.pdf]]
* [[IM schema|https://www.i2b2.org/software/files/PDF/current/IM_Design.pdf]]

#### APIs (in green)
* [[ec-user-agreement API|https://github.com/eurekaclinical/eurekaclinical-user-agreement-service/blob/master/README.md]]
* [[ec-i2b2-integration API|https://github.com/eurekaclinical/eurekaclinical-i2b2-integration-service/blob/master/README.md]]
* [[i2b2 PM API|https://www.i2b2.org/software/files/PDF/current/Project_Management_Messaging.pdf]]
* [[i2b2 Ont API|https://www.i2b2.org/software/files/PDF/current/Ontology_Messaging.pdf]]
* [[i2b2 CRC API|https://www.i2b2.org/software/files/PDF/current/CRC_Messaging.pdf]]
* [[i2b2 IM cell |https://www.i2b2.org/software/files/PDF/current/IM_Messaging.pdf]]
* [[i2b2 FR cell |https://www.i2b2.org/software/files/PDF/current/FR_Messaging.pdf]]

#### Services (in green)
* [[ec-user-agreement-service|https://github.com/eurekaclinical/eurekaclinical-user-agreement-service]]
* [[ec-i2b2-integration-service|https://github.com/eurekaclinical/eurekaclinical-i2b2-integration-service]]
* [[i2b2 PM cell|https://www.i2b2.org/software/files/PDF/current/Project_Management_Architecture.pdf]]
* [[i2b2 Ont cell |https://www.i2b2.org/software/files/PDF/current/Ontology_Architecture.pdf]]
* [[i2b2 CRC cell |https://www.i2b2.org/software/files/PDF/current/CRC_Architecture.pdf]]
* [[i2b2 IM cell |https://www.i2b2.org/software/files/PDF/current/IM_Architecture.pdf]]
* [[i2b2 FR cell |https://www.i2b2.org/software/files/PDF/current/FR_Architecture.pdf]]

#### Authentication (in white)
In many cases, deployments of Integrated i2b2 will want to delegate authentication to a site's Shibboleth provider. Because Shibboleth supports the CAS version 2 protocol, Integrated i2b2 can be integrated with Shibboleth easily.

#### Webapp proxies (in dark blue)
* [[ec-user-agreement-webapp proxy|https://github.com/eurekaclinical/eurekaclinical-user-agreement-webapp]]
* [[ec-i2b2-integration-webapp proxy|https://github.com/eurekaclinical/eurekaclinical-i2b2-integration-webapp]]
* [[i2b2 services proxy|http://community.i2b2.org/wiki/display/webclient/i2b2+Web+Client+Documentation]]

#### Web clients (in purple)
* [[User agreement web client|https://github.com/eurekaclinical/eurekaclinical-user-agreement-webapp/tree/master/src/main/webapp]]
* [[i2b2 web client|http://community.i2b2.org/wiki/display/webclient/i2b2+Web+Client+Documentation]]
* [[i2b2 admin client|https://www.i2b2.org/software/files/PDF/current/FR_Installation_Guide.pdf]]