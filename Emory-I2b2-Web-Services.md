#Authentication
To authenticate for using the Emory I2b2 project, do the following:

* Request an i2b2 web services password. This will be separate from your Emory NetID password.
* Create an XML file with the following and put your own i2b2 username and password in the corresponding tags:
```
<i2b2:request xmlns:i2b2="http://www.i2b2.org/xsd/hive/msg/1.1/" xmlns:pm="http://www.i2b2.org/xsd/cell/pm/1.1/">
  <message_header>
    <proxy>
      <redirect_url>http://i2b2srvsprod1:9090/i2b2/services/PMService/getServices</redirect_url>
    </proxy>
    <i2b2_version_compatible>1.1</i2b2_version_compatible>
    <hl7_version_compatible>2.4</hl7_version_compatible>
    <sending_application>
      <application_name>i2b2 Project Management</application_name>
      <application_version>1.1</application_version>
    </sending_application>
    <sending_facility>
      <facility_name>i2b2 Hive</facility_name>
    </sending_facility>
    <receiving_application>
      <application_name>Project Management Cell</application_name>
      <application_version>1.1</application_version>
    </receiving_application>
    <receiving_facility>
      <facility_name>i2b2 Hive</facility_name>
    </receiving_facility>
    <datetime_of_message>2016-07-02T20:59:59.222</datetime_of_message>
    <security>
      <domain>Emory</domain>
      <username>your_username</username>
      <password>your_password</password>
    </security>
    <message_control_id>
      <message_num>1</message_num>
      <instance_num>0</instance_num>
    </message_control_id>
    <processing_id>
      <processing_id>P</processing_id>
      <processing_mode>I</processing_mode>
    </processing_id>
    <accept_acknowledgement_type>AL</accept_acknowledgement_type>
    <application_acknowledgement_type>AL</application_acknowledgement_type>
    <country_code>US</country_code>
    <project_id>EmoryI2b2</project_id>
  </message_header>
  <request_header>
    <result_waittime_ms>180000</result_waittime_ms>
  </request_header>
  <message_body>
    <pm:get_user_configuration>
      <project>EmoryI2b2</project>
    </pm:get_user_configuration>
  </message_body>
</i2b2:request>
```
Change the facility name, application name and application version appropriately.

* Execute the following in the Terminal (assumes Linux or Mac OS X):
```
curl -X POST -d @<filename> https://i2b2.emory.edu/i2b2/webclient/index.php
```
