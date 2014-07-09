# API DOC
## Brief Introduction Of Use
### Query Resource-Entity
```
Syntax: entity/<handle>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-entity-query) for the response body of the query above.

### Query Resource-Nameserver

```
Syntax: nameserver/<name server name>

Example::
http://rdap.restfulwhois.org/.well-known/rdap/nameserver/xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-nameserver-query) for the response body of the query above.

### Query Resource-Domain

```
Syntax: domain/<domain name>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-domain-query) for the response body of the query above.

### Query Resource-IP Network

```
Syntax: ip/<IP address> or ip/<CIDR prefix>/<CIDR length>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.0.0.3
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.241.0.0/30
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-IP-network-query) for the response body of the query above.

### Query Resource-Autonomous System Number

```
Syntax: autnum/<autonomous system number>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/autnum/1
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-autnum-query) for the response body of the query above.

### Query Resource-Help

```
Syntax: help

Example:
http://rdap.restfulwhois.org/.well-known/rdap/help
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-help) for the response body of the query above.

### Query Resource-Domain Search

```
Syntax: domains?name=<domain search pattern>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/domains?name=c*
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-domain-search) for the response body of the query above.

### Query Resource-Name Server Search

```
Syntax: nameservers?name=<nameserver search pattern>
Syntax: nameservers?ip=<IP Network search pattern>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?name=n*cn
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?ip=218.241.111.96
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-nameserver-search) for the response body of the query above.

### Query Resource-Entity Search

```
Syntax: entities?fn=<entity name search pattern>
Syntax: entities?handle=<entity handle search pattern>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/entities?fn=Jo*n
http://rdap.restfulwhois.org/.well-known/rdap/entities?handle=et*
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-entity-search) for the response body of the query above.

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