# Import i18n values for DropDowns and Multiple Selects

The values of this fields are based on a option. Because of that you can not import the values for different languages. You can import the option. Besides that you have to import the real value for the admin store view you can not define any other language. So you have to define the translations in backend when you create the attribute or if the attribute was created and the options were imported.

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

# PHP Fatal Error

If we import a non valid Option of an DropDown in Magento for hard coded default Magento Attributes like `display_mode` for categories

```shell
Fatal error: Uncaught exception 'PDOException' with message 'SQLSTATE[23000]: 
Integrity constraint violation: 1452 Cannot add or update a child row: a foreign key constraint fails (`magento`.`catalog_category_entity_varchar`, CONSTRAINT `FK_CAT_CTGR_ENTT_VCHR_ENTT_ID_CAT_CTGR_ENTT_ENTT_ID` FOREIGN KEY (`entity_id`) REFERENCES `catalog_category_entity` (`entity_id`) ON DE)' in /var/www/html/lib/Zend/Db/Statement/Pdo.php:228 
Stack trace: #0 /var/www/html/lib/Zend/Db/Statement/Pdo.php(228): PDOStatement->execute(Array) 
#1 /var/www/html/lib/Varien/Db/Statement/Pdo/Mysql.php(110): Zend_Db_Statement_Pdo->_execute(Array) 
#2 /var/www/html/app/code/core/Zend/Db/Statement.php(291): Varien_Db_Statement_Pdo_Mysql->_execute(Array) 
#3 /var/www/html/lib/Zend/Db/Adapter/Abstract.php(480): Zend_Db_Statement->execute(Array) 
#4 /var/www/html/lib/Zend/Db/Adapter/Pdo/Abstract.php(238): Zend_Db_Adapter_Abstract->query('INSERT INTO `ca...', Array) 
#5 /var/www/html/lib/Varien/Db/Adapter/Pdo/Mysql.php(504): Zend_Db_Adapter_Pdo_Abstract->query('IN in /var/www/html/lib/Zend/Db/Statement/Pdo.php on line 235
```