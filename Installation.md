You are invited to use the vagrant Vm for development and site creation purposes, which requires the following packages:

```bash
sudo apt install vagrant virtualbox
```

Cuttlefish itself is a simple PHP 7.4 application and the Vagrant virtual machine runs Ubuntu 20.04 and Nginx. However, if you're familiar with setting up a PHP application and you don’t need a debugger it's also possible to run `composer serve`.

### Installation

1. Check out this repository `git clone https://github.com/svandragt/cuttlefish` 

```bash
cd cuttlefish
# install php requirements
composer install
```

### Running the project

```bash
# built in webserver:
composer serve
# vagrant
vagrant up
```

Open the site in the browser

# Troubleshooting

No known issues.