# Set field to empty

It is not possible to set a value to empty if there is a field already imported. Lets take the field `meta_description` which is not required. We imported the value `Great META description` and now want to remove this value again and set it to an empty string

We tried several approaches like

`null`<br>
`""`<br>
`false`<br>
`###EMPTY###`<br>

But no value was accepted. Instead if we take a `""` or `null` as value the field will hold the old data