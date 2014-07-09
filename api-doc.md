# API DOC
## Brief Introduction Of Use
### Query Resource-Entity
```
Syntax: entity/<handle>

The following URL would be used to find information for the entity associated with handle et-1:
http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1

[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-entity-query) for the response body of the query above.

```

### Query Resource-Nameserver

```
Syntax: nameserver/<name server name>

The following URL would be used to find information for the ns1.host.cn name server:
http://rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn

The following is the response body for the query:

```
### Query Resource-Domain

```
Syntax: domain/<domain name>
The following URL would be used to find information for the cnnic.cn domain name:
http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn
The following is the response body for the query:

```
### Query Resource-IP Network

```
Syntax: ip/<IP address> or ip/<CIDR prefix>/<CIDR length>

The following URL would be used to find information for the most specific network containing 218.0.0.3:
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.0.0.3
The following URL would be used to find information for the most specific network containing 218.241.0.0/30:
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.241.0.0/30

The following is the response body for the query:

```
### Query Resource-Autonomous System Number

```
Syntax: autnum/<autonomous system number>

The following URL would be used to find information describing autonomous system number 1:
http://rdap.restfulwhois.org/.well-known/rdap/autnum/1

The following is the response body for the query:

```

### Query Resource-Help

```
Syntax: help

The following URL would be used to return "help" information:
http://rdap.restfulwhois.org/.well-known/rdap/help

The following is the response body for the query:

```

### Query Resource-Domain Search

```
Syntax: domains?name=<domain search pattern>

The following URL would be used to find DNR information for domain names matching the "c*" pattern:
http://rdap.restfulwhois.org/.well-known/rdap/domains?name=c*

The following is the response body for the query:

```

### Query Resource-Name Server Search

```
Syntax: nameservers?name=<nameserver search pattern>
Syntax: nameservers?ip=<IP Network search pattern>

The following URL would be used to find DNR information for name server names matching the "n*.cn" pattern:
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?name=n*cn
The following URL would be used to search for name server names that resolve to the "218.241.111.96" address:
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?ip=218.241.111.96

The following is the response body for the query:

```

### Query Resource-Entity Search

```
Syntax: entities?fn=<entity name search pattern>
Syntax: entities?handle=<entity handle search pattern>

The following URL would be used to find information for entity names matching the "Jo*n" pattern:
http://rdap.restfulwhois.org/.well-known/rdap/entities?fn=Jo*n
The following URL would be used to find information for entity handles matching the "et*" pattern:
hhttp://rdap.restfulwhois.org/.well-known/rdap/entities?handle=et*

The following is the response body for the query:

```

## Response Code
Response Code         | When
------------- | -------------
200 | Ok
404 | Not found
400 | Request uri is invalid, or parameter is invalid
422 | Unsupported search string : more than one '\*' in q; q starts with '\*'; q is '\*'
415 | Request with invalid media type:'Accept' header is not 'application/rdap+json'
401 | Unauthorized
403 | Forbidden
405 | Method Not Allowed.Only 'GET' method is allowed.
500 | Internal Server Error
301 | Moved Permanently, client should request for the url by 'Location' in Response header
429 | Too Many Requests
509 | Bandwidth Limit Exceeded: server is busy, client should try later