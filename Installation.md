Mana requires PHP 7.3+ and is tested using Nginx + Ubuntu.

# Requirements

    sudo apt install virtualbox vagrant composer
    vagrant plugin install vagrant-hostmanager

# Vagrant Setup
1. Check out this repository `git clone https://github.com/svandragt/mana` 
2. run `cd mana; composer install`
3. Start the environment via `vagrant up`
4. Load up http://mana.test

# Manual setup

1. Check out this repository and point your webserver to the public folder.
2. Run `composer install`
2. Copy `src/Configuration-sample.php` to `src/Configuration.php` and override any constants from `public/system/Defaults.php` with your preferences.
3. Update /etc/hosts to point to carbon.test and load up http://carbon.test

Continue on the [Configuration page](https://github.com/svandragt/carbon/wiki/Configuration).

# Troubleshooting


## Hostmanager fails to install

`vagrant plugin install vagrant-hostmanager` fails with the following error:

>conflicting dependencies fog-core (`~> 1.43.0`) and fog-core (= 1.45.0)
>  Activated fog-core-1.45.0
>  which does not match conflicting dependency (`~> 1.43.0`)

Fix: Purge the local install and install vagrant from the official website:

    sudo apt purge vagrant
    # Download vagrant from https://www.vagrantup.com/downloads.html
    sudo dpkg -i ~/Downloads/vagrant.deb
    vagrant plugins install vagrant-hostmanager