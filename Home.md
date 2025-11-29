Welcome to the Speedy Performance Utilities WordPress plugin wiki!

Speedy Performance Utilities is a WordPress plugin to improve the performance of a WordPress website. It includes several utilities that can be activated and configured in order to improve various aspects of your website.  

This private plugin is only available to positive mission-driven, vegan, climate-friendly, and progressive organizations. Please [contact me](mailto:jason.runs@proton.me) for the installation file.

### Plugin installation:

From your WordPress dashboard

1. Visit Plugins > Add New
2. Click "Upload Plugin"
3. Select the .zip file you have been provided and click "Install Now".
3. Activate _Speedy Performance Utilities_ from your Plugins page
4. Visit _Settings_ > _Speedy Performance Utilities_ to enable utilities
5. Implement utility-specific WordPress filters in your theme's functions.php file, if necessary

### Learn how to configure the utilities:
* [[Disable jQuery Migrate|Disable-jQuery-Migrate]]  
* [[Remove Versions from Scripts and Styles|Remove-Versions]]  
* [[Enable YouTube Facade|Enable-YouTube-Facade]]  
* [[Preload Images|Preload-Images]]  
* [[Move Scripts and Styles to Footer|Move-Scripts-and-Styles-to-Footer]]  
* [[Remove Scripts and Styles|Remove-Scripts-and-Styles]]  
* [[Delay Scripts and Styles|Delay-Scripts-and-Stylesheets]]  
* [[Move Scripts and Styles to Head|Move-Scripts-and-Styles-to-Head]]  

### Advanced settings:
#### Enable WP-Config Mode
WP-Config Mode allows you to activate utilities in your `wp-config.php` file only, and the plugin will not check the database for active utilities when this is activated. This can improve site performance by removing a database query to check what utilities are active on your site.

To activate, add this to your wp-config.php file:
```php
define( 'SPEEDY_ENABLE_WPCONFIG_MODE', true );
```
#### Modify final html output
The `speedy_modify_final_output` WP filter is used by the plugin to modify the final HTML of a page where the buffer feature is used by a utility. You can hook into this filter to modify that output as well, if needed. The utilities that activate the buffer are: Remove Versions from Scripts and Styles, Enable YouTube Facade, Preload Images, Move Scripts and Styles to Footer, Remove Scripts and Styles, and Delay Scripts and Styles.

```php
function modify_final_output( $output ) {
	return $output;
}
add_filter( 'speedy_modify_final_output', 'modify_final_output', 999999, 1 );
```
