# Instanciation

Essence should now be instanciated with the `new` keyword:

```php
// 2.x.x
$Essence = Essence\Essence::instance( );

// 3.x.x
$Essence = new Essence\Essence( );
```

# Configuration

Providers configuration now lies into the `config` folder.

By default, this configuration will be loaded from the `config/providers.json` file, but you can also set it directly when instanciating Essence:

```php
$providers = [ ];

// 2.x.x
$Essence = Essence\Essence::instance([
	'providers' => $providers
]);

// 3.x.x
$Essence = new Essence\Essence([
	'providers' => $providers
]);
```
