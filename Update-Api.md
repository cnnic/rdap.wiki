##  Introduction Of Use
* All Update API prefix: /u/
* Content type must be 'application/rdap+json' or 'application/json', in 'Content-Type' header.
* URI and parameters must be encoded in UTF-8.
* Unknown parameters will be ignored.
* Support IP authentication: request from out of IP white list is not allowed.
* Request and Response body is in JSON format. See 'Response Code' section for Response code.   
 
### common request format   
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

## Api
### Query Entity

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