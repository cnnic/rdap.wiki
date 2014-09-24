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
### Search domain by domain name
```
whois domains {domain name search pattern}
    type: domains
    parameter: domain name search pattern
```
examples:
```
    whois domains cnnic*.cn
```
### Search domain by domain's nameserver name
```
whois domains nsLdhName={nameserver name search pattern}
    type: domains
    parameter: nameserver name search pattern
```
examples:
```
    whois domains nsLdhName=ns.cnnic*.cn
```
### Search domain by IP of domain's nameserver
```
whois domains nsIp={IP}
    type: domains
    parameter: IP of domain's nameserver
```
examples:
```
    whois domains nsIp=218.241.111.44
```