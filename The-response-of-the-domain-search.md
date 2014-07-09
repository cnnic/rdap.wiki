```
{
    "rdapConformance": [
        "rdap_level_0"
    ], 
    "notices": [
        {
            "title": "the notices for response", 
            "description": [
                "Service subject to The Registry of the CNNIC.", 
                "Copyright (c) 2020 CNNIC"
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                    "hreflang": [
                        "en"
                    ], 
                    "title": [
                        "the title of the notice"
                    ], 
                    "media": "screen", 
                    "type": "application/rdap+json"
                }
            ]
        }
    ], 
    "domainSearchResults": [
        {
            "handle": "dt-2", 
            "ldhName": "cnnic.cn", 
            "unicodeName": "cnnic.cn", 
            "nameServers": [
                {
                    "handle": "ns-1", 
                    "ldhName": "xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s", 
                    "unicodeName": "主机1.测试.中国", 
                    "status": [
                        "delete prohibited"
                    ], 
                    "ipAddresses": {
                        "v4": [
                            "218.241.111.96"
                        ]
                    }, 
                    "remarks": [
                        {
                            "title": "the remarks title", 
                            "description": [
                                "remarks_description"
                            ], 
                            "links": [
                                {
                                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                                    "rel": "self", 
                                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                                    "hreflang": [
                                        "en"
                                    ], 
                                    "title": [
                                        "link title"
                                    ], 
                                    "media": "screen", 
                                    "type": "application/rdap+json"
                                }
                            ]
                        }
                    ], 
                    "links": [
                        {
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/nameserver/xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/nameserver/xn--1-dr6av31f.xn--0zwm56d.xn--fiqs8s", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "port43": "whois.主机1.测试.中国", 
                    "events": [
                        {
                            "eventAction": "last changed", 
                            "eventActor": "et-5", 
                            "eventDate": "2014-06-12T17:23:46Z"
                        }
                    ], 
                    "lang": "en"
                }, 
                {
                    "handle": "ns-2", 
                    "ldhName": "ns1.host.cn", 
                    "unicodeName": "ns1.host.cn", 
                    "status": [
                        "active"
                    ], 
                    "ipAddresses": {
                        "v4": [
                            "218.241.111.96"
                        ]
                    }, 
                    "links": [
                        {
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "port43": "whois.host.cn", 
                    "lang": "en"
                }
            ], 
            "secureDNS": {
                "zoneSigned": true, 
                "delegationSigned": true, 
                "maxSigLife": 7200, 
                "dsData": [
                    {
                        "keyTag": 12343, 
                        "algorithm": 2, 
                        "digest": "49FD46E6C4B45C55D4AQ", 
                        "digestType": 1
                    }
                ], 
                "keyData": [
                    {
                        "flags": 256, 
                        "protocol": 2, 
                        "publicKey": "AQPJ////5Q==", 
                        "algorithm": 1
                    }
                ]
            }, 
            "entities": [
                {
                    "handle": "et-2", 
                    "vcardArray": [
                        "vcard", 
                        [
                            [
                                "version", 
                                { }, 
                                "text", 
                                "4.0"
                            ], 
                            [
                                "kind", 
                                { }, 
                                "text", 
                                "org"
                            ], 
                            [
                                "fn", 
                                { }, 
                                "text", 
                                "Grace Smith"
                            ], 
                            [
                                "email", 
                                { }, 
                                "text", 
                                "grace@example.cn"
                            ], 
                            [
                                "title", 
                                { }, 
                                "text", 
                                "Research Scientist"
                            ], 
                            [
                                "org", 
                                { }, 
                                "text", 
                                "example"
                            ], 
                            [
                                "url", 
                                { }, 
                                "uri", 
                                "http://example.cn"
                            ], 
                            [
                                "lang", 
                                { }, 
                                "language-tag", 
                                "en"
                            ]
                        ]
                    ], 
                    "roles": [
                        "billing"
                    ], 
                    "links": [
                        {
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-2", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-2", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "events": [
                        {
                            "eventAction": "registration", 
                            "eventActor": "et-1", 
                            "eventDate": "2014-05-01T16:18:41Z"
                        }
                    ], 
                    "status": [
                        "delete prohibited"
                    ], 
                    "port43": "http://whois.cnnic.cn"
                }
            ], 
            "status": [
                "active"
            ], 
            "publicIds": [
                {
                    "type": "IANA", 
                    "identifier": "IANA-1"
                }
            ], 
            "remarks": [
                {
                    "title": "the remarks title", 
                    "description": [
                        "remarks_description"
                    ], 
                    "links": [
                        {
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/", 
                            "hreflang": [
                                "en"
                            ], 
                            "title": [
                                "link title"
                            ], 
                            "media": "screen", 
                            "type": "application/rdap+json"
                        }
                    ]
                }
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn", 
                    "type": "application/rdap+json"
                }
            ], 
            "port43": "whois.example.cn", 
            "events": [
                {
                    "eventAction": "last changed", 
                    "eventActor": "et-2", 
                    "eventDate": "2014-05-19T16:18:59Z"
                }
            ], 
            "lang": "en"
        }
    ]
}
```