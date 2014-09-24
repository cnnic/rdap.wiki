## Brief Introduction Of Use
* Only support jwhois client
* Response is JSON formatted

Usage:

```
whois [type] [parameter]

    type: query type. Values are: ""(empty), nameserver, entity, as, domains, nameservers, entities.

    parameter: query parameter.
```

## Detail Api
### Query IP

```
whois {IP}
    type: empty
    parameter: IP address
```
examples:
```
    whois 218.241.111.44
    whois 218.241.111.44/8
    whois 3000:0DB8:0000:0000:0000:0000:1428:0000/128
```
### Query domain

```
whois {domain name}
    type: empty
    parameter: domain name, not IP formatted
```
examples:
```
    whois cnnic.cn
```