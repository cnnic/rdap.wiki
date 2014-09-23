### Install
1. Get executable jar file 'rdap-proxy43-jar-with-dependencies.jar'. 

   There are two methods to get this file:
   * Get from [here](https://github.com/cnnic/rdap/raw/dev/rdap-proxy43/build/rdap-proxy43-jar-with-dependencies.jar) for jar builded with JDK6.
   * Build from source (skip the following 3 steps if you have build rdap-webapp already)
      *  [Install maven3] (http://maven.apache.org/download.cgi#Installation) or higer version
      *  Make a dir used to download source code and build, which is called 'WORK_DIR'
      *  [Download source zip file](https://github.com/cnnic/rdap/archive/master.zip), unzip it to $WORK_DIR
      *  Build project:
		```
		[in Linux/OS X, open a shell and execute command:]
			cd $WORK_DIR/rdap-master/rdap-proxy43	# $WORK_DIR must be replaced by real dir
			mvn package -Dmaven.test.skip=true	# mvn must in system variable.
		[in Windows7 or Windows8, open command prompt window and execute command:]
			cd $WORK_DIR/rdap-master/rdap-proxy43	# $WORK_DIR must be replaced by real dir
			mvn.bat package -Dmaven.test.skip=true  # mvn.bat must in system variable
		(target/rdap-proxy43-jar-with-dependencies.jar  is the result file)
	
		```
2. Copy rdap-proxy43-jar-with-dependencies.jar to a dir to run proxy43, and we call it $PROXY43_INSTALL_DIR.

3. Download configuration file "proxy43.properties" from [here](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/src/main/resources/proxy43.properties), and copy it to $PROXY43_INSTALL_DIR.

   You can edit this file, and change "rdapServerBaseUrl" to other existing RDAP service URL.
   ``` 
      #rdapServerBaseUrl
      rdapServerBaseUrl=http://rdap.restfulwhois.org/
      #service port
      servicePort=43
      #manage port,userd for shutdown server
      managePort=9999
      #minSecondsAccessInterval,in milliseconds. For unlimit, set this to -1.
      minSecondsAccessInterval=1000
      #text formater:
      responseFormater=org.restfulwhois.rdap.port43.service.format.TextFormater
   ``` 
4. Start up
   * Start up tomcat
	   
		```
		[in Linux/OS X, open a shell and execute command:]
			cd $PROXY43_INSTALL_DIR		#$PROXY43_INSTALL_DIR must be replaced by real dir
			nohup java -jar rdap-proxy43-jar-with-dependencies.jar start &
		[in Windows, open command prompt window and execute command:]
			cd $PROXY43_INSTALL_DIR		#$PROXY43_INSTALL_DIR must be replaced by real dir
			java -jar rdap-proxy43-jar-with-dependencies.jar shutdown 
		```

   * Test if it is runing ok
	   	```
		whois -h localhost cnnic.cn
		```
	It's ok if response contains 'rdapConformance'. 

### Usage

TBD