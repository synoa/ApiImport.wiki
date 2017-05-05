To set store view values you have to set another entity after the product normal product entity, but just set the `_store` and the store view values.

🚨 You can not import store view values for DropDowns and MultipleSelect Fields. [[Why not?|Knowing-Issues#import-i18n-values-for-dropdowns-and-multiple-selects]]🚨 

## Example

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Header/>
   <soapenv:Body>
      <parameters>
         <sessionId>xxxxxxxxxxxxxx</sessionId>
         <entities>
           <complexObjectArray>
             <complexObjectArray>
               <key>_type</key>
               <value>simple</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>sku</key>
               <value>4712</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_attribute_set</key>
               <value>Default</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>name</key>
               <value>Super Awesome Product</value>
             </complexObjectArray>
           </complexObjectArray>
           <!-- BEGIN Store view values -->
           <complexObjectArray>
             <complexObjectArray>
               <key>_store</key>
               <value>de</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>name</key>
               <value>Super Produkt</value>
             </complexObjectArray>
           </complexObjectArray>
           <!-- END Store view values -->
         </entities>
         <entityType>catalog_product</entityType>
         <behavior>replace</behavior>
      </parameters>
   </soapenv:Body>
</soapenv:Envelope>
```