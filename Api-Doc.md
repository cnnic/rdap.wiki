## Brief Introduction Of Use
* Only support HTTP 'GET' method
* Media type must be 'application/rdap+json', in 'Accept' header.
* URI and parameters must be encoded in UTF-8.
* Unknown parameters will be ignored.
* Support HTTP BASIC authentication.When useing BASIC authentication, HTTPS must be used.
* Response is in JSON format. See 'Response Code' section for Response code.

Examples:

* Request without authentication:

	```
		Request URL: http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
		Request Method:GET
		Accept:application/rdap+json
	```
* Request with HTTP BASIC authentication: 

	```
		Request URL: https://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
		Request Method:GET
		Accept:application/rdap+json
		Authorization: BASIC $BASE64_ENCODED_USERNAME_PASSWORD
	```
($BASE64_ENCODED_USERNAME_PASSWORD must be replaced by base64 encoded "username:password" string. Certificate for rdap.restfulwhois.org is [here](https://github.com/cnnic/rdap/raw/master/rdap-webapp/build/rdap.cer))

## Api
### Query Entity
```
URI: /entity/<handle>
Example: http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-entity-query) for the response body.

### Query Nameserver

```
URI: /nameserver/<name server name>
Example: http://rdap.restfulwhois.org/.well-known/rdap/nameserver/xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-nameserver-query) for the response body.

### Query Domain

```
URI: /domain/<domain name>
Example: http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-domain-query) for the response body.

### Query IP Network

```
URI: /ip/<IP address> or ip/<CIDR prefix>/<CIDR length>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.0.0.3
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.241.0.0/30
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-IP-network-query) for the response body.

### Query Autonomous System Number

```
URI: /autnum/<autonomous system number>
Example: http://rdap.restfulwhois.org/.well-known/rdap/autnum/1
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-autnum-query) for the response body.

### Query Help

```
URI: /help
Example: http://rdap.restfulwhois.org/.well-known/rdap/help
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-help) for the response body.

### Query Domain Search

```
URI: /domains?name=<domain search pattern>
Example: http://rdap.restfulwhois.org/.well-known/rdap/domains?name=c*
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-domain-search) for the response body.

### Query Name Server Search

```
URI: /nameservers?name=<nameserver search pattern>
URI: /nameservers?ip=<IP Network search pattern>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?name=n*cn
http://rdap.restfulwhois.org/.well-known/rdap/nameservers?ip=218.241.111.96
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-nameserver-search) for the response body.

### Query Entity Search

```
URI: /entities?fn=<entity name search pattern>
URI: /entities?handle=<entity handle search pattern>

Example:
http://rdap.restfulwhois.org/.well-known/rdap/entities?fn=Jo*n
http://rdap.restfulwhois.org/.well-known/rdap/entities?handle=et*
```
[Click here](https://github.com/cnnic/rdap/wiki/The-response-of-the-entity-search) for the response body.

## Response Code
Response Code         | When
------------- | -------------
200 | Ok
404 | Not found for query
400 | Request uri is invalid, or parameter is invalid
422 | Unsupported search string : more than one '\*' in q, or q starts with '\*', or q is '\*'
415 | Request with invalid media type: 'Accept' header is not 'application/rdap+json'
401 | Unauthorized: authentication failed
403 | Forbidden: the query object is forbidden for this client
405 | Method Not Allowed. Only 'GET' method is allowed
500 | Internal Server Error
301 | Moved Permanently, client should request for the url by 'Location' in Response header
429 | Too Many Requests, client should wait for a moment before query
509 | Bandwidth Limit Exceeded: server is busy, client should try later