## Example 1

Show the first content part instead of the main the_content() tag.

```
<?php

if ( function_exists( 'the_content_part' ) ) {
	the_content_part( 1 );
} else {
	the_content();
}

?>
```

## Example 2

Display the second content part. Checking that the function exists first will ensure compatibility if you deactivate the plugin.

```
<?php

if ( function_exists( 'the_content_part' ) ) {
	the_content_part( 2 );
}

?>
```

## Example 3

Display the third content part surrounded by a div.

```
<?php

if ( function_exists( 'the_content_part' ) ) {
	the_content_part( 3, array(
		'before' => '<div class="content-area-3">',
		'after' => '</div>'
	) );
}

?>
```

## Example 4

A complex example. If there are multiple content parts, show the first content part followed by the next 3 content parts in a repeating set of styled divs. If you want to include all remaining content parts in the list, omit the `limit` parameter.

```
<?php

if ( function_exists( 'the_content_part' ) && has_content_parts() ) {
	the_content_part( 1, '<div class="header">', '</div>' );
	the_content_parts( array(
		'before' => '<div class="item">',
		'after' => '</div>',
		'start' => 2,
		'limit' => 3
	) );
} else {
	the_content();
}

?>
```