This utility moves specified javascript scripts and css styles to the page head on the frontend. It does not move them in the admin section. This is useful to move css to the head to avoid layout shift from flashes of unstyled elements, or to move code loaded to the footer that needs to be in the page head to operate correctly.  

Add this to your wp-config.php file to enable the utility:  
```php
define( 'SPEEDY_MOVE_SCRIPTS_AND_STYLES_TO_HEAD', true );
```
Or activate the utility on the Speedy Performance Utilities wp-admin Settings page.

Then specify scripts and styles to be moved with the `speedy_scripts_and_styles_to_move_to_head` filter by adding something like the following to your functions.php file:  
```php
function move_scripts_and_styles_to_head( $settings ) {
    $settings['scripts'][] = array( 
        'match'     => 'id',
        'find'      => 'ez-toc',
        'where'     => 'not_is_page'
    );
    $settings['scripts'][] = array( 
        'match'     => 'src',
        'find'      => 'js/smooth_scroll.min.js',
        'where'     => 'path_sample-page'
    );
    $settings['scripts'][] = array( 
        'match'     => 'code',
        'find'      => 'eztoc_smooth_local',
        'where'     => 'is_front_page'
    );

    $settings['styles'][] = array( 
        'match'     => 'id',
        'find'      => array( 'kadence-header', 'wp-block-library' ),
        'where'     => 'is_page'
    );
    $settings['styles'][] = array( 
        'match'     => 'href',
        'find'      => '/kadence/assets/css/content.min.css',
        'where'     => 'not_is_page'
    );
    $settings['styles'][] = array( 
        'match'     => 'code',
        'find'      => '.tablepress thead',
        'where'     => 'not_is_page'
    );

    return $settings;
}
add_filter( 'speedy_scripts_and_styles_to_move_to_head', 'move_scripts_and_styles_to_head', 10, 1 );
```

## Filter settings options for script tags
Add individual configurations by adding a new array to the `scripts` key in the variable passed to your function by the filter.  
| Key   |     | Allowed Values |
| ----------- | --- | -------------- |
| match     | Required | String. `id`, `src`, `code` |
| find      | Required | String or Array. Text to search within the `match` attribute/section. Arrays allow you to match multiple tags on a page with an OR-like search. |
| where     | Optional | String or Array. Available options: `all` for matching all posts/pages, select WP conditionals, and `path_` or `not_path_` for matching url path. Defaults to `all` if `where` is not specified. Arrays allow you to combine multiple conditions with an AND-like search (only pages containing all conditions will be matched).<br/><br/>Available WP conditionals: is_home, is_front_page, is_single, is_page, is_author, is_archive, has_excerpt, is_search, is_404, is_paged, is_attachment, is_singular, is_user_logged_in, not_is_home, not_is_front_page, not_is_single, not_is_page, not_is_author, not_is_archive, not_has_excerpt, not_is_search, not_is_404, not_is_paged, not_is_attachment, not_is_singular, not_is_user_logged_in |

## Filter settings options for style and link tags
Add individual configurations by adding a new array to the `styles` key in the variable passed to your function by the filter.  
| Key   |     | Allowed Values |
| ----------- | --- | -------------- |
| match     | Required | String. `id`, `href`, `code` |
| find      | Required | String or Array. Text to search within the `match` attribute/section. Arrays allow you to match multiple tags on a page with an OR-like search. |
| where     | Optional | String. Available options: `all` for matching all posts/pages, select WP conditionals, and `path_` or `not_path_` for matching url path. Defaults to `all` if `where` is not specified. Arrays allow you to combine multiple conditions with an AND-like search (only pages containing all conditions will be matched).<br/><br/>Available WP conditionals: is_home, is_front_page, is_single, is_page, is_author, is_archive, has_excerpt, is_search, is_404, is_paged, is_attachment, is_singular, is_user_logged_in, not_is_home, not_is_front_page, not_is_single, not_is_page, not_is_author, not_is_archive, not_has_excerpt, not_is_search, not_is_404, not_is_paged, not_is_attachment, not_is_singular, not_is_user_logged_in |