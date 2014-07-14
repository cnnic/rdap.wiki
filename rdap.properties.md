$TOMCAT_HOME/webapps/rdap/WEB-INF/classes/rdap.properties

```
#'localServiceUrl' value change to local RDAP service url, This value is used in redirect service to check if redirect url is local service url, and will ignore the redirect if is local service url.
localServiceUrl=rdap.restfulwhois.org
#'inTlds' value change to puny name of tlds in this registry, splited by ';'.Only in this list can query.
inTlds=cn;xn--fiqs8sx
#'notInTlds' value change to puny name of tlds NOT in this registry, splited by ';'. Tlds  in this list can NOT be query, and will query redirect instead.
notInTlds=edu.cn
```