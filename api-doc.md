# API DOC
## Brief Introduction Of Use
Query Resource         | Path Segment Specification   |  The Response
------------- | -------------  | -------------
IP Network | [Section 3.1.1 of the draft-ietf-weirds-rdap-query-10](http://tools.ietf.org/html/draft-ietf-weirds-rdap-query-10#section-3.1.1) | [Section 6.4 of the draft-ietf-weirds-json-response-07](http://tools.ietf.org/html/draft-ietf-weirds-json-response-07#section-6.4)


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