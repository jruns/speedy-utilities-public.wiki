This utility removes the jQuery Migrate javascript file from the frontend. It does not remove it from the admin section.  

Add this to your wp-config.php file to activate the utility:
```php
define( 'SPEEDY_DISABLE_JQUERY_MIGRATE', true );
```
Or activate the utility on the Speedy Performance Utilities wp-admin Settings page.