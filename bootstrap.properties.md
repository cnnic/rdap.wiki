$TOMCAT_HOME/webapps/rdap/WEB-INF/classes/bootstrap.properties   

This is used for bootstrap service.   
The default config will not synchronize data from IANA.   

(lines start with '#' are comments)   
```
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
```