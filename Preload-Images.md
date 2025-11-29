This utility allows you to preload specific images on the frontend. This can improve Largest Contentful Paint (LCP) when used selectively.

Add this to your wp-config.php file to enable the utility:  
```php
define( 'SPEEDY_PRELOAD_IMAGES', true );
```
Or activate the utility on the Speedy Performance Utilities wp-admin Settings page.  

## Using the Post Meta Box
This post meta box will be visible when editing a post, page, or custom post type post. You can specify the absolute or relative URLs of up to 3 images, and screen dimensions where the image(s) should be preloaded on the frontend of the post or page. If screen dimensions are not specified then the image(s) will be preloaded for all screen sizes.  

<img width="631" height="225" alt="Preload Images post meta box screenshot" src="https://github.com/user-attachments/assets/20251759-2d52-407e-885d-c027eb178cca" />


## Using the Elementor Post/Page Settings Panel
This settings panel will be visible when editing a post, page, or custom post type post in Elementor. It is found below the "General Settings" in the Post/Page Settings panel. You can specify the absolute or relative URLs of up to 3 images, and screen dimensions where the image(s) should be preloaded on the frontend of the post or page. If screen dimensions are not specified then the image(s) will be preloaded for all screen sizes.  

<img width="140" height="342" alt="Elementor page settings panel screenshot" src="https://github.com/user-attachments/assets/04569e19-21ae-459a-b918-f9fdc52d413b" />


## Using the WordPress filter
You can specify one or more images to be preloaded with the `speedy_images_to_preload` filter by adding something like the following to your functions.php file to specify what images should be loaded on what pages:  
```php
function images_to_preload( $settings ) {
    $settings['images'][] = array(
        'url'       => '/img/page-hero.png',
        'where'     => 'is_single'
    );

    $settings['images'][] = array(
        'url'       => '/img/tablet-hero.jpg',
        'where'     => 'is_front_page',
        'args'      => array(
            'media'     => '(width <= 1024px)'
        )
    );

    $settings['images'][] = array(
        'url'       => '/img/desktop-hero.jpg',
        'where'     => 'is_front_page',
        'args'      => array(
            'media'     => '(width > 1024px)'
        )
    );

    return $settings;
}
add_filter( 'speedy_images_to_preload', 'images_to_preload', 10, 1 );
```

### Filter settings options for images:
Add individual configurations by adding a new array to the `images` key in the variable passed to your function by the filter.  
| Key   |     | Allowed Values |
| ----------- | --- | -------------- |
| url       | Required | String. Absolute or relative path to the url for the image to be preloaded. |
| where     | Optional | String or Array. Available options: `all` for matching all posts/pages, select WP conditionals, and `path_` or `not_path_` for matching url path. Defaults to `all` if `where` is not specified. Arrays allow you to combine multiple conditions with an AND-like search (only pages containing all conditions will be matched).<br/><br/>Available WP conditionals: is_home, is_front_page, is_single, is_page, is_author, is_archive, has_excerpt, is_search, is_404, is_paged, is_attachment, is_singular, is_user_logged_in, not_is_home, not_is_front_page, not_is_single, not_is_page, not_is_author, not_is_archive, not_has_excerpt, not_is_search, not_is_404, not_is_paged, not_is_attachment, not_is_singular, not_is_user_logged_in |
| args      | Optional | Array. Available keys: `media`.<br/><br/>`media` must be a String and a valid media query. Because responsive preload has no notion of "order" or "first match", you'll need to translate breakpoints into queries that can stand on their own.<br/>Examples: `(width <= 600px)`, `(width > 600px)`, `(max-width: 400px)`, `(min-width: 400.1px) and (max-width: 800px)`, `(min-width: 800.1px)` |