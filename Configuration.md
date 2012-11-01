## Basic configuration options

open `public/Configuration.php` to:

* Enable administration functions: set `const ADMIN_PASSWORD = "your passphrase";` then visit [/admin](http://localhost/index.php/admin) to login.
* Change your site title and motto.
* Set the default number of posts shown on the frontpage.
* Change common folder locations (Please submit issues if you find hardcoded locations).

Great! Now you can [add content](https://github.com/svandragt/carbon/wiki/Content).


## Turn off Pretty Urls

By default Carbon uses Apache's mod_rewrite and IIS'es URL rewrite to keep urls nice. You can disable this behaviour by opening `public/Configuration.php`: set `const INDEX_PAGE = '/index.php';`. This adds `/index.php` to all urls (eg: [/index.php/admin/new](http://localhost/index.php/admin/new) instead of [/admin/new](http://localhost/admin/new));


## Caching

To enable caching: open `public/Configuration.php` and set `const CACHE_ENABLED = true;`. Pages remain cached until its cache-file is deleted, manually or through __Admin > Clear Cache__. Caching is required if you want to generate a static site.


## Full static site generation

Navigate to __Admin > Generate static site__. The `cache` folder now contains a full static site. 

To deploy the static site, open a Powershell and run `.\carbon.ps1 deploy`. The script will ask for a keyword (for example: live), after which you can redeploy quickly by recalling the settings: in this case using `.\carbon.ps1 deploy live`. Currently the script only supports sftp connections. It requires [WinSCP](http://winscp.net/eng/download.php) and the *WinSCP .NET  Assembly / COM library*.


## Externals

Carbon will support third-party plugins (externals). Simply drop a [spl_autoload_register](http://www.php.net/manual/en/function.spl-autoload-register.php) compatible class into the `system/Ext` folder and call the class in the code. See the php manual page for more info on autoloading classes. Feel free to organise classes using custom folders.

Carbon will register any externals and autoload them. It comes with markdown and yaml support courtesy of [PHP Markdown Extra](http://michelf.ca/projects/php-markdown/) and [Spyc](https://github.com/mustangostang/spyc/).