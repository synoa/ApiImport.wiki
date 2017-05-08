Products are related to categories. In the Import you can assign the categories while importing the products.

Provide the data in another entity direct after the the product entity. If you want to relate to multiple categories, each category is a new entity.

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
           <!-- BEGIN Categories -->
           <complexObjectArray>
             <complexObjectArray>
               <key>_root_category</key>
               <value>com</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_category</key>
               <value>62.1014.563.1</value>
             </complexObjectArray>
           </complexObjectArray>
           <complexObjectArray>
             <complexObjectArray>
               <key>_root_category</key>
               <value>com</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_category</key>
               <value>62.1029.1.1/62.1029.650.1</value>
             </complexObjectArray>
           <!-- END Categories -->
           </complexObjectArray>
         </entities>
         <entityType>catalog_product</entityType>
         <behavior>replace</behavior>
      </parameters>
   </soapenv:Body>
</soapenv:Envelope>
```
