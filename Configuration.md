## Basic configuration options

Edit `site/www/Configuration.php` to:

* Change your site title and motto.
* Set the default number of posts shown on the frontpage.
* Change common folder locations.

Great! Now you can [add content](https://github.com/svandragt/carbon/wiki/Content).


## Turn off Pretty Urls

By default Carbon uses Apache's mod_rewrite and IIS'es URL rewrite to keep urls nice. You can disable this behaviour by opening `site/www/Configuration.php` and set `const INDEX_PAGE = '/index.php';`. This adds `/index.php` to all urls (eg: [/index.php/admin/new](http://localhost/index.php/admin/new) instead of [/admin/new](http://localhost/admin/new));


## Caching

To enable caching: open `public/Configuration.php` and set `const CACHE_ENABLED = true;`. Pages remain cached until its cache-file is deleted, manually.
