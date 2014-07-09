# API DOC
## Brief Introduction Of Use
### IP Network query
Syntax: ip/<IP address> or ip/<CIDR prefix>/<CIDR length>
For example, the following URL would be used to find information for
   the most specific network containing 218.0.0.3:
http://rdap.restfulwhois.org/.well-known/rdap/ip/218.0.0.3
The following is an example response body for this query:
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
"handle":"218.0.0.3-v4",
"startAddress":"218.0.0.3",
"endAddress":"218.0.0.3",
"ipVersion":"V4",
"name":"cnnic-3",
"type":"DIRECT ALLOCATION",
"country":"CN",
"status":[
"pending update"
],
"port43":"whois.cnnic.cn",
"lang":"en"
}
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