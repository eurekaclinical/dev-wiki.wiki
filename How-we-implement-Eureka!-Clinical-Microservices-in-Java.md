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