### Install
1. Get executable jar file 'rdap-proxy43-jar-with-dependencies.jar'. 

   There are two methods to get this file:
   * Get from [here](https://github.com/cnnic/rdap/raw/dev/rdap-proxy43/build/rdap-proxy43-jar-with-dependencies.jar) for jar builded with JDK7.
   * Build from source (skip the following 3 steps if you have build rdap-webapp already)
      *  [Install maven3] (http://maven.apache.org/download.cgi#Installation) or higer version
      *  Make a dir used to download source code and build, which is called 'WORK_DIR'
      *  [Download source zip file](https://github.com/cnnic/rdap/archive/dev.zip), remame to rdap.zip, unzip it to $WORK_DIR
      *  Build project:
		```
		[in Linux/OS X, open a shell and execute command:]
			cd $WORK_DIR/rdap/rdap-proxy43	# $WORK_DIR must be replaced by real dir
			mvn package -Dmaven.test.skip=true	# mvn must in system variable.
		[in Windows7 or Windows8, open command prompt window and execute command:]
			cd $WORK_DIR/rdap/rdap-proxy43	# $WORK_DIR must be replaced by real dir
			mvn.bat package -Dmaven.test.skip=true  # mvn.bat must in system variable
		(target/rdap-proxy43-jar-with-dependencies.jar  is the result file)
	
		```
2. Copy rdap-proxy43-jar-with-dependencies.jar to proxy43 install directory, and we call it $PROXY43_INSTALL_DIR.

3. Download configuration file "proxy43.properties" from [here](https://raw.githubusercontent.com/cnnic/rdap/dev/rdap-proxy43/src/main/resources/proxy43.properties), and copy it to $PROXY43_INSTALL_DIR.

   You can edit this file for production use, see [here](proxy43.properties)

4. Start up. **Must use root user**.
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

### Usage

[proxy43 api](https://github.com/cnnic/rdap/wiki/Proxy43-Api)