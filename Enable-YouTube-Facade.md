This utility replaces YouTube iframes with an image placeholder (facade) on any frontend posts or pages. This delays initializing the video until the user clicks on the placeholder image, at which time the video will load and autoplay. The image placeholder is lazy loaded by default. And if the user has javascript disabled, clicking on the image will open the video in a new tab.

Add this to your wp-config.php file to activate the utility:  
```php
define( 'SPEEDY_ENABLE_YOUTUBE_FACADE', true );
```
Or activate the utility on the Speedy Performance Utilities wp-admin Settings page.