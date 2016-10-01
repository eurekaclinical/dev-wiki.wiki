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
You will get back an XML message like the following:
```
<ns2:response xmlns:ns2="http://www.i2b2.org/xsd/hive/msg/1.1/" 
              xmlns:ns4="http://www.i2b2.org/xsd/cell/pm/1.1/"
              xmlns:ns3="http://www.i2b2.org/xsd/hive/msg/version/">
    <message_header>
        <i2b2_version_compatible>1.1</i2b2_version_compatible>
        <hl7_version_compatible>2.4</hl7_version_compatible>
        <sending_application>
            <application_name>PM Cell</application_name>
            <application_version>1.700</application_version>
        </sending_application>
        <sending_facility>
            <facility_name>i2b2 Hive</facility_name>
        </sending_facility>
        <receiving_application>
            <application_name>PM Cell</application_name>
            <application_version>1.700</application_version>
        </receiving_application>
        <receiving_facility>
            <facility_name>i2b2 Hive</facility_name>
        </receiving_facility>
        <datetime_of_message>2016-09-30T23:19:54.340-04:00</datetime_of_message>
        <message_control_id>
            <message_num>1</message_num>
            <instance_num>1</instance_num>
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
    <response_header>
        <result_status>
            <status type="DONE">PM processing completed</status>
        </result_status>
    </response_header>
    <message_body>
        <ns4:configure>
            <environment>PRODUCTION</environment>
            <helpURL>http://i2b2.emory.edu</helpURL>
            <user>
                <full_name>Your name</full_name>
                <user_name>Your i2b2 username</user_name>
                <password token_ms_timeout="1800000" is_token="true">SessionKey:XXXXXXXXXXXXXXXXXXXXXX</password>
                <domain>Emory</domain>
                <is_admin>false</is_admin>
                <project id="EmoryI2b2">
                    <name>Emory I2b2</name>
                    <wiki>http://www.i2b2.org</wiki>
                    <path>/EmoryI2b2</path>
                    <role>One or more role tags with your authorized roles</role>
                </project>
                <project id="another project">
                    ...
                </project>
            </user>
            <domain_name>Emory</domain_name>
            <domain_id>nmede6mfoIhhxcgxokYf</domain_id>
            <active>true</active>
            <cell_datas>
                <cell_data id="CRC">
                    <name>Data Repository</name>
                    <url>http://i2b2srvsprod1:9090/i2b2/services/QueryToolService/</url>
                    <project_path>/</project_path>
                    <method>REST</method>
                    <can_override>true</can_override>
                </cell_data>
                <cell_data id="FRC">
                    <name>File Repository </name>
                    <url>http://i2b2srvsprod1:9090/i2b2/services/FRService/</url>
                    <project_path>/</project_path>
                    <method>SOAP</method>
                    <can_override>true</can_override>
                </cell_data>
                <cell_data id="IM">
                    <name>IM Cell</name>
                    <url>http://i2b2srvsprod1:9090/i2b2/services/IMService/</url>
                    <project_path>/</project_path>
                    <method>REST</method>
                    <can_override>true</can_override>
                </cell_data>
                <cell_data id="ONT">
                    <name>Ontology Cell</name>
                    <url>http://i2b2srvsprod1:9090/i2b2/services/OntologyService/</url>
                    <project_path>/</project_path>
                    <method>REST</method>
                    <can_override>true</can_override>
                </cell_data>
                <cell_data id="WORK">
                    <name>Workplace Cell</name>
                    <url>http://i2b2srvsprod1:9090/i2b2/services/WorkplaceService/</url>
                    <project_path>/</project_path>
                    <method>REST</method>
                    <can_override>true</can_override>
                </cell_data>
                <cell_data id="CRC">
                    <name>SHRINE Federated Query</name>
                    <url>https://i2b2shrnprod1:6443/shrine/rest/i2b2/</url>
                    <project_path>/SHRINE</project_path>
                    <method>REST</method>
                    <can_override>true</can_override>
                </cell_data>
            </cell_datas>
            <global_data />
        </ns4:configure>
    </message_body>
</ns2:response>
```

* Fish the `<password>...</password>` line out of the XML response, and use it to run queries.

#Executing a query

Similarly, create an XML file the contents below, inserting your password line where indicated:
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<ns6:request xmlns:ns4="http://www.i2b2.org/xsd/cell/crc/psm/1.1/"
						 xmlns:ns7="http://www.i2b2.org/xsd/cell/ont/1.1/"
						 xmlns:ns3="http://www.i2b2.org/xsd/cell/crc/pdo/1.1/"
						 xmlns:ns5="http://www.i2b2.org/xsd/hive/plugin/"
						 xmlns:ns2="http://www.i2b2.org/xsd/hive/pdo/1.1/"
						 xmlns:ns6="http://www.i2b2.org/xsd/hive/msg/1.1/"
						 xmlns:ns8="http://www.i2b2.org/xsd/cell/crc/psm/querydefinition/1.1/">
  <message_header>
    <proxy>
      <redirect_url>http://i2b2srvsprod1:9090/i2b2/services/QueryToolService/request</redirect_url>
    </proxy>		
    <sending_application>
      <application_name>i2b2_QueryTool</application_name>
      <application_version>1.6</application_version>
    </sending_application>
    <sending_facility>
      <facility_name>PHS</facility_name>
    </sending_facility>
    <receiving_application>
      <application_name>i2b2_DataRepositoryCell</application_name>
      <application_version>1.6</application_version>
    </receiving_application>
    <receiving_facility>
      <facility_name>PHS</facility_name>
    </receiving_facility>
    <security>
      <domain>Emory</domain>
      <username>arpost</username>
      the password line from above
    </security>
    <message_type>
      <message_code>Q04</message_code>
      <event_type>EQQ</event_type>
    </message_type>
    <message_control_id>
      <message_num>6J5s26HTTKv72hY1hg1FW</message_num>
      <instance_num>0</instance_num>
    </message_control_id>
    <processing_id>
      <processing_id>P</processing_id>
      <processing_mode>I</processing_mode>
    </processing_id>
    <accept_acknowledgement_type>messageId</accept_acknowledgement_type>
    <project_id>EmoryI2b2</project_id>
  </message_header>
  <request_header>
    <result_waittime_ms>180000</result_waittime_ms>
  </request_header>
  <message_body>
    <ns4:psmheader>
      <user group="EmoryI2b2" login="your username">your username</user>
      <patient_set_limit>0</patient_set_limit>
      <estimated_time>0</estimated_time>
      <query_mode>optimize_without_temp_table</query_mode>
      <request_type>CRC_QRY_runQueryInstance_fromQueryDefinition</request_type>
    </ns4:psmheader>
    <ns4:request xsi:type="ns4:query_definition_requestType" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <query_definition>
        <query_name>Give the query a name</query_name>
        <query_timing>ANY</query_timing>
        <specificity_scale>0</specificity_scale>
        <panel>
          <panel_number>1</panel_number>
          <panel_accuracy_scale>100</panel_accuracy_scale>
          <invert>0</invert>
          <panel_timing>ANY</panel_timing>
          <total_item_occurrences>1</total_item_occurrences>
          <item>
            <hlevel>3</hlevel>
            <item_name>Male</item_name>
            <item_key>\\i2b2_DEMO_ACT\ACT\Demographics\Sex\Male\</item_key>
            <tooltip>Demographic \ Sex \ Male</tooltip>
            <class>ENC</class>
            <item_icon>LA</item_icon>
            <item_is_synonym>false</item_is_synonym>
          </item>
        </panel>
      </query_definition>
      <result_output_list>
        <result_output priority_index="1" name="patient_count_xml"/>
      </result_output_list>
    </ns4:request>
  </message_body>
</ns6:request>
```
Then execute the following command:
```
curl -X POST -d @i2b2_query.xml https://i2b2.emory.edu/i2b2/webclient/index.php
```
You will get an XML response after the query has finished executing with the count in the set_size tag. If the query runs too long, you will get a message back indicating that the query has been moved to a background queue.