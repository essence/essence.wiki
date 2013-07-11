# Namespace

The base namespace of the library has changed from `fg\Essence` to `_Essence_`.

# Configuration

# Templating

The behavior of the `Essence::replace( )` method has changed to become more flexible.

```php
// version 1.0
echo $Essence->replace( $text, '<div class="title">%title%</div>' );

// version 2.0
echo $Essence->replace( $text, function( $Media ) {
	return '<div class="title">' . $Media->title . '</div>';
});

echo $Essence->replace( $text, function( $Media ) use ( $TwigTemplate ) {
	return $TwigTemplate->render( $Media->properties );
});
```