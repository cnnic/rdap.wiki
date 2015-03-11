## Develop With Eclipse
1. Download and install maven 3.x : [maven download&install](http://maven.apache.org/download.cgi)
1. Fork this project on github, and clone to your workspace. $YOUR_GITHUB_USERNAME is your username.
    ```
    git clone http://github.com/$YOUR_GITHUB_USERNAME/rdap.git
    cd rdap/rdap-service
    mvn eclipse:eclipse -Dwtpversion=1.0
    ```

1. Import the following project to eclipse: 
   ```
      rdap-service 
   ```

## Code Conversion
We follows [Checkstyle](http://checkstyle.sourceforge.net/) conventions. Refer to this [checkstyle.xml](https://raw.githubusercontent.com/cnnic/rdap/master/rdap-service/checkstyle/checkstyle.xml) config file for further detail.
## Generate Java Doc

   ```
      mvn javadoc:javadoc -Dencoding=UTF-8
   ```