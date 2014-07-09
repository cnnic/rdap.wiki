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
    "entitySearchResults": [
        {
            "handle": "et-3", 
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
                        "individual"
                    ], 
                    [
                        "fn", 
                        { }, 
                        "text", 
                        "John"
                    ], 
                    [
                        "email", 
                        { }, 
                        "text", 
                        "john@example.cn"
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
                "technical"
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-3", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-3", 
                    "type": "application/rdap+json"
                }
            ], 
            "status": [
                "active"
            ], 
            "port43": "http://whois.cnnic.cn", 
            "networks": [
                {
                    "handle": "255.255.255.1-v4", 
                    "startAddress": "255.255.255.1", 
                    "endAddress": "255.255.255.1", 
                    "ipVersion": "V4", 
                    "name": "cnnic-1", 
                    "type": "DIRECT ALLOCATION", 
                    "country": "CN", 
                    "parentHandle": "255.255.255/24-v4", 
                    "status": [
                        "active"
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
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/ip/255.255.255.1", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/ip/255.255.255.1", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "port43": "whois.cnnic.cn", 
                    "events": [
                        {
                            "eventAction": "unlocked", 
                            "eventActor": "et-3", 
                            "eventDate": "2014-05-19T17:49:14Z"
                        }
                    ], 
                    "lang": "en"
                }
            ]
        }
    ]
}
```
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
    "entitySearchResults": [
        {
            "handle": "et-1", 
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
                        "individual"
                    ], 
                    [
                        "fn", 
                        { }, 
                        "text", 
                        "Joe"
                    ], 
                    [
                        "adr", 
                        {
                            "type": "work", 
                            "pref": "1"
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
                            "type": "home", 
                            "pref": "2"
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
                            "type": "work", 
                            "pref": "1"
                        }, 
                        "uri", 
                        "tel:+86.01058813179;ext=3179"
                    ], 
                    [
                        "tel", 
                        {
                            "type": "home", 
                            "pref": "2"
                        }, 
                        "uri", 
                        "tel:+86.13511110202;ext=0202"
                    ], 
                    [
                        "email", 
                        { }, 
                        "text", 
                        "Joe@example.cn"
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
                        "work orgnization"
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
                "registrant", 
                "noc"
            ], 
            "publicIds": [
                {
                    "type": "cnnic", 
                    "identifier": "cnnic-1"
                }
            ], 
            "entities": [
                {
                    "handle": "et-5", 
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
                                "Bruce Edward"
                            ], 
                            [
                                "email", 
                                { }, 
                                "text", 
                                "bruce@example.cn"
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
                        "sponsor"
                    ], 
                    "links": [
                        {
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-5", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-5", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "status": [
                        "active"
                    ], 
                    "port43": "http://whois.cnnic.cn"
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
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-1", 
                    "type": "application/rdap+json"
                }
            ], 
            "asEventActor": [
                {
                    "eventAction": "registration", 
                    "eventDate": "2014-05-01T16:18:41Z"
                }
            ], 
            "status": [
                "active"
            ], 
            "port43": "http://whois.cnnic.cn", 
            "autnums": [
                {
                    "handle": "as-1", 
                    "startAutnum": 65536, 
                    "endAutnum": 65536, 
                    "name": "as-1:65536", 
                    "type": "DIRECT ALLOCATION", 
                    "status": [
                        "validated"
                    ], 
                    "country": "CN", 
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
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/autnum/65536", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/autnum/65536", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "events": [
                        {
                            "eventAction": "registration", 
                            "eventActor": "et-4", 
                            "eventDate": "2014-05-28T16:15:14Z"
                        }
                    ], 
                    "port43": "cnnic.cn", 
                    "lang": "en"
                }
            ]
        }, 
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
        }, 
        {
            "handle": "et-3", 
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
                        "individual"
                    ], 
                    [
                        "fn", 
                        { }, 
                        "text", 
                        "John"
                    ], 
                    [
                        "email", 
                        { }, 
                        "text", 
                        "john@example.cn"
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
                "technical"
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-3", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-3", 
                    "type": "application/rdap+json"
                }
            ], 
            "status": [
                "active"
            ], 
            "port43": "http://whois.cnnic.cn", 
            "networks": [
                {
                    "handle": "255.255.255.1-v4", 
                    "startAddress": "255.255.255.1", 
                    "endAddress": "255.255.255.1", 
                    "ipVersion": "V4", 
                    "name": "cnnic-1", 
                    "type": "DIRECT ALLOCATION", 
                    "country": "CN", 
                    "parentHandle": "255.255.255/24-v4", 
                    "status": [
                        "active"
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
                            "value": "http://rdap.restfulwhois.org/.well-known/rdap/ip/255.255.255.1", 
                            "rel": "self", 
                            "href": "http://rdap.restfulwhois.org/.well-known/rdap/ip/255.255.255.1", 
                            "type": "application/rdap+json"
                        }
                    ], 
                    "port43": "whois.cnnic.cn", 
                    "events": [
                        {
                            "eventAction": "unlocked", 
                            "eventActor": "et-3", 
                            "eventDate": "2014-05-19T17:49:14Z"
                        }
                    ], 
                    "lang": "en"
                }
            ]
        }, 
        {
            "handle": "et-4", 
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
                        "individual"
                    ], 
                    [
                        "fn", 
                        { }, 
                        "text", 
                        "Lisa"
                    ], 
                    [
                        "email", 
                        { }, 
                        "text", 
                        "lisa@example.cn"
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
                "administrative"
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-4", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-4", 
                    "type": "application/rdap+json"
                }
            ], 
            "status": [
                "active"
            ], 
            "port43": "http://whois.cnnic.cn"
        }, 
        {
            "handle": "et-5", 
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
                        "Bruce Edward"
                    ], 
                    [
                        "email", 
                        { }, 
                        "text", 
                        "bruce@example.cn"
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
                "sponsor"
            ], 
            "links": [
                {
                    "value": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-5", 
                    "rel": "self", 
                    "href": "http://rdap.restfulwhois.org/.well-known/rdap/entity/et-5", 
                    "type": "application/rdap+json"
                }
            ], 
            "status": [
                "active"
            ], 
            "port43": "http://whois.cnnic.cn"
        }
    ]
}
```