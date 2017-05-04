🚨 Some Attributes in Magento are DropDowns. The values which have to be in the Soap Request are **not** the values of the Select in Frontend. 

# Example 

The attribute `display_mode` for entity categories has following options in backend:

* Products only
* Static block only
* Static block and products

The HTML of the Select is

```html
<option value="PRODUCTS">Products only</option>
<option value="PAGE">Static block only</option>
<option value="PRODUCTS_AND_PAGE">Static block and products</option>
```

When we want to import the Option "Static block only" we have to import `Static block only` instead of `page` which would be the first thought. 

If we do not import a valid option (for default hard coded magento attributes like `display_mode`) we could get a PHP Fatal Error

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