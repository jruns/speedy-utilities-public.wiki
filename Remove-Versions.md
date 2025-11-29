This utility removes versions from the source urls of external scripts and styles on the frontend.  
This can improve browser and CDN caching. 

Add this to your wp-config.php file to activate the utility:
```php
define( 'SPEEDY_REMOVE_VERSIONS', true );
```
Or activate the utility on the Speedy Performance Utilities wp-admin Settings page.