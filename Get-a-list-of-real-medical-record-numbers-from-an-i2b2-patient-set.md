The real medical record numbers, possibly encrypted, are in the PATIENT_MAPPING table in the i2b2 data schema. To get them from a patient set resulting from an i2b2 query, execute the following query. Substitute `<query_name>` for the actual name of the query, and substitute `<username>` for the actual i2b2 username of the user:

```
SELECT a5.PATIENT_IDE
FROM QT_QUERY_MASTER a1
JOIN QT_QUERY_INSTANCE a2
ON (a1.QUERY_MASTER_ID=a2.QUERY_MASTER_ID)
JOIN QT_QUERY_RESULT_INSTANCE a3
ON (a2.QUERY_INSTANCE_ID=a3.QUERY_INSTANCE_ID AND a3.RESULT_TYPE_ID=1)
JOIN QT_PATIENT_SET_COLLECTION a4
ON (a3.RESULT_INSTANCE_ID=a4.RESULT_INSTANCE_ID)
JOIN PATIENT_MAPPING a5
ON (a4.PATIENT_NUM=a5.PATIENT_NUM AND a5.PATIENT_IDE_SOURCE<>'HIVE')
WHERE a1.NAME='<query_name>' AND a1.USER_ID='<username>'
;
```