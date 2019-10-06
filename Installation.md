Carbon requires PHP 7.3+ and is tested using Nginx + Ubuntu.

# Vagrant Setup
1. Check out this repository and run `vagrant up`
2. Load up http://carbon.test

# Manual setup

1. Check out this repository and point your webserver to the public folder.
2. Run `composer install` ([requires composer](https://getcomposer.org/download/))
2. Copy `src/Configuration-sample.php` to `src/Configuration.php` and override any constants from `public/system/Defaults.php` with your preferences.
3. Update /etc/hosts to point to carbon.test and load up http://carbon.test

Continue on the [Configuration page](https://github.com/svandragt/carbon/wiki/Configuration).