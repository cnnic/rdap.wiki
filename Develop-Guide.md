## With Eclipse
1. Download and install maven 3.x : [maven download&install](http://maven.apache.org/download.cgi)
1. Download project, and init project
    ```
    git clone http://github.com/cnnic/rdap.git
    cd rdap/rdap-webapp
    mvn eclipse:eclipse -Dwtpversion=1.0
    cd ..
    cd rdap-dao-mysql
    mvn eclipse:eclipse
    cd ..
    cd rdap-proxy43
    mvn eclipse:eclipse
    ```

1. Import the following three projects to eclipse: 
   ```
      rdap-webapp 
      rdap-dao-mysql 
      rdap-proxy43
   ```