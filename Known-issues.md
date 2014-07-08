Title         | Expected response     | Real response    |  example
------------- | ------------- | ------------- | -------------
Uri is longer than Web container configuration  | 400,Json error msg | 400,Html error msg |
Uri contains null byte \x00  | 400,Json error msg | 400, empty body | domain/cnnic\x00
Uri contains single '%',not valid UTF-8 encoding  | 400,Json error msg | 400, empty body | domain/cnnic%
Uri contains '%' following with one word,not valid UTF-8 encoding  | 400,Json error msg | 400, empty body | domain/cnnic%a
Uri contains '\'  | 400,Json error msg | 400, empty body | domain/cnnic\
