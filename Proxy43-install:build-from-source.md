Build from source   
skip the following 3 steps if you have build rdap-webapp already   
*  [Install maven3] (http://maven.apache.org/download.cgi#Installation) or higer version
*  Make a dir used to download source code and build, which is called 'WORK_DIR'
*  [Download source zip file](https://github.com/cnnic/rdap/archive/master.zip), remame to rdap.zip, unzip it to $WORK_DIR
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
