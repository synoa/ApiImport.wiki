# Set field to empty

It is not possible to set a value to empty if there is a field already imported. Lets take the field `meta_description` which is not required. We imported the value `Great META description` and now want to remove this value again and set it to an empty string

We tried several approaches like

`null`<br>
`""`<br>
`false`<br>
`###EMPTY###`<br>

But no value was accepted. Instead if we take a `""` or `null` as value the field will hold the old data

# How to remove Store View Value to use the default admin store value again

This is not possible. As soon as you import a store view value this generates an entry in the database with a relation to the store view. To remove this value you have to remove the entry in the database. 

Workaround: You still can edit it in backend which will remove the Database Entry. 