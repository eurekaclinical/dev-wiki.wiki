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