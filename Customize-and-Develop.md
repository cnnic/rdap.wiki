1. [Use registry database](https://github.com/cnnic/rdap/wiki/Customize-and-Develop:use-registry-database)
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
   You can disable some of these functions by add the URI to ‘notImplementedUri’ property in [rdap.properties](https://github.com/cnnic/rdap/wiki/rdap.properties).   
1. Modify Validator  
   Query/ search parameter are validated before query. You can modify validation logic by add/remove/modify validators.     
   All validators are extends from [Validator.java](https://github.com/cnnic/rdap/tree/master/rdap-webapp/src/main/java/org/restfulwhois/rdap/core/common/validation), such as [DomainNameValidator](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/main/java/org/restfulwhois/rdap/core/domain/validator/DomainNameValidator.java).   

1. enable access control   
   Access Control is done in AccessControlQueryFilter.   
   You can add this filter to add access control function: Modify spring-queryFilter.xml, add ‘accessControlQueryFilter’ item.   

1. enable redirect   
   redirect is done in *RedirectQueryFilter.   
   You can add this filter to add redirect function: Modify spring-queryFilter.xml, add ‘*RedirectQueryFilter’  items.  
1. use [filters](https://github.com/cnnic/rdap/wiki/filter) for custom operations.  
1. [vcard extension](https://github.com/cnnic/rdap/wiki/vcard extension) for custom operations.  