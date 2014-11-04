     object          |    function      |  URI for test data
-------------  | ------------- | -------------
domain | 	dnr domain query	 | /domain/cnnic.cn <br>/domain/中国互联网络信息中心.中国
	 | rir domain query | 	/domain/111.241.218.in-addr.arpa <br> /domain/111.241.218.in-addr.arpa <br> /domain/F.F.F.F.F.F.F.F.F.F.F.F.F.1.0.0.0.0.0.0.0.0.0.0.0.0.0.3.ip6.arpa
	 | dnr domain search by domain name| /domains?name=xn-*
	 | dnr domain search by ns Ldh name| /domains?nsLdhName=ns1.host*.cn
name server | query | /nameserver/ns1.host.cn <br>/nameserver/ns1.主机.中国
	 | search by name | 	/nameservers?name=ns1*.cn
	 | search by ip | 	/nameservers?ip=218.241.111.96
entity	 | query | 	/entity/et-1
	 | search | 	/entities?handle=et*
as number | 	query 2 byte	 | /autnum/62464
         | 	query 4 byte	 | /autnum/167295
ip	 | v4 | 	/ip/218.241.111.1
	 | v6	 | /ip/3000:0DB8:0000:0000:0000:0000:1428:0000
help	 | query | 	/help