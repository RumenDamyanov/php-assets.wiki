# CDN Integration

This example shows how to use the php-assets package with Content Delivery Networks (CDNs) for improved performance.

## Setting Up CDN Domain

Configure a CDN domain for your assets:

```php
<?php

use Rumenx\Assets\Asset;

// Set CDN domain for production
Asset::setDomain('https://cdn.example.com/');

// Add assets normally
Asset::add('css/app.css');
Asset::add('js/app.js');
Asset::add('images/logo.png');

// Output with CDN URLs
echo Asset::css();
echo Asset::js();
```

### Expected Output

```html
<link rel="stylesheet" href="https://cdn.example.com/css/app.css" />
<script src="https://cdn.example.com/js/app.js"></script>
```

## Environment-Specific CDN Configuration

```php
<?php

use Rumenx\Assets\Asset;

// Configure CDN based on environment
switch (Asset::getEnvironment()) {
    case 'production':
        Asset::setDomain('https://cdn.example.com/');
        break;

    case 'staging':
        Asset::setDomain('https://staging-cdn.example.com/');
        break;

    case 'development':
        // Use local assets in development
        Asset::setDomain('/');
        break;
}

// Add your assets
Asset::add('css/bootstrap.min.css');
Asset::add('css/app.css');
Asset::add('js/vendor.js');
Asset::add('js/app.js');
```

## CDN with Cache Busting

Combine CDN with cache busting for optimal performance:

```php
<?php

use Rumenx\Assets\Asset;

// Production configuration
if (Asset::getEnvironment() === 'production') {
    Asset::setDomain('https://cdn.example.com/');
    Asset::setCachebuster(__DIR__ . '/public/build/assets.json');
}

Asset::add('css/app.css');
Asset::add('js/app.js');

echo Asset::css();
echo Asset::js();
```

### Output with CDN + Cache Busting

```html
<link rel="stylesheet" href="https://cdn.example.com/css/app.css?529e54acf891ccc6592f115afa1cc077" />
<script src="https://cdn.example.com/js/app.js?a8b2c3d4e5f6789012345678901234567890"></script>
```

## Popular CDN Services

### CloudFlare Integration

```php
<?php

use Rumenx\Assets\Asset;

// CloudFlare CDN setup
if (Asset::getEnvironment() === 'production') {
    Asset::setDomain('https://example.com/'); // CloudFlare proxies your domain
    Asset::setCachebuster(__DIR__ . '/public/build/assets.json');
}
```

### AWS CloudFront Integration

```php
<?php

use Rumenx\Assets\Asset;

// AWS CloudFront CDN setup
if (Asset::getEnvironment() === 'production') {
    Asset::setDomain('https://d1234567890abc.cloudfront.net/');
    Asset::setCachebuster(__DIR__ . '/public/build/assets.json');
}
```

### MaxCDN/StackPath Integration

```php
<?php

use Rumenx\Assets\Asset;

// MaxCDN/StackPath setup
if (Asset::getEnvironment() === 'production') {
    Asset::setDomain('https://example.b-cdn.net/');
    Asset::setCachebuster(__DIR__ . '/public/build/assets.json');
}
```

## Advanced CDN Configuration

### Multiple CDN Domains

```php
<?php

use Rumenx\Assets\Asset;

class CDNManager
{
    private static $domains = [
        'css' => 'https://css-cdn.example.com/',
        'js' => 'https://js-cdn.example.com/',
        'images' => 'https://img-cdn.example.com/',
    ];

    public static function configureCDN()
    {
        if (Asset::getEnvironment() === 'production') {
            // You would need to extend the Asset class to support different domains per type
            // This is a conceptual example
            Asset::setDomain(self::$domains['css']); // Default domain
        }
    }
}

CDNManager::configureCDN();
```

### Fallback Strategy

```php
<?php

use Rumenx\Assets\Asset;

class CDNWithFallback
{
    public static function configure()
    {
        if (Asset::getEnvironment() === 'production') {
            // Primary CDN
            Asset::setDomain('https://primary-cdn.example.com/');

            // In a real implementation, you might want to add JavaScript
            // to detect CDN failures and fallback to local assets
        }
    }
}
```

## Laravel Integration with CDN

```php
<?php

// config/assets.php
return [
    'cdn' => [
        'enabled' => env('CDN_ENABLED', false),
        'url' => env('CDN_URL', 'https://cdn.example.com/'),
    ],
];

// In your service provider
use Rumenx\Assets\Asset;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        if (config('assets.cdn.enabled')) {
            Asset::setDomain(config('assets.cdn.url'));
        }

        if (app()->environment('production')) {
            Asset::setCachebuster(public_path('build/assets.json'));
        }
    }
}
```

## Practical Example: Complete CDN Setup

```php
<?php

use Rumenx\Assets\Asset;

// CDN Configuration Class
class AssetCDN
{
    public static function configure()
    {
        $env = Asset::getEnvironment();

        switch ($env) {
            case 'production':
                Asset::setDomain('https://cdn.myapp.com/');
                Asset::setCachebuster(__DIR__ . '/build/assets.json');
                break;

            case 'staging':
                Asset::setDomain('https://staging-cdn.myapp.com/');
                Asset::setCachebuster(__DIR__ . '/build/assets.json');
                break;

            default:
                // Local development - no CDN
                Asset::setDomain('/');
                break;
        }
    }
}

// Initialize CDN
AssetCDN::configure();

// Add assets
Asset::add('css/normalize.css');
Asset::add('css/bootstrap.min.css');
Asset::add('css/app.css');
Asset::add('js/vendor/jquery.min.js', 'header');
Asset::add('js/vendor/bootstrap.min.js');
Asset::add('js/app.js');

?>
<!DOCTYPE html>
<html>
<head>
    <title>CDN-Powered Application</title>
    <?= Asset::css() ?>
    <?= Asset::js('header') ?>
</head>
<body>
    <h1>My Application with CDN</h1>

    <?= Asset::js() ?>
</body>
</html>
```

## Best Practices

1. **Environment-specific**: Only use CDN in production/staging
2. **HTTPS**: Always use HTTPS for CDN URLs
3. **Cache busting**: Combine CDN with cache busting
4. **Domain sharding**: Consider using multiple CDN domains for performance
5. **Fallback strategy**: Plan for CDN failures
6. **Testing**: Test CDN configuration thoroughly before production

## Performance Benefits

- **Reduced server load**: Static assets served from CDN
- **Geographic distribution**: Assets served from edge locations
- **Parallel downloads**: Multiple domains allow more concurrent downloads
- **Caching**: CDN provides additional caching layer
- **Bandwidth savings**: Reduced bandwidth usage on origin server

## Related Examples

- [Basic Usage](01-basic-usage)
- [Cache Busting](03-cache-busting)
- [Environment Detection](04-environment-detection)
