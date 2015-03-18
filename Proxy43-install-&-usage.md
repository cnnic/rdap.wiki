### Install
1. Get executable jar file 'rdap-proxy43-jar-with-dependencies.jar'. 

   There are two methods to get this file:
   * Get from [here](https://github.com/cnnic/rdap/raw/master/rdap-proxy43/build/rdap-proxy43-jar-with-dependencies.jar) for jar builded with JDK7.
   * [Build from source] (https://github.com/cnnic/rdap/wiki/Proxy43-install:build-from-source)
     
2. Copy rdap-proxy43-jar-with-dependencies.jar to proxy43 install directory, and we call it $PROXY43_INSTALL_DIR.

3. Download configuration file "proxy43.properties" from [here](https://raw.githubusercontent.com/cnnic/rdap/master/rdap-proxy43/src/main/resources/proxy43.properties), and copy it to $PROXY43_INSTALL_DIR.   
   **WARN: Must change 'rdapServerBaseUrl' value to your RDAP service URL** in [proxy43.properties](proxy43.properties).   

4. Start up and shutdown. **Must use root user**.
   * Start up
	   
		```
		[in Linux/OS X, open a shell and execute command:]
			cd $PROXY43_INSTALL_DIR		#$PROXY43_INSTALL_DIR must be replaced by real dir
			nohup java -jar rdap-proxy43-jar-with-dependencies.jar start &
		[in Windows, open command prompt window and execute command:]
			cd $PROXY43_INSTALL_DIR		#$PROXY43_INSTALL_DIR must be replaced by real dir
			java -jar rdap-proxy43-jar-with-dependencies.jar start 
		```
   * Test if it is runing ok

     Run jwhois command, in Linux/OS X for example:
	   	```
		whois -h $PROXY43_HOST cnnic.cn     #$PROXY43_HOST must be replaced by real proxy43 host
		```
	It's ok if response contains 'rdapConformance'. 
   * Shutdown
	   
		```
		cd $PROXY43_INSTALL_DIR		#$PROXY43_INSTALL_DIR must be replaced by real dir
		java -jar rdap-proxy43-jar-with-dependencies.jar shutdown
		```
   * Log   
     Log file is $PROXY43_INSTALL_DIR/logs/proxy43.log.   

### Api

[proxy43 api](https://github.com/cnnic/rdap/wiki/Proxy43-Api)