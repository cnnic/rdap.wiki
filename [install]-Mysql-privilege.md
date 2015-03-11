The rdap user must has database/table/index privilege.   
 * CREATE
 * DROP
 * SELECT
 * INSERT
 * UPDATE
 * DELETE
 * INDEX
 * ALTER

You can execute following command to get these privilege:   
('$MYSQL_PASSWORD' must be replaced by custom username and password)    
```
GRANT ALL PRIVILEGES ON *.* TO 'rdap'@'%' IDENTIFIED BY '$MYSQL_PASSWORD';
FLUSH PRIVILEGES;
```   

For Mysql privilege please ref [here](http://dev.mysql.com/doc/refman/5.1/en/grant.html).