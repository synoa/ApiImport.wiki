We have an attribute called `multi_select_test` and want to import the options `Option 2` and `Option 5` 

🚨  **We have to define the field `sku` again in next entity 🚨 

If the field `sku` is missing only one value will be imported

## Example

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Header/>
   <soapenv:Body>
      <parameters>
         <sessionId>330e04a8b028a910a647996bdbb4fb26</sessionId>
         <entities>
           <!--Zero or more repetitions:-->
           <complexObjectArray>
             <complexObjectArray>
               <key>_type</key>
               <value>simple</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>sku</key>
               <value>4712</value>
             </complexObjectArray>
...
             <complexObjectArray>
               <key>multiselect_test</key>
               <value>Option 2</value>
             </complexObjectArray>
           </complexObjectArray>
           <complexObjectArray>
             <complexObjectArray>
               <key>sku</key>
             </complexObjectArray>
             <complexObjectArray>
               <key>multiselect_test</key>
               <value>Option 5</value>
             </complexObjectArray>
           </complexObjectArray>
         </entities>
         <entityType>catalog_product</entityType>
         <behavior>replace</behavior>
      </parameters>
   </soapenv:Body>
</soapenv:Envelope>
```