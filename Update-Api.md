##  Introduction Of Use
* All Update API prefix: /u/
* Content type must be 'application/rdap+json' or 'application/json', in 'Content-Type' header.
* URI and parameters must be encoded in UTF-8.
* Unknown parameters will be ignored.
* Support IP authentication: request from out of IP white list is not allowed.
* Request and Response body is in JSON format. See 'Response Code' section for Response code.  
* The max length for 'handle' value is 100. All others length is 255 if not specified in the following tables.
 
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

name | type | length/range | not empty | desc
---- | ---- | ---- | ----| ---- 
handle  | string | 1-100 | Y | registry-unique identifiers that used to specifically reference an object.
entities | array |  | N | arrays of inner-entity item
status | array | | N | status array, each status length must be [0-20]. eg:  [“validated”,”redacted”]
remarks | array |  | N | arrays of remark item
links | array |  | N | arrays of link item
lang | string | 0-64 | N | Language Identifier, eg: "en"
port43 | string | 0-4096 | N | Port 43 WHOIS Server
customProperties | object |  | N | eg: {"customKey1":"value1","customKey2":"value2" }   

#### inner-entity   

name | type | length/range  | not empty | desc
---- | ---- | ---- | ----| ----
handle  | string | 1-100 | Y | entity handle. Non-exist handle will be ignored.
roles | array | |  N | eg: [“registrant”, “administror”]   

#### remark or notice   

name | type | not empty | desc
---- | ---- | ---- | ----
title | string | Y | title of the object
description | array | N | each description length must be [0-255]
links | array | N | arrays of link item

#### link   

name | type | not empty | desc
---- | ---- | ---- | ----
value | string | Y | eg: "http://example.com/context_uri"
rel | string | N | eg: "self"
href | string | N | eg: "http://example.com/target_uri"
hreflang | array | N | eg: [ "en", "ch" ]
title | string | N | 
media | string | N | eg: "screen"
type | string | N | eg: "application/json"

#### publicId

name | type | not empty | desc
---- | ---- | ---- | ----
type | string | N | a string denoting the type of public identifier
identifier | string | N | a public identifier of the type denoted by 'type'

#### event

name | type | not empty | desc
---- | ---- | ---- | ----
eventAction | string | Y | a string denoting the reason for the event
eventActor | string | N | denoting the actor responsible for the event
eventDate | string | N | UTC date time.   format must be like: 2015-01-01T01:01:01Z
links | array |  | N | arrays of link item

### Domain
name | type | not empty | desc
---- | ---- | ---- | ----
ldhName | string | Y | puny name of domain
unicodeName | string | N | unicode name of domain. If is ASCII domain then it is the same as ldhName
secureDNS | object | N | 
publicIds | array | N | arrays of publicId, eg: [{"type":"IANA Registrar ID", "identifier":"1"}]   
type | string | N | "dnr" for DNR domain, or "arpa" for ARPA domain
networkHandle | string | N | network handle for ARPA domain. This value will be ignored if network not exist.

### Nameserver
### Entity
### Network
### As number