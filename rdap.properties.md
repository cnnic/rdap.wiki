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
inTlds=cn;xn--fiqs8s;arpa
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
#ipWhiteListForAccessInterval.proxy43'ip may put into this list.
ipWhiteListForAccessInterval=127.0.0.1;
#bootstrap registry base URL
bootstrapRegistryBaseUrl=http://218.241.106.159/
#bootstrap uri for domain
bootstrapRegistryUriForDomain=domain.jsp
#bootstrap uri for as
bootstrapRegistryUriForAs=as.jsp
#bootstrap uri for ipv4
bootstrapRegistryUriForIpv4=ipv4.jsp
#bootstrap uri for ipv6
bootstrapRegistryUriForIpv6=ipv6.jsp
#cron.bootstrap
cron.bootstrap=0 0 0 1 1 ?
#not implemented uri,splited by ';'
#if this valid values  not null ,it must be a combination of '/help' '/domains' '/domain/'
#'/entity/' '/entities' '/nameserver/' '/nameservers' '/autnum/' '/ip/'  and splited by ';' .
# else the valid values is null
notImplementedUri=
```