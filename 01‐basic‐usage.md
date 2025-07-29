# Basic Usage

This example shows the fundamental usage of the php-assets package for managing CSS, LESS, and JavaScript assets.

## Installation

```bash
composer require rumenx/php-assets
```

## Simple Example

```php
<?php

require 'vendor/autoload.php';

use Rumenx\Assets\Asset;

// Add CSS files
Asset::add('css/app.css');
Asset::add('css/bootstrap.min.css');

// Add JavaScript files
Asset::add('js/app.js');
Asset::add('js/jquery.min.js');

// Add LESS files
Asset::add('less/styles.less');

// Output CSS assets
echo Asset::css();

// Output JavaScript assets
echo Asset::js();
```

## Output

The above code will generate HTML tags for your assets:

```html
<link rel="stylesheet" href="css/app.css" />
<link rel="stylesheet" href="css/bootstrap.min.css" />
<link rel="stylesheet" href="less/styles.less" />

<script src="js/app.js"></script>
<script src="js/jquery.min.js"></script>
```

## Key Features

- **Framework-agnostic**: Works with any PHP project
- **Simple API**: Just use `Asset::add()` to include assets
- **Multiple formats**: CSS, LESS, and JavaScript support
- **Automatic detection**: File type determined by extension
- **Clean output**: Proper HTML tags generated automatically

## Next Steps

- [Asset Groups and Ordering](02-asset-groups)
- [Cache Busting](03-cache-busting)
- [Environment Detection](04-environment-detection)
