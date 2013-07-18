# Namespacing

The base namespace of the library has changed from `fg\Essence` to `_Essence_`.

# Instanciation

The `Essence::instance( )` is now the preferred way to get an Essence instance:

```php
// 1.x.x
$Essence = new fg\Essence\Essence( );

// 2.x.x
$Essence = Essence\Essence::instance( );
```

# Configuration

Providers configuration is now centralized in one point.

By default, this configuration will be loaded from the `lib/providers.php` file, but you can also set it directly when building Essence:

```php
$providers = array( );

// 1.x.x
$Essence = new fg\Essence\Essence( $providers );

// 2.x.x
$Essence = Essence\Essence::instance( array(
	'providers' => $providers
));
```

# Customization

The `Registry` class has been removed in favor of true dependency injection.

You should now pass dependency injection settings when building Essence to customize its behavior:

```php
// 1.x.x
Registry::register( 'cache', new fg\Essence\Cache\Volatile( ));
Registry::register( 'http', new fg\Essence\Http\FileGetContents( ));

// 2.x.x
$Essence = Essence\Essence::instance( array(
	'Cache' => new Essence\Cache\Engine\Volatile( ),
	'Http' => new Essence\Http\Client\Native( )
));
```

Note the capitalized keys, and the new class names.

# Templating

The behavior of the `Essence::replace( )` method has changed to become more flexible.

```php
// 1.x.x
echo $Essence->replace( $text, '<div class="title">%title%</div>' );

// 2.x.x
echo $Essence->replace( $text, function( $Media ) {
	return '<div class="title">' . $Media->title . '</div>';
});

echo $Essence->replace( $text, function( $Media ) use ( $TwigTemplate ) {
	return $TwigTemplate->render( $Media->properties );
});
```