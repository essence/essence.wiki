# Architecture

Caching and logging functionalities were removed from essence.
As they were used mainly on the top level of the library (i.e. in the Essence class), it made sense to let the user handle them directly.
Removing those functionalities simplified the code and shouldn't make it more complicated to setup.

```php
$url = 'http://...';

// 2.x.x
// using essence-interfaces (https://github.com/felixgirault/essence-interfaces)

$Essence = Essence\Essence::instance([
	'Cache' => Essence\Di\Container::unique(function() {
		return new Essence\Cache\Engine\Doctrine(
			new Doctrine\Common\Cache\ArrayCache()
		);
	})
]);

$Media = $Essence->embed($url);

// 3.x.x

$Cache = new Doctrine\Common\Cache\ArrayCache();

if (!$Cache->contains($url)) {
	$Cache->save($url, $this->Essence->embed($url));
}

$Media = $Cache->fetch($url);
```

# Instanciation

Essence should now be instanciated with the `new` keyword:

```php
// 2.x.x
$Essence = Essence\Essence::instance();

// 3.x.x
$Essence = new Essence\Essence();
```

# Configuration

Providers configuration now lies into the `config` folder.

By default, this configuration will be loaded from the `config/providers.json` file, but you can also set it directly when instanciating Essence:

```php
$providers = [];

// 2.x.x
$Essence = Essence\Essence::instance([
	'providers' => $providers
]);

// 3.x.x
$Essence = new Essence\Essence([
	'providers' => $providers
]);
```

# API changes

Some methods of the `Essence` class were renamed:

```
// 2.x.x
$Essence->extract($source); // crawls extractable URLs from an URL or an HTML source
$Essence->embed($url); // extracts information about an URL
$Essence->embedAll($urls); // extracts information about many URLs

// 3.x.x
$Essence->crawl($html); // crawls extractable URLs from an HTML source
$Essence->crawlUrl($url); // crawls extractable URLs from an URL
$Essence->extract($url); // extracts information about an URL
$Essence->extractAll($urls); // extracts information about many URLs
```

Basically, `extract()` becomes `crawl()` and `crawlUrl()`, `embed()` becomes `extract()`, and `embedAll()` becomes `extractAll()`.

I'm aware that it could be confusing for existing users, but it should be more meaningful for the new ones.