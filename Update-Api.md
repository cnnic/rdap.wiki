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
entities | array | N | 
status | array | N | 
remarks | array | N | 
links | array | N | 
lang | string | N | 
customProperties | object | N |    

### Domain
name | type | not empty | desc
---- | ---- | ---- | ----
handle  | string | Y | 
ldhName | string | Y | 
unicodeName | string | N | unicode name of domain. If is ASCII domain then it is the same as ldhName
secureDNS | object | N | 
entities | array | N | 
status | array | N | 
publicIds | array | N | 
remarks | array | N | 
links | array | N | 
port43 | string | N | 
type | string | N | "dnr" for DNR domain, or "arpa" for ARPA domain
networkHandle | string | N | network handle for ARPA domain. This value will be ignored if network not exist.
lang | string | N | 
customProperties | object | N | 