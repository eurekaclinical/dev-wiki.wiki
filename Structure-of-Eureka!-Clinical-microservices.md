# Quick start

We implement Eureka! Clinical microservices in Java. We support JDK 8 only.

We provide maven archetypes to build the three components of most Eureka! Clinical microservices, the service, the client, and the webapp. For details on how to use them, see the README.md file for the following projects:

* Service archetype: https://github.com/eurekaclinical/eurekaclinical-service-archetype
* Client archetype: https://github.com/eurekaclinical/eurekaclinical-client-archetype
* Webapp archetype: https://github.com/eurekaclinical/eurekaclinical-webapp-archetype

They will auto-create projects that follow the conventions described below. The archetypes must be used in order: first the service archetype, then the client archetype, and finally the webapp archetype.

# Microservice naming
Microservices are named with dashes between words.

In the text below, when you see `<name>`, replace with the microservice name in all-lowercase. When you see `<Name>`, replace with the same name but with dashes omitted and words in camel case.

# Projects that compose a microservice
Eureka! Clinical microservices are split into up to three components, each a separate project:

* `eurekaclinical-<name>-service`: the REST services that the microservice provides. The `service` suffix identifies the project as providing REST APIs.
* `eurekaclinical-<name>-webapp`: any user-facing web pages that the microservice provides, and a proxy servlet that provides access to any REST APIs that the webapp calls. The `webapp` suffix identifies the project as providing a proxy and/or web pages. You would only implement the webapp if it makes sense for the microservice to have its own web application. Otherwise, the microservice might be called only by some other microservice's webapp. As an alternative to implementing web pages in the webapp, you might implement a proxy-only webapp and implement the web pages as pure client-side JavaScript, HTML and CSS.
* `eurekaclinical-<name>-client`: POJOs that correspond to the JSON objects that are specified by the REST APIs, and client classes that provide a simple way for Java programs to access the REST APIs provided by the microservice. The `client` suffix identifies the project as providing REST API clients and communication objects. Client projects should have minimal additional dependencies so as to have minimal impact on projects that depend on them.

Microservices in which the service and webapp components need to share code may have a fourth component, `eurekaclinical-<name>-common`, for shared code.

# Version control
We use GitHub for version control and code reviews, and to make our projects available to the public.

Every project has a GitHub repository in the eurekaclinical organization, and you should have a copy in your own GitHub account. We call the former `upstream`, and we call the latter `origin`. The latter is mainly for you to backup your code changes that are not yet ready to contribute to the upstream repository.

The latest changes go into the `master` branch of both repositories. Once there is a non-alpha, non-beta release, we create a `release-branch` branch that tracks changes to the release branch. We call the local tracking branch of upstream master `upstream-master`.

# Framework
We compose our own framework using the following best of breed components:
* Google Guice 3.0 (dependency injection)
* Jersey 1.17.1 (REST)
* Hibernate 5.0.6.Final (object-relational mapping)
* Tomcat 7

Where possible, instead of accessing these components directly, we call them through the following standard APIs:
* JPA 2.1 (Java Persistence)
* Servlet API 3.0.1
* JAX-RS 2.0.1 (Java API for RESTful Web Services)
* JSR-330 (standard @Inject and @Provider annotations)

# Build system
We use the maven build system and provide various dependencies and parent poms to allow easy setup of a project. We use maven to deploy releases to Maven Central, which our Ansible provisioning scripts use during the installation process. Maven Central places requirements on what must be in the pom (or one of its parent poms). The following pom will set everything up correctly:

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>org.eurekaclinical</groupId>
    <artifactId>eurekaclinical-<name>-<component></artifactId>
    <name>project display name</name>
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

The "name" tag in the pom follows the convention `Eureka! Clinical <Display Name> <Component>`. Replace `<Display Name>` with a human friendly name. Microservices intended for local deployment only may have a different convention, such as `Emory <Display Name> <Component>`. 

Note that we specify version numbers of dependencies as properties, which makes them easier to locate and change.

# Public code release
We release our projects on Maven Central. We follow Maven's recommended versioning scheme (see http://maven.apache.org/maven-release/maven-release-plugin/).

# Java packages
New microservices should adopt the package name `org.eurekaclinical.<name>.<component>`. If the name has dashes, omit them in the package name. The component should be `webapp`, `service`, `client`, or `common`.

The general package layout for service projects is as follows:
* `org.eurekaclinical.<name>.service.config` (Guice, Jersey, etc. configuration)
* `org.eurekaclinical.<name>.service.dao` (Data access objects)
* `org.eurekaclinical.<name>.service.entity` (JPA entities)
* `org.eurekaclinical.<name>.service.props` (Application properties)
* `org.eurekaclinical.<name>.service.resource` (REST resources)

The general package layout for webapp projects is as follows:
* `org.eurekaclinical.<name>.webapp.config` (Guice, Jersey, etc. configuration
* `org.eurekaclinical.<name>.webapp.props` (Application properties)
* `org.eurekaclinical.<name>.webapp.servlet` (Servlets)

The general package layout for client projects is as follows:
* `org.eurekaclinical.<name>.client` (The client classes)
* `org.eurekaclinical.<name>.client.comm` (REST communication POJOs)

# Application properties
Every webapp and service component has a class that implements `CasEurekaClinicalProperties` and specifies properties that may be put in the component's `application.properties` file. The class goes in `org.eurekaclinical.<name>.<component>.props`. Typical uses of properties include specifying the URLs for the CAS server or Eureka! Clinical services.

# Configuration
The wiring together of Guice, Jersey, JPA, etc. is done in the `org.eurekaclinical.<name>.<component>.config` package.

To make this happen, we put the following in the `WEB-INF/web.xml` file:
```
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
    <!-- THIS LISTENER CONFIGURES THE GUICE INJECTION -->
    <listener>
        <listener-class>org.eurekaclinical.<name>.<component>.config.ContextListener</listener-class>
    </listener>
    <listener>
        <listener-class>org.jasig.cas.client.session.SingleSignOutHttpSessionListener</listener-class>
    </listener>
    <filter>
        <filter-name>Guice Filter</filter-name>
        <filter-class>com.google.inject.servlet.GuiceFilter</filter-class>
    </filter>
    <filter-mapping>
        <filter-name>Guice Filter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
    <session-config>
        <tracking-mode>COOKIE</tracking-mode>
    </session-config>
</web-app>
```

There are three classes that must appear in the `org.eurekaclinical.<name>.<component>.config` package:

## AppModule.java
This class extends `com.google.inject.AbstractModule.java` and binds all injected classes and interfaces. 

### Webapp bindings
Typical webapps will bind the following at a minimum:

```
import org.eurekaclinical.common.comm.clients.RouterTable;
import org.eurekaclinical.standardapis.props.CasEurekaClinicalProperties;
import org.eurekaclinical.<name>.client.Client;
...
public AppModule(<webapp application properties type> inProperties, <client for the corresponding service> inClient) {
    this.properties = inProperties;
    this.client = inClient;
}
...
bind(RouterTable.class).to(<webapp-specific implementation of RouterTable.class); //for specifying how to route REST calls
bind(CasEurekaClinicalProperties.class).toInstance(this.properties); //for specifying application properties
bind(Client.class).toInstance(this.client); //for calling the corresponding service
```

### Service bindings
Typical services will bind the following at a minimum:

```
import com.google.inject.TypeLiteral;
import org.eurekaclinical.standardapis.dao.RoleDao;
import org.eurekaclinical.standardapis.dao.UserDao;
...
bind(new TypeLiteral<UserDao<UserEntity>>() {}).to(<service-specific data access object for users>.class);
bind(new TypeLiteral<UserDao<? extends org.eurekaclinical.standardapis.entity.UserEntity<? extends org.eurekaclinical.standardapis.entity.RoleEntity>>>() {}).to(<service-specific data access object for users>.class);
bind(new TypeLiteral<RoleDao<RoleEntity>>() {}).to(<service-specific data access object for roles>.class);
```

## ServletModule.java
This class extends `com.google.inject.AbstractModule.java` and replaces the web.xml. Your own custom servlet bindings go in the `setupServlets` method.

### Webapps
This class configures CAS and maps servlets to URLs.

```
import org.eurekaclinical.common.config.AbstractServletModule;
import org.eurekaclinical.common.servlet.DestroySessionServlet;
import org.eurekaclinical.common.servlet.LoginServlet;
import org.eurekaclinical.common.servlet.LogoutServlet;
import org.eurekaclinical.common.servlet.PostMessageLoginServlet;
import org.eurekaclinical.common.servlet.ProxyServlet;
...
public class ServletModule extends AbstractServletModule {
    
    private final <application properties> properties;

    public ServletModule(<application properties> inProperties) {
        super(inProperties);
        this.properties = inProperties;
    }
    
    @Override
    protected void setupServlets() {
        serve("/protected/get-session").with(PostMessageLoginServlet.class);
        ...
        serve("/proxy-resource/*").with(ProxyServlet.class);
        serve("/destroy-session").with(DestroySessionServlet.class);
    }

    @Override
    protected Map<String, String> getCasValidationFilterInitParams() {
        Map<String, String> params = new HashMap<>();
        params.put("casServerUrlPrefix", this.properties.getCasUrl());
        params.put("serverName", this.properties.getProxyCallbackServer());
        params.put("proxyCallbackUrl", getCasProxyCallbackUrl());
        params.put("proxyReceptorUrl", getCasProxyCallbackPath());
        return params;
    }

}
```

If the component uses role information to alter functionality, make `ServletModule` extend `org.eurekaclinical.common.config.AbstractAuthorizingServletModule` instead.

### Services
The class configures Jersey with the list of packages in which to look for REST resources as follows:

```
import org.eurekaclinical.common.config.AbstractAuthorizingJerseyServletModuleWithPersist;
...
public class ServletModule extends AbstractAuthorizingJerseyServletModuleWithPersist {

    private static final String PACKAGE_NAMES = "org.eurekaclinical.<name>.service.resource";

    public ServletModule(<properties class> inProperties) {
        super(inProperties, PACKAGE_NAMES);
    }

}
```

The `PACKAGE_NAMES` field should contain a semicolon-delimited list of packages that contain REST resource classes. Extend `AbstractAuthorizingJerseyServletModuleWithPersist` if your service has REST APIs that access a database using JPA. If your service has no database layer, instead extend `org.eurekaclinical.common.config.AbstractAuthorizingJerseyServletModule`.

## ContextListener.java
This servlet context listener should extend `com.google.inject.servlet.GuiceServletContextListener`. 

### Webapps
For a webapp, it must contain the following at a minimum:

```
import org.eurekaclinical.common.config.InjectorSupport;
import com.google.inject.Injector;
import com.google.inject.Module;
import com.google.inject.servlet.GuiceServletContextListener;
import javax.servlet.ServletContextEvent;
...
public class ContextListener extends GuiceServletContextListener {

    private final <Name>WebappProperties properties = new <Name>WebappProperties();    
    private Injector injector;

    @Override
    protected Injector getInjector() {
        this.injector = new InjectorSupport(
                new Module[]{
                    new AppModule(this.properties),
                    new ServletModule(this.properties)},
                this.properties).getInjector();
        return this.injector;
    }

    @Override
    public void contextInitialized(ServletContextEvent servletContextEvent) {
        super.contextInitialized(servletContextEvent);
        servletContextEvent.getServletContext().addListener(this.injector.getInstance(ClientSessionListener.class));
    }
}
```

The getInjector method creates the AppModule and the ServletModule, and it creates the Guice injector. The contextInitialized method adds a listener for managing the lifecycle of the client, which is session-scoped. The ClientSessionListener class looks like the following:
```
import com.google.inject.ConfigurationException;
import com.google.inject.Inject;
import com.google.inject.Injector;
import javax.servlet.http.HttpSessionEvent;
import javax.servlet.http.HttpSessionListener;
import org.eurekaclinical.<microservicename>.client.Client;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ClientSessionListener implements HttpSessionListener {

    private static final Logger LOGGER = LoggerFactory.getLogger(ClientSessionListener.class);

    @Inject
    private Injector injector;

    @Override
    public void sessionCreated(HttpSessionEvent hse) {
        LOGGER.info("Creating session for " + hse.getSession().getServletContext().getContextPath());
    }

    @Override
    public void sessionDestroyed(HttpSessionEvent hse) {
        LOGGER.info("Destroying session for " + hse.getSession().getServletContext().getContextPath());
        try {
            this.injector.getInstance(Client.class).close();
        } catch (ConfigurationException ce) {
        }
    }
}
```

### Services
The listener for services is a little different in that it sets up JPA persistence for the REST resources:

```
import org.eurekaclinical.common.config.InjectorSupport;
import com.google.inject.Injector;
import com.google.inject.Module;
import com.google.inject.persist.jpa.JpaPersistModule;
import com.google.inject.servlet.GuiceServletContextListener;

public class ContextListener extends GuiceServletContextListener {

    private static final String JPA_UNIT = "<name>-service-jpa-unit";
    private final <Name>ServiceProperties properties = new <Name>ServiceProperties();
    private InjectorSupport injectorSupport;

    @Override
    protected Injector getInjector() {
        if (this.injectorSupport == null) {
            this.injectorSupport = new InjectorSupport(
                    new Module[]{
                        new AppModule(),
                        new ServletModule(this.properties),
                        new JpaPersistModule(JPA_UNIT)
                    },
                    this.properties);
        }
        return this.injectorSupport.getInjector();
    }
}
```

# Data access objects
We put data access objects in the microservice's service project in the package `org.eurekaclinical.<name>.service.dao`. For each DAO, we create an interface that extends `org.eurekaclinical.standardapis.dao.Dao`, and we create a corresponding class that implements the interface and extends `org.eurekaclinical.standardapis.dao.GenericDao`. The name of the class is that of the interface, prefixed with `Jpa`.

# Entities
We put JPA entities in the microservice's service project in the package `org.eurekaclinical.<name>.service.entity`.

# REST resources
We put REST resources in the microservice's service project in the package `org.eurekaclinical.<name>.service.resource`.

Eureka! Clinical REST resources accept and return JSON. We put the REST communication objects in the `eurekaclinical-<name>-client` project in the `org.eurekaclinical.<name>.client.comm` package, and we make the service project depend on the client project.

# REST clients
We implement two Java classes for other projects to call a service's REST APIs. The classes go in the `eurekaclinical-<name>-client` project in the `org.eurekaclinical.<name>.client` package. Both classes extend `org.eurekaclinical.common.comm.clients.EurekaClinicalClient`. The classes are:

* `EurekaClinical<Name>ProxyClient.java`: intended to be used by the webapp's proxy servlet and by other Java applications, it directly calls the REST services provided by the service project. `Name` is the name of the service in camel case.
* `EurekaClinical<Name>Client.java`: intended to be used by client HTML pages, it calls the REST services via the proxy URL provided by the webapp. `Name` is the name of the service in camel case.



# Database schema specification
The database schema that is used by the service is specified as a liquibase changelog file in XML format. In the source package, its path should be `src/main/resources/dbmigration/changelog-master.xml`. In the compiled warfile, its path should be `WEB-INF/classes/dbmigration/changelog-master.xml`. The `databaseChangeLog` tag should be as follows, which sets the API version to 3.3 and sets a logical file path:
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

# Persistence unit specification

Here is a template for the persistence unit specification file. Its path must be `src/main/resources/META-INF/persistence.xml`. Note that it specifies the data source name using the `EurekaClinical<Name>Service` convention with the service's name in camel case, it sets the `hibernate.id.new_generator_mappings` property to `true`, and it sets the `hibernate.hbm2ddl.auto` property to `validate`.

```
<persistence version="2.0" 
        xmlns="http://java.sun.com/xml/ns/persistence" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd">
  <persistence-unit name="<name>-service-jpa-unit" transaction-type="RESOURCE_LOCAL">
    <provider>org.hibernate.ejb.HibernatePersistence</provider>
    <non-jta-data-source>java:comp/env/jdbc/EurekaClinical<Name>Service</non-jta-data-source>
    ...class tags go here
    <properties>
      <!-- Disable the second-level cache -->
      <property name="hibernate.cache.provider_class" value="org.hibernate.cache.NoCacheProvider"/>
      <property name="hibernate.hbm2ddl.auto" value="validate"/>
      <!-- property name="hibernate.dialect" value="org.hibernate.dialect.Oracle10gDialect" / -->
      <!-- Default is false for backwards compatibility. Should be used on all
				new projects -->
      <property name="hibernate.id.new_generator_mappings" value="true"/>
    </properties>
  </persistence-unit>
</persistence>
```

# Logging
For logging, we use SLF4J with the java.util.logging backend. Some dependent packages are hard-coded to use log4j for logging. As a result, we maintain 2 logging configuration files per component:

## `src/main/resources/logging.properties`
The java.util.logging configuration. By default, this file contains:
```
.level = INFO

handlers = java.util.logging.FileHandler

java.util.logging.FileHandler.level = ALL
java.util.logging.FileHandler.formatter = java.util.logging.SimpleFormatter
java.util.logging.FileHandler.pattern = ${catalina.base}/logs/ec-<name>-<component>.log
java.util.logging.FileHandler.limit = 1000000
java.util.logging.FileHandler.count = 10
```

## `src/main/resources/commons-logging.properties`
Configuration for log4j. This has one line that passes logs to java.util.logging: 
```
org.apache.commons.logging.Log=org.apache.commons.logging.impl.Jdk14Logger
```