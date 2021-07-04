## Basic configuration options

Edit `site/www/Configuration.php` to:

* Change your site title and motto.
* Set the default number of posts shown on the frontpage.
* Change common folder locations.

Great! Now you can [add content](https://github.com/svandragt/carbon/wiki/Content).


## Turn off Pretty Urls

By default Cuttlefish keep urls nice and clean. If this doesn't work for you, disable this behaviour by opening `site/www/Configuration.php` and set `const INDEX_PAGE = '/index.php';`. This adds `/index.php` to all urls (eg: `/index.php/` instead of `/admin/new`.

## Caching

To enable caching: open `public/Configuration.php` and set `const CACHE_ENABLED = true;`. Pages remain cached until its cache-file is deleted, manually. Cache files are stored in the `site/data/_cache` folder by default, change this in the `Configuration.php` file.


# Next step

Feel free to:

  * [Add content](https://github.com/svandragt/carbon/wiki/Content).
  * [Learn Cuttlefish concepts](https://github.com/svandragt/carbon/wiki/Concepts).
