The server package is used to startup a server using 43 port. 
![server package diagram](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/doc/design/org.rdap.port43.server.png)

The command package is used to parse and handle command.
![command package diagram](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/doc/design/org.rdap.port43.service.command.png)

The format package is used to format JSON response from RDAP server to text format, and also can display response in original JSON format.

![format package diagram](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/doc/design/org.rdap.port43.service.format.png)

The service package contains proxy43 service and a connection control service. 
![service package diagram](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/doc/design/org.rdap.port43.service.png)

util package.
![util package diagram](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/doc/design/org.rdap.port43.util.png)