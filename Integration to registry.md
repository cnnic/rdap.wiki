1. Use database other than MYSQL

   RDAP server use MYSQL by default. For other database: 
 * Modify pom.xml, remove mysql dependency. Then add your database dependency.
 * Modify database configuration: see [jdbc.properties](https://github.com/cnnic/rdap/wiki/jdbc.properties)
1. Modify DAO implementation

   Modify all DAO implementation class, such as DomainQueryDaoImpl:
 * Change DAO implementation according to your own database schema. See [query DAO](https://github.com/cnnic/rdap/wiki/query-DAO)
 * Add your custom properties to query result, by wrapping these properties into your custom model object, and then set this custom model object into query result model object: see [use of BaseCustomModel](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/test/java/org/restfulwhois/rdap/common/util/BaseCustomModelTest.java).
1. Modify Validator

   Query/ search parameter are validated before query. You can modify validation logic by add/remove/modify validators.
   
   All validators are extends from Validator.java, such as DomainNameValidator.
1. Function pick

   RDAP server supports all 6 query functions and 3 search functions defined in draft-ietf-weirds-rdap-query-15.
 * IP network query
 * autonomous system number query
 * domain query
 * nameserver query
 * entity query
 * help query
 * domain search
 * nameserver search
 * entity search

   You can disable some of these functions by add the URI to ‘notImplementedUri’ property in rdap.properties : https://github.com/cnnic/rdap/wiki/rdap.properties
1. Add Custom column to model

   All models, such as domain/nameserver, are extending from BaseModel class. 
The BaseModel has an field ‘customModel’, which is used for representing custom columns.

   For example, You want add ‘createTime’ to Domain model, steps : 
 * Add your own RDAP conformance entry to spring-initData-rdapConformance.xml.
 * Create a new class extending from BaseCustomModel, name may be ‘CnnicDomain’.
 * add ‘createTime’ property into CnnicDomain. Generate get/set method for it.
All columns in this new class will be serialized into JSON, columns with ‘@JsonIgnore’ annotation will not be serialized into JSON.
 * Change Custom column name prefix: 
Change CUSTOM_PROPERTY_PREFIX in BaseModel, which is the prefix for custom columns, you can modify it to your own nic name.
1. enable access control

   Access Control is done in AccessControlQueryFilter.

   You can add this filter to add access control function: Modify spring-queryFilter.xml, add ‘accessControlQueryFilter’ item.
1. enable redirect

   redirect is done in *RedirectQueryFilter.

   You can add this filter to add redirect function: Modify spring-queryFilter.xml, add ‘*RedirectQueryFilter’  items.