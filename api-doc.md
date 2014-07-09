# API DOC
# Response Code
Response Code         | When
------------- | -------------
200 | Ok
404 | Not found
400 | Request uri is invalid, or parameter is invalid
422 | Unsupported search string : more than one '*' in q; q starts with '*'; q is '*'
415 | Request With invalid media type:'Accept' header is not 'application/rdap+json'
401 | Unauthorized
403 | Forbidden
403 | Forbidden
403 | Forbidden
