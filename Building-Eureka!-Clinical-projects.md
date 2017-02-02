#Prerequisites
* Mac or Linux with 8GB of RAM or higher. 16GB is preferred. Windows may work too, but we do not develop on it.
* Oracle Java 1.8. In theory, OpenJDK 1.8 should also work, but we do not test on it.
* Maven 3.2.5 or greater.
* An internet connection.
* An Oracle.com developer account.

#Code editor recommendations
* We do not require any particular code editor, but we have the most experience with NetBeans and IntelliJ. They both tend to work well with larger maven projects. While we do not store editor/IDE-specific configuration files in GitHub, we can provide help with how to configure NetBeans and IntelliJ.

#One-time configuration
* Set the Java heap size for maven to 4GB. In your `$HOME/.bash_profile`, add the following line:
```
export MAVEN_OPTS='-Xmx4g -XX:MaxPermSize=128m'
```
Open a new terminal window for the change to take effect.
* Configure the Oracle maven repository. In your `$HOME/.m2/settings.xml`, add the following with your Oracle.com username and password:
```
<servers>
...
        <server>
            <id>maven.oracle.com</id>
            <username>Oracle.com username</username>
            <password>Oracle.com password</password>
            <configuration>
                <basicAuthScope>
                    <host>ANY</host>
                    <port>ANY</port>
                    <realm>OAM 11g</realm>
                </basicAuthScope>
                <httpConfiguration>
                    <all>
                        <params>
                            <property>
                                <name>http.protocol.allow-circular-redirects</name>
                                <value>%b,true</value>
                            </property>
                        </params>
                    </all>
                </httpConfiguration>
            </configuration>
        </server>
</servers>
```

#Building
From a terminal, in the project directory, run `mvn clean install`. After simple file edits that do not involve adding or removing files, you can usually get away with running `mvn install` instead.

#Testing
Aside from the usual unit tests, we support running many of the projects in an embedded tomcat for testing purposes. After building, the typical command to run is `mvn tomcat7:run -Ptomcat`. The service and or website will be available at https://localhost:8443. If you did not clean the project before building, you may have to delete the contents of `target/tomcat/webapps` before starting tomcat in order to see your changes.

#Troubleshooting

##PKIX path building failed error

The following error can appear if your connection to the internet is through a proxy:
```
INFO] Reactor Summary:
[INFO] 
[INFO] Eureka! Clinical Analytics ......................... FAILURE [ 23.117 s]
[INFO] Eureka Common ...................................... SKIPPED
[INFO] Eureka WebApp ...................................... SKIPPED
[INFO] Eureka Services .................................... SKIPPED
[INFO] Eureka Protempa ETL ................................ SKIPPED
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 25.839 s
[INFO] Finished at: 2017-01-30T18:54:45-05:00
[INFO] Final Memory: 31M/2893M
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.tomcat.maven:tomcat7-maven-plugin:2.2:run (default-cli) on project eureka: Unable to resolve artifact. Could not transfer artifact org.eurekaclinical:eurekaclinical-user-webapp:war:1.0-Alpha-7 from/to java.net-Public (https://maven.java.net/content/groups/public/): sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
[ERROR] org.eurekaclinical:eurekaclinical-user-webapp:war:1.0-Alpha-7
[ERROR] 
[ERROR] from the specified remote repositories:
[ERROR] java.net-Public (https://maven.java.net/content/groups/public/, releases=true, snapshots=true),
[ERROR] jboss-releases (https://repository.jboss.org/nexus/content/repositories/releases/, releases=true, snapshots=true),
[ERROR] oracleReleases (http://download.oracle.com/maven, releases=true, snapshots=true),
[ERROR] maven.oracle.com (https://maven.oracle.com, releases=true, snapshots=false),
[ERROR] central (https://repo.maven.apache.org/maven2, releases=true, snapshots=false)
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
```

According to http://stackoverflow.com/questions/25911623/problems-using-maven-and-ssl-behind-proxy, this can occur if your proxy inserts an intermediate certificate into the certificate chains of sites that you are visiting, and that certificate is not in Java's certificate store. You can try to add it to Java's certificate store. Alternatively, you can force maven to use http instead of https by putting the following into your `$HOME/.m2/settings.xml` file:
```
<profiles>
    <profile>
      <id>securecentral</id>
      <!--Override the repository (and pluginRepository) "central" from the
         Maven Super POM -->
      <repositories>
        <repository>
          <id>central</id>
          <url>http://repo1.maven.org/maven2</url>
          <releases>
            <enabled>true</enabled>
          </releases>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>central</id>
          <url>http://repo1.maven.org/maven2</url>
          <releases>
            <enabled>true</enabled>
          </releases>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
```