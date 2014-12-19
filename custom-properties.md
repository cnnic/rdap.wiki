Add your custom properties to query result.  
All models, such as domain, are extending from BaseModel class.    
The BaseModel has an field ‘customModel’, which is used for representing custom columns.  
Steps for adding ‘createTime’ to Domain model:   
* add your own RDAP conformance entry to spring-initData-rdapConformance.xml.
* create a new class extending from BaseCustomModel, name may be ‘CnnicDomain’.
* add ‘createTime’ property into CnnicDomain. Generate get/set method for it.  
  All columns in this new class will be serialized into JSON, columns with ‘@JsonIgnore’ annotation will not be serialized into JSON.
* modify Custom column name prefix:  
  Change CUSTOM_PROPERTY_PREFIX in BaseModel, which is the prefix for custom columns, you can modify it to your own nic name.   

[Usage of CustomModel](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/test/java/org/restfulwhois/rdap/common/util/BaseCustomModelTest.java)