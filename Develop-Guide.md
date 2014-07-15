## Develop With Eclipse
1. Download and install maven 3.x : [maven download&install](http://maven.apache.org/download.cgi)
1. Download project, and init project
    ```
    git clone http://github.com/cnnic/rdap.git
    cd rdap/rdap-webapp
    mvn eclipse:eclipse -Dwtpversion=1.0
    ```

1. Import the following project to eclipse: 
   ```
      rdap-webapp 
   ```

## Generate Java Doc

   ```
      mvn javadoc:javadoc -Dencoding=UTF-8
   ```