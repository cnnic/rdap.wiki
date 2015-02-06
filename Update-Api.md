##  Introduction Of Use
* All Update API prefix: /u/
* Content type must be 'application/rdap+json' or 'application/json', in 'Content-Type' header.
* URI and parameters must be encoded in UTF-8.
* Unknown parameters will be ignored.
* Support IP authentication: request from out of IP white list is not allowed.
* Request and Response body is in JSON format. See 'Response Code' section for Response code.   
 
## common request format   
#### create
* HTTP METHOD : POST
* URI : /u/{objectType}   
   objectType：domain、nameserver、ip、autnum、entity
* CONTENT TYPE : 'application/rdap+json' or 'application/json'
* BODY : JSON formatted. JSON key: 
  * properties in draft
  * custom properties:
"customProperties":{
       "customKey1":"value1",
       "customKey2":"value2"
}   

#### update
* HTTP METHOD : PUT
* URI : /u/{objectType}/{handle}   
   handle：object handle
* CONTENT TYPE : 'application/rdap+json' or 'application/json'
* BODY : same with 'create'   

#### delete
* HTTP METHOD : DELETE
* URI : /u/{objectType}/{handle}   
   handle：object handle

## create/update body parameter
### Common parameter   
All update API can has these parameters:   

name | type | not empty | desc
---- | ---- | ---- | ----
handle  | string | Y | registry-unique identifiers that used to specifically reference an object.
entities | array | N | entities ids and roles, eg: [{ “handle”:” handle” ： “roles”:[“registrant”, “admnistror”] ]
status | array | N | status array, eg:  [“validated”,”redacted”]
remarks | array | N | remark array, eg:
links | array | N | signify links to other resources
lang | string | N | Language Identifier, eg: "en"
port43 | string | N | Port 43 WHOIS Server
customProperties | object | N | eg: {"customKey1":"value1","customKey2":"value2" }      

### Domain
name | type | not empty | desc
---- | ---- | ---- | ----
ldhName | string | Y | puny name of domain
unicodeName | string | N | unicode name of domain. If is ASCII domain then it is the same as ldhName
secureDNS | object | N | 
publicIds | array | N | maps a public identifier to an object class, eg: [{"type":"IANA Registrar ID", "identifier":"1"}]   
type | string | N | "dnr" for DNR domain, or "arpa" for ARPA domain
networkHandle | string | N | network handle for ARPA domain. This value will be ignored if network not exist.