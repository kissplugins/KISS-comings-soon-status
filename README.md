KISS Coming Soon Post Status  
Author: KISS Plugins  
Author URI: https://KISSPlugins.com  
Requires at least: 5.0  
Tested up to: 6.5  
Stable tag: 1.0.0  
License: GPLv2 or later  
License URI: https://www.gnu.org/licenses/gpl-2.0.html  

A WordPress plugin to add a "Coming Soon" post status. This allows you to show posts in archive/category pages to build anticipation, but prevents users from clicking through to the full post.

## Description  
This plugin introduces a new post status called "Coming Soon". It's designed for when you want to tease upcoming content on your website without publishing the full post or page yet.

When a post or page is set to "Coming Soon":

It will still appear in your post grids on category, archive, and landing pages.

The featured image and excerpt will display as normal, giving visitors a preview of the content.

The "Read More" link (or equivalent) will be automatically replaced with the text "Coming Soon".

The link will point to "#" instead of the actual post URL, preventing public access to the single post page until you are ready to publish it.

This is the perfect solution for building anticipation for new articles, products, or announcements while maintaining your site's layout and design.

## Installation  
Upload the entire plugin folder to the /wp-content/plugins/ directory via FTP, or upload the zip file through the WordPress admin panel (Plugins > Add New > Upload Plugin).

Activate the plugin through the 'Plugins' menu in WordPress.

That's it! You can now use the "Coming Soon" status on your posts and pages.

## Developers

### Plugin Overview
The KISS Coming Soon Post Status plugin adds a custom "Coming Soon" post status to WordPress that allows posts to appear in archive listings while preventing direct access to the full content. Posts with this status display with modified "Read More" links that point to "#" and show customizable "Coming Soon" text instead of linking to the actual post.

### Reading Coming Soon Status Values

Other plugins and themes can easily check if a post has the "Coming Soon" status and access related values using the following methods:

#### 1. Check if a Post Has Coming Soon Status

**Basic Status Check:**
```php
// Check if a specific post has Coming Soon status
$post_id = 123; // Replace with your post ID
if ( get_post_status( $post_id ) === 'coming_soon' ) {
    // Post has Coming Soon status
    echo 'This post is coming soon!';
}

// Check current post in the loop
if ( get_post_status( get_the_ID() ) === 'coming_soon' ) {
    // Current post has Coming Soon status
}
```

**Using Plugin Constants (Recommended):**
```php
// Check if the plugin is active and use its constants
if ( class_exists( 'CSPS_Coming_Soon_Post_Status' ) ) {
    $post_status = get_post_status( get_the_ID() );
    if ( CSPS_Coming_Soon_Post_Status::POST_STATUS === $post_status ) {
        // Post has Coming Soon status
        $label = CSPS_Coming_Soon_Post_Status::LABEL; // Gets "Coming Soon"
    }
}
```

#### 2. Get the Custom Coming Soon Label

```php
// Get the custom label set by the user (falls back to default "Coming Soon")
if ( class_exists( 'CSPS_Coming_Soon_Post_Status' ) ) {
    $instance = CSPS_Coming_Soon_Post_Status::get_instance();
    $custom_label = $instance->get_coming_soon_label();
    echo $custom_label; // Outputs custom label or "Coming Soon"
}
```

#### 3. Query Posts with Coming Soon Status

```php
// Get all posts with Coming Soon status
$coming_soon_posts = get_posts( array(
    'post_status' => 'coming_soon',
    'numberposts' => -1,
    'post_type'   => 'post' // or 'page', 'any', etc.
) );

// Using WP_Query
$query = new WP_Query( array(
    'post_status' => array( 'publish', 'coming_soon' ),
    'posts_per_page' => 10
) );
```

#### 4. Available Plugin Constants

```php
// Plugin version
CSPS_Coming_Soon_Post_Status::VERSION

// Post status identifier
CSPS_Coming_Soon_Post_Status::POST_STATUS // 'coming_soon'

// Default label
CSPS_Coming_Soon_Post_Status::LABEL // 'Coming Soon'
```

#### 5. Integration Example for Custom Read More Links

```php
// Example: Custom theme integration
function my_custom_read_more_link( $post_id ) {
    if ( class_exists( 'CSPS_Coming_Soon_Post_Status' ) &&
         CSPS_Coming_Soon_Post_Status::POST_STATUS === get_post_status( $post_id ) ) {

        // Get the custom label
        $instance = CSPS_Coming_Soon_Post_Status::get_instance();
        $label = $instance->get_coming_soon_label();

        // Return Coming Soon link
        return '<a href="#" class="read-more coming-soon">' . esc_html( $label ) . '</a>';
    }

    // Return normal read more link
    return '<a href="' . get_permalink( $post_id ) . '" class="read-more">Read More</a>';
}
```

## How to Use  
Go to edit or create a new Post or Page.

In the Status & visibility panel (in the block editor) or the Publish meta box (in the classic editor), click on the current status (e.g., "Draft" or "Published").

You will now see "Coming Soon" as an option in the dropdown list.

Select "Coming Soon" and click Update or Save Draft.

The post will now appear on your site's archive pages with the "Coming Soon" link. When you are ready to publish it fully, simply change the status to "Published".

## Settings  
A placeholder settings page has been created and can be accessed via:

Settings > Coming Soon Status in the WordPress admin menu.

The "Settings" link next to the plugin on the main Plugins listing page.

## Changelog  

1.1.2 - 2025-09-30

- **ADDED REMOTE UPDATE FEATURE**
 - **IMPROVED**: Plugin can update in one click and show the latest update.

1.1.1
- Refactor: Replaced status dropdown modification with a dedicated "Set as Coming Soon" checkbox. 
- Feature: Added checkbox to the "Publish" meta box in the full post editor. 
- Feature: Added checkbox to the "Quick Edit" interface on post listing screens. 
- Fix: The "Coming Soon" status is now reliably saved and reflected in Quick Edit mode. 
- Dev: Removed old JavaScript for dropdown manipulation and added new script for Quick Edit checkbox logic.

1.0.1 - 2025-07-17
- Fix: Add "Coming Soon" status to the Quick Edit dropdown on post page listing screens.  
- Dev: Added documentation for developers on how to integrate with custom "Read More" links.  

1.0.0 - 2025-07-17
Initial release.
1.0.0 - 2025-07-17  
Initial release.  
- Feature: Adds a "Coming Soon" custom post status.
- Feature: Posts with the "Coming Soon" status appear in frontend archive queries (category, tag, etc.).
- Feature: The permalink and "Read More" links for these posts are modified to point to "#" and display "Coming Soon".
- Feature: A placeholder settings page is available under Settings > Coming Soon Status.
- Feature: A convenient "Settings" link is added to the plugin's entry on the main plugins page.

