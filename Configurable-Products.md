# What are configurable Products

Configurable Products are products which can not be ordered. An configurable product is an Parent Product for multiple simple Products. If you have a T-Shirt in colors red and blue you can create a Attribute color with two options red and blue. Than you create two simple products one with color blue and the other with red. Now you can create a third product which is configurable. You select which attributes should be configurable (color in this case) and which simple products belong to the configurable product. The configurable product will not have the attribute color. In the shop you can hide the simple products and show only the configurable. The user will see the configurable with a select to choose the color. If the user orders an simple product will be ordered depending on his choose of color.

## Why multiple simple products?

You can manage the stocks of your products with Magento, so you need to create the simple products and every simple product will have his own stock. If the blue shirt will be out of stock the option could not be selected any more by an user.

# How to import configurable Products

You have to provide simple products and the configurable product in one soap request to avoid errors while importing. Also you have to provide the relation in extra entities with 

| Field | Description |
| --- | --- |
| `_super_products_sku` | The `sku` of the child |
| `_super_attribute_code` | The `attribute_code` in magento which is configurable |
| `_super_attribute_option` | The option which defines the simple product |

# Example

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
   <soapenv:Header/>
   <soapenv:Body>
      <parameters>
         <sessionId>xxxxxxxxxxxxxx</sessionId>
         <entities>
           <!-- First simple product Shirt blue -->
           <complexObjectArray>
             <complexObjectArray>
               <key>_type</key>
               <value>simple</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>sku</key>
               <value>4711</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>name</key>
               <value>Blue Shirt</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>color</key>
               <value>blue</value>
             </complexObjectArray>
           </complexObjectArray>
           <!-- Second simple product Shirt red -->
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
               <key>name</key>
               <value>Red Shirt</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>color</key>
               <value>red</value>
             </complexObjectArray>
           </complexObjectArray>
           <!-- Configurable product -->
           <complexObjectArray>
             <complexObjectArray>
               <key>_type</key>
               <value>configurable</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>sku</key>
               <value>4713</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>name</key>
               <value>Shirt</value>
             </complexObjectArray>
           </complexObjectArray>
           <!-- Relations between configurable and simple -->
           <complexObjectArray>
             <complexObjectArray>
               <key>_super_products_sku</key>
               <value>4711</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_super_attribute_code</key>
               <value>color</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_super_attribute_option</key>
               <value>blue</value>
             </complexObjectArray>
           </complexObjectArray>
           <complexObjectArray>
             <complexObjectArray>
               <key>_super_products_sku</key>
               <value>4712</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_super_attribute_code</key>
               <value>color</value>
             </complexObjectArray>
             <complexObjectArray>
               <key>_super_attribute_option</key>
               <value>red</value>
             </complexObjectArray>
           </complexObjectArray>
         </entities>
         <entityType>catalog_product</entityType>
         <behavior>replace</behavior>
      </parameters>
   </soapenv:Body>
</soapenv:Envelope>
```