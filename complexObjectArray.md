# What is this?

It is difficult to explain but in every SOAP Request you have:

| Parameter | Description |
| --- | --- |
| session | The session ID |
| entities | An Array of ComplexOjbectArray (holds the data of the entities)|
| entityType | The entity type |
| behavior | The Import behavior |

Entities holds the data of the entities and they are in an Object called `complexObjectArray` which holds also one ore multiple `complexObjectArray`. But in the inner level it will have `key` and `value`. 

| Element | Description |
| --- | --- |
| `key` | The attribute code in magento |
| `value` | The value of the attribute |


## Example

Imagine you have two Shirts in blue and red

```xml
<entities>
  <!-- Blue Shirt -->
  <complexObjectArray>
    <complexObjectArray>
      <key>name</key>
      <value>Blue shirt</value>
    </complexObjectArray>
    <complexObjectArray>
      <key>color</key>
      <value>blue</value>
    </complexObjectArray>
  </complexObjectArray>
  <!-- Blue Shirt END-->  
  <!-- RED Shirt -->
  <complexObjectArray>
    <complexObjectArray>
      <key>name</key>
      <value>Red shirt</value>
    </complexObjectArray>
    <complexObjectArray>
      <key>color</key>
      <value>red</value>
    </complexObjectArray>
  </complexObjectArray>
  <!-- RED Shirt END-->
</entities>
```