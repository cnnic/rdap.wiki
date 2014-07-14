## Instruction:
The differences between the system implemention and the requirements are recorded in this section,we adjust the requirement to fit the needs of system implemention.

## About result of query:
1.  For the request of Headers Accept, we set specified charset to illegal value. Example: request 123,and result in 415. 
2.  For querying a single character like % or %+，result as 400，and the headers and body section are not   required.
   If the request url contains \ character,no message is returned.
3. There can be only one * contained in the request,if the url contains more than one *,result in 422.
   For nameserver query，if it is lauched by ip and the request url contains * ,result in 400.
4. Duplicated records are displayed only one time for status and roles fields, but not for other fields.
5. For a long long url,result as 400 which handled by the server such as Tomcat,the system does not reponse.

## About the process:
1. NFKC is provided only in the domain and nameserver query or search,and these parameters are stored in the database after formatted by NFKC,and all letters must be lowercase.
2. For unicode character in domain and nameserver search，query them directly instead of encode by punycode.
3. For [tel] field, if it is in {vcard} section and is irregular,it is not displayed. 
   If it is in {entity} section,the rule is: 
   * <1>  must start with + 
   * <2>  contains one digital number at least
   * <3>  composed of -  . (  ) and digital number after +
   * <4>  composed of -  .  (  ) and digital number in extention part
4. For [entities] nested in {entity}，if the inner entity is the same with the outer entity,we do not display it.
5. For the space character before or after the url parameter in querying {entity}, we trim the space.
6. Count the reverse domain in the nameserver as the common domain.
7. For redirection to multi-ip,display only one in the return Header Location.The only one is the first item             of the result which queried from database.
8. For domain and nameserver query,if the url parameter does not belong to a registry,redirect it.
   For ip and autnum query,if it does not exist in the database,redirect it.
   If the url which is redirected is the same with your server,return 404.Otherwise,return 301.

## About source data:
1. If the [ref] field value is "self" or "related",the [type] field value MUST be "application/rdap+json".
   The source data provider MUST keep this relationship correctly.
1. Notices ,remarks,help and description,these fields are required in notice description.
   Once the fields value from RDAP_NOTICE is unconsistent with the ones from RDAP_NOTICE_DESCRIPTION,the description field will not be displayed.
   * NOTICE: if the source data from database is unconsistent with the requirement,we still display them.
1. It is suggested that / ? and * characters can not be displayed in [handle] and [fn] field when query entity.
1. If the high ip address in ipv6 is NULL in the database,this item is not considered as a query result.
   So is the case which the low ip address in ipv4 is larger than `2 to the power of 32`.

## Others:
1. The policy configuration will be functional after restart the system.
   If a field which is required is also in the policy configuration,the field still complies with policy.
   It is strongly suggested that do not put the required field in the policy.
2. Conformance and errormessage service will take effect after restart the system.
3. The system does not verify the HTTP version.
4. The system does not support the share of resource cross-domain.