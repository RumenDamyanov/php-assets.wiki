# Asset Groups and Ordering

This example demonstrates how to organize assets into groups and control their loading order.

## Asset Groups

You can organize assets into different groups for header, footer, or specific sections:

```php
<?php

use Rumenx\Assets\Asset;

// Add assets to default group
Asset::add('css/app.css');
Asset::add('js/app.js');

// Add assets to specific groups
Asset::add('js/jquery.min.js', 'header');
Asset::add('js/analytics.js', 'footer');
Asset::add('css/admin.css', 'admin');

// Output assets by group
echo Asset::css();           // Default group CSS
echo Asset::js('header');    // Header group JS
echo Asset::js();            // Default group JS
echo Asset::js('footer');    // Footer group JS
```

## Asset Ordering

### Adding Assets in Specific Order

```php
// Add assets normally
Asset::add('js/jquery.min.js');
Asset::add('js/bootstrap.min.js');
Asset::add('js/app.js');

// Add asset as first in the queue
Asset::addFirst('js/config.js');

// Add asset before another asset
Asset::addBefore('js/plugins.js', 'js/app.js');

// Add asset after another asset
Asset::addAfter('js/tracking.js', 'js/app.js');
```

### Final Loading Order

With the above configuration, the loading order will be:

1. `js/config.js` (added first)
2. `js/jquery.min.js`
3. `js/bootstrap.min.js`
4. `js/plugins.js` (added before app.js)
5. `js/app.js`
6. `js/tracking.js` (added after app.js)

## Custom Attributes

Add custom attributes to script tags:

```php
// Add JavaScript with custom attributes
Asset::add('js/module.js', [
    'name' => 'footer',
    'type' => 'text/jsx',
    'async' => 'true',
    'defer' => 'false'
]);
```

Output:

```html
<script src="js/module.js" type="text/jsx" async="true" defer="false"></script>
```

## Practical Example

```php
<?php

use Rumenx\Assets\Asset;

// Critical CSS in header
Asset::add('css/critical.css', 'header');

// Main stylesheets
Asset::add('css/bootstrap.min.css');
Asset::add('css/app.css');

// JavaScript libraries (must load first)
Asset::addFirst('js/modernizr.min.js');
Asset::add('js/jquery.min.js', 'header');

// Application scripts
Asset::add('js/bootstrap.min.js');
Asset::add('js/app.js');

// Analytics (load last)
Asset::add('js/analytics.js', 'footer');
?>

<!DOCTYPE html>
<html>
<head>
    <title>My Application</title>

    <!-- Critical CSS -->
    <?= Asset::css('header') ?>

    <!-- Header JavaScript -->
    <?= Asset::js('header') ?>
</head>
<body>
    <h1>Welcome to My App</h1>

    <!-- Main CSS -->
    <?= Asset::css() ?>

    <!-- Main JavaScript -->
    <?= Asset::js() ?>

    <!-- Footer JavaScript -->
    <?= Asset::js('footer') ?>
</body>
</html>
```

## Related Examples

- [Basic Usage](01-basic-usage)
- [Cache Busting](03-cache-busting)
- [Environment Detection](04-environment-detection)
