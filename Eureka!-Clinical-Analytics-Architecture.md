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