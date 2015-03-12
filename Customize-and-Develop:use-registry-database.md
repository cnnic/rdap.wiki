Registry can modify code to use its own database and schema.   

1. If database is not MYSQL, you should change database driver:   
 * Modify pom.xml, remove mysql dependency. Then add your database dependency.
 * Modify [database configuration](https://github.com/cnnic/rdap/wiki/jdbc.properties)   

1. Modify JAVA code of DAO implementation   
   Modify all DAO implementation JAVA class, such as DomainQueryDaoImpl:
 * Change DAO implementation according to your own database schema.   
 * If you need more properties than default, you can [add your custom properties](https://github.com/cnnic/rdap/wiki/add-custom-properties-values) .   