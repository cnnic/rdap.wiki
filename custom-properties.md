This will show how to add your custom properties/key-values to query result.  

All models, such as domain, are extending from BaseModel class.    
The BaseModel has an field ‘customModel’, which is used for representing custom columns.  
Steps for adding custom ‘createTime’ to Domain model:   
* add your own RDAP conformance entry to spring-initData-rdapConformance.xml.
* when query from RDAP database, add ‘createTime’ key-value to Domain instance such as 'domain', by calling domain.addCustomProperty(key,value) method.   
* modify 'customPropertyPrefix' configuration in rdap.properties, which is the prefix for custom columns, you can modify it to your own nic name.

[Usage of CustomModel](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/test/java/org/restfulwhois/rdap/common/util/BaseCustomModelTest.java)