we use [Jcard](https://github.com/cnnic/rdap/blob/dev/rdap-service/src/main/java/org/restfulwhois/rdap/core/entity/model/jcard/Jcard.java) to convert VCARD to JSON.  
Jcard convert property by property, using [JcardPropertyConverter](https://github.com/cnnic/rdap/blob/master/rdap-service/src/main/java/org/restfulwhois/rdap/core/entity/model/jcard/JcardPropertyConverter.java).    
If you need to show more vcard information, you can add your custom converter:
* add your own implementation, extending JcardPropertyConverter.  
* registrar this class to Jcard by adding it to converters in Jcard.java.