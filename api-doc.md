# API DOC
## Brief Introduction Of Use
### Query Resource-Entity
```
Syntax: entity/<handle>
The following URL would be used to find information for the entity associated with handle et-1:
http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
The following is the response body for the query:
{
"rdapConformance":[
"rdap_level_0"
],
"notices":[
{
"title":"the notices for response",
"description":[
"Service subject to The Registry of the CNNIC.",
"Copyright (c) 2020 CNNIC"
],
"links":[
{
"value":"http://rdap.cnnic.cn",
"rel":"self",
"href":"http://rdap.cnnic.cn",
"hreflang":[
"en"
],
"title":[
"the title of the notice"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"handle":"et-1",
"vcardArray":[
"vcard",
[
[
"version",
{
},
"text",
"4.0"
],
[
"kind",
{
},
"text",
"individual"
],
[
"fn",
{
},
"text",
"Joe"
],
[
"adr",
{
"type":"work",
"pref":"1"
},
"text",
[
"1010",
"Building 1010",
"South 4th Street",
"beijing",
"BJ",
"100190",
"CN"
]
],
[
"adr",
{
"type":"home",
"pref":"2"
},
"text",
[
"1011",
"Building 058",
"First Street",
"beijing",
"BJ",
"100120",
"CN"
]
],
[
"tel",
{
"type":"work",
"pref":"1"
},
"uri",
"tel:+86.01058813179;ext=3179"
],
[
"tel",
{
"type":"home",
"pref":"2"
},
"uri",
"tel:+86.13511110202;ext=0202"
],
[
"email",
{
},
"text",
"Joe@example.cn"
],
[
"title",
{
},
"text",
"Research Scientist"
],
[
"org",
{
},
"text",
"work orgnization"
],
[
"url",
{
},
"uri",
"http://example.cn"
]
]
],
"roles":[
"registrant",
"noc"
],
"publicIds":[
{
"type":"cnnic",
"identifier":"cnnic-1"
}
],
"entities":[
{
"handle":"et-5",
"vcardArray":[
"vcard",
[
[
"version",
{
},
"text",
"4.0"
],
[
"kind",
{
},
"text",
"org"
],
[
"fn",
{
},
"text",
"Bruce Edward"
],
[
"email",
{
},
"text",
"bruce@example.cn"
],
[
"title",
{
},
"text",
"Research Scientist"
],
[
"org",
{
},
"text",
"example"
],
[
"url",
{
},
"uri",
"http://example.cn"
]
]
],
"roles":[
"sponsor"
],
"status":[
"active"
],
"port43":"http://whois.cnnic.cn"
}
],
"remarks":[
{
"title":"the remarks title",
"description":[
"remarks_description"
],
"links":[
{
"value":"https://rdap1.cnnic.cn/",
"rel":"self",
"href":"https://rdap1.cnnic.cn/",
"hreflang":[
"en"
],
"title":[
"link title"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"asEventActor":[
{
"eventAction":"registration",
"eventDate":"2014-05-01T16:18:41Z"
}
],
"status":[
"active"
],
"port43":"http://whois.cnnic.cn",
"autnums":[
{
"handle":"as-1",
"startAutnum":65536,
"endAutnum":65536,
"name":"as-1:65536",
"type":"DIRECT ALLOCATION",
"status":[
"validated"
],
"country":"CN",
"remarks":[
{
"title":"the remarks title",
"description":[
"remarks_description"
],
"links":[
{
"value":"https://rdap1.cnnic.cn/",
"rel":"self",
"href":"https://rdap1.cnnic.cn/",
"hreflang":[
"en"
],
"title":[
"link title"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"events":[
{
"eventAction":"registration",
"eventActor":"et-4",
"eventDate":"2014-05-28T16:15:14Z"
}
],
"port43":"cnnic.cn",
"lang":"en"
}
]
}

```

### Query Resource-Nameserver

```
Syntax: nameserver/<name server name>
The following URL would be used to find information for the ns1.host.cn name server:
http://rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn
The following is the response body for the query:
{
"rdapConformance":[
"rdap_level_0"
],
"notices":[
{
"title":"the notices for response",
"description":[
"Service subject to The Registry of the CNNIC.",
"Copyright (c) 2020 CNNIC"
],
"links":[
{
"value":"http://rdap.cnnic.cn",
"rel":"self",
"href":"http://rdap.cnnic.cn",
"hreflang":[
"en"
],
"title":[
"the title of the notice"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"handle":"ns-2",
"ldhName":"ns1.host.cn",
"unicodeName":"ns1.host.cn",
"status":[
"active"
],
"ipAddresses":{
"v4":[
"218.241.111.96"
]
},
"port43":"whois.host.cn",
"lang":"en"
}
```
### Query Resource-Domain

```
Syntax: domain/<domain name>
The following URL would be used to find information for the cnnic.cn domain name:
http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn
The following is the response body for the query:
{
"rdapConformance":[
"rdap_level_0"
],
"notices":[
{
"title":"the notices for response",
"description":[
"Service subject to The Registry of the CNNIC.",
"Copyright (c) 2020 CNNIC"
],
"links":[
{
"value":"http://rdap.cnnic.cn",
"rel":"self",
"href":"http://rdap.cnnic.cn",
"hreflang":[
"en"
],
"title":[
"the title of the notice"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"handle":"dt-2",
"ldhName":"cnnic.cn",
"unicodeName":"cnnic.cn",
"nameServers":[
{
"handle":"ns-1",
"ldhName":"xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s",
"unicodeName":"主机1.测试.中国",
"status":[
"delete prohibited"
],
"ipAddresses":{
"v4":[
"218.241.111.96"
]
},
"remarks":[
{
"title":"the remarks title",
"description":[
"remarks_description"
],
"links":[
{
"value":"https://rdap1.cnnic.cn/",
"rel":"self",
"href":"https://rdap1.cnnic.cn/",
"hreflang":[
"en"
],
"title":[
"link title"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"port43":"whois.主机1.测试.中国",
"events":[
{
"eventAction":"last changed",
"eventActor":"et-5",
"eventDate":"2014-06-12T17:23:46Z"
}
],
"lang":"en"
},
{
"handle":"ns-2",
"ldhName":"ns1.host.cn",
"unicodeName":"ns1.host.cn",
"status":[
"active"
],
"ipAddresses":{
"v4":[
"218.241.111.96"
]
},
"port43":"whois.host.cn",
"lang":"en"
}
],
"secureDNS":{
"zoneSigned":true,
"delegationSigned":true,
"maxSigLife":7200,
"dsData":[
{
"keyTag":12343,
"algorithm":2,
"digest":"49FD46E6C4B45C55D4AQ",
"digestType":1
}
],
"keyData":[
{
"flags":256,
"protocol":2,
"publicKey":"AQPJ////5Q==",
"algorithm":1
}
]
},
"entities":[
{
"handle":"et-2",
"vcardArray":[
"vcard",
[
[
"version",
{
},
"text",
"4.0"
],
[
"kind",
{
},
"text",
"org"
],
[
"fn",
{
},
"text",
"Grace Smith"
],
[
"email",
{
},
"text",
"grace@example.cn"
],
[
"title",
{
},
"text",
"Research Scientist"
],
[
"org",
{
},
"text",
"example"
],
[
"url",
{
},
"uri",
"http://example.cn"
]
]
],
"roles":[
"billing"
],
"events":[
{
"eventAction":"registration",
"eventActor":"et-1",
"eventDate":"2014-05-01T16:18:41Z"
}
],
"status":[
"delete prohibited"
],
"port43":"http://whois.cnnic.cn"
}
],
"status":[
"active"
],
"publicIds":[
{
"type":"IANA",
"identifier":"IANA-1"
}
],
"remarks":[
{
"title":"the remarks title",
"description":[
"remarks_description"
],
"links":[
{
"value":"https://rdap1.cnnic.cn/",
"rel":"self",
"href":"https://rdap1.cnnic.cn/",
"hreflang":[
"en"
],
"title":[
"link title"
],
"media":"screen",
"type":"application/rdap+json"
}
]
}
],
"port43":"whois.example.cn",
"events":[
{
"eventAction":"last changed",
"eventActor":"et-2",
"eventDate":"2014-05-19T16:18:59Z"
}
],
"lang":"en"
}
```
### Query Resource-IP Network
### Query Resource-Autonomous System Number
### Query Resource-Help
### Query Resource-Domain Search
### Query Resource-Name Server Search
### Query Resource-Entity Search
Query Resource         | Path Segment Specification   |  Response
------------- | -------------  | -------------
Entity | [Section 3.1.5 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.5) | [Section 6.1 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.1)
Nameserver | [Section 3.1.4 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.4) | [Section 6.2 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.2)
Domain | [Section 3.1.3 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.3) | [Section 6.3 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.3)
IP Network | [Section 3.1.2 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.2) | [Section 6.4 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.4)
Autonomous System Number | [Section 3.1.1 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.1) | [Section 6.5 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.5)
Help | [Section 3.1.6 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.6) | [Section 8 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-8)
Domain Search | [Section 3.2.1 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.2.1) | [Section 9 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-9)
Name Server Search | [Section 3.2.2 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.2.2) | [Section 9 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-9)
Entity Search | [Section 3.2.3 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.2.3) | [Section 9 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-9)

Query Resource         | Example   
------------- | -------------  
Entity | http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1
Nameserver |  http://rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn
Domain | http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn
IP Network | http://rdap.restfulwhois.org/.well-known/rdap/ip/218.0.0.3
  | http://rdap.restfulwhois.org/.well-known/rdap/ip/218.241.0.0/30
Autonomous System Number | http://rdap.restfulwhois.org/.well-known/rdap/autnum/1
Help | http://rdap.restfulwhois.org/.well-known/rdap/help
Domain Search | http://rdap.restfulwhois.org/.well-known/rdap/domains?name=c*
Name Server Search | http://rdap.restfulwhois.org/.well-known/rdap/nameservers?name=n*cn
  | http://rdap.restfulwhois.org/.well-known/rdap/nameservers?ip=218.241.111.96
Entity Search | http://rdap.restfulwhois.org/.well-known/rdap/entities?handle=et*
      | http://rdap.restfulwhois.org/.well-known/rdap/entities?fn=Jo*n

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