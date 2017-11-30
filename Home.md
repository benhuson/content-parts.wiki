Divide your post content into parts that you can show in different areas of your theme templates.

If you want to spice up your theme layouts this plugin will allow you to show different parts of your content in different area of your theme templates - break out of a single column of content.

Documentation
-------------

To display the content parts you will need to add some template tags to your theme. Without adding tags the content will continue to display as normal using the `the_content()` template tag.

* `the_content_part( $page = 1, $args = null )`
* `get_the_content_part( $page = 1, $args = null )`
* `the_content_parts( $args = null )`
* `get_the_content_parts( $args = null )`
* `has_content_parts( $args = null )`
* `count_content_parts( $args = null )`

See [examples of usage](https://github.com/benhuson/content-parts/wiki/Example-Usage).

Installation
------------

1. Download the archive file and uncompress it (or install it via your WordPress admin).
1. Put the "content-parts" folder in the "wp-content/plugins" folder
1. Enable in WordPress by visiting the "Plugins" menu and activating it.

Upgrading
---------

If you are not performing an automatic upgrade, deactivate and reactivate the plugin to ensure any new features are correctly installed.

Changelog
---------

View a list of all plugin changes in [CHANGELOG.md](https://github.com/benhuson/content-parts/blob/master/CHANGELOG.md).