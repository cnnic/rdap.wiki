     object          |    function      |  URI for test data
-------------  | ------------- | -------------
domain | 	dnr domain query	 | rdap.restfulwhois.org/.well-known/rdap/domain/cnnic.cn <br>rdap.restfulwhois.org/.well-known/rdap/domain/中国互联网络信息中心.中国
	 | rir domain query | 	rdap.restfulwhois.org/.well-known/rdap/domain/111.241.218.in-addr.arpa
	 | dnr domain search | rdap.restfulwhois.org/.well-known/rdap/domains?name=xn-*
name server | query | rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.host.cn <br>rdap.restfulwhois.org/.well-known/rdap/nameserver/ns1.主机.中国
	 | search by name | 	rdap.restfulwhois.org/.well-known/rdap/nameservers?name=ns1*.cn
	 | search by ip | 	rdap.restfulwhois.org/.well-known/rdap/nameservers?ip=218.241.111.96
entity	 | query | 	rdap.restfulwhois.org/.well-known/rdap/entity/et-1
	 | search | 	rdap.restfulwhois.org/.well-known/rdap/entities?handle=et*
as number | 	query 2 byte	 | rdap.restfulwhois.org/.well-known/rdap/autnum/62464
         | 	query 4 byte	 | rdap.restfulwhois.org/.well-known/rdap/autnum/167295
ip	 | v4 | 	rdap.restfulwhois.org/.well-known/rdap/ip/218.241.111.1
	 | v6	 | rdap.restfulwhois.org/.well-known/rdap/ip/3000:0DB8:0000:0000:0000:0000:1428:0000
help	 | query | 	rdap.restfulwhois.org/.well-known/rdap/help