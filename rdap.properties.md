$TOMCAT_HOME/webapps/rdap/WEB-INF/classes/rdap.properties

For test purpose, the first 3 properties - 'localServiceUrl','inTlds','notInTlds' must be configured.

(lines start with '#' are comments)

```
#local service url,without scheme.This value is used in redirect service, 
#to check if redirect url is local service url, and ignore the redirect 
#if is local service url.
localServiceUrl=http://rdap.restfulwhois.org
#puny name of tlds in this registry, splited by ';'.Only in this list can
#be query.
inTlds=cn;xn--fiqs8sx;
#tlds not in this registry, splited by ';'.
#tlds in this list can not be query,and will query redirect instead.
#NOT-IN-TLDS has higher priority than IN-TLDs.
notInTlds=edu.cn
#max size for search.
maxsizeSearch=5
#batch size for search.
batchsizeSearch=100
#minSecondsAccessInterval for anonymous request. <=0 means no limit.
minSecondsAccessIntervalAnonymous=-1
#minSecondsAccessInterval for authenticated request. <=0 means no limit.
minSecondsAccessIntervalAuthed=-1
#max concurrent query count. 0 means no limit. Should less than web container's max threads.
maxConcurrentCount=0
```