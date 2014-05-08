## With Eclipse
1. Download and install maven 3.0. maven site : [maven.apache.org](http://maven.apache.org)
1. Download project, and init project
    ```
    git clone http://github.com/cnnic/rdap.git
    cd rdap/rdap
    mvn clean package
    cd rdap-webapp
    mvn eclipse:eclipse -Dwtpversion=1.0
    cd rdap-dao-mysql
    mvn eclipse:eclipse
    cd rdap-proxy43
    mvn eclipse:eclipse
    ```

1. Import three projects to eclipse: rdap-webapp rdap-dao-mysql rdap-proxy43