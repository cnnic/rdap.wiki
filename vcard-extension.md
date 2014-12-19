we use [Jcard](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/main/java/org/restfulwhois/rdap/core/entity/model/jcard/Jcard.java) to convert vcard to JSON.  
Jcard convert property by property, using [JcardPropertyConverter](https://github.com/cnnic/rdap/blob/master/rdap-webapp/src/main/java/org/restfulwhois/rdap/core/entity/model/jcard/JcardPropertyConverter.java). If you need to show more vcard information, you can:
* add your own subclass of JcardPropertyConverter.  
* registrar this class to Jcard by adding it to converters in Jcard class.