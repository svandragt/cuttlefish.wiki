These are based on changes in https://github.com/svandragt/cuttlefish/pull/106.

# Installation Requirements

You are invited to use the vagrant VM for development and site creation purposes. This has the following requirements:

- [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
- [Vagrant](https://www.vagrantup.com/downloads)

On a Debian based Linux such as Ubuntu, virtualbox can be installed via `sudo apt install virtualbox`.

# Installation

```bash
# Check out this repository
git clone https://github.com/svandragt/cuttlefish
cd cuttlefish

# Install the Vagrant hostmanager plugin
./setup.sh
```

# Running the project

```bash
vagrant up
```

Open the site in the browser!

# Troubleshooting

## Setup.sh

### Conflicting dependencies fog-core

When trying to install the vagrant-hostmanager plugin on an outdated version of vagrant, you receive the following error message:

```
$ ./setup.sh 
Installing the 'vagrant-hostmanager' plugin. This can take a few minutes...
Bundler, the underlying system Vagrant uses to install plugins,
reported an error. The error is shown below. These errors are usually
caused by misconfigured plugin installations or transient network
issues. The error from Bundler is:

conflicting dependencies fog-core (~> 1.43.0) and fog-core (= 1.45.0)
  Activated fog-core-1.45.0
  which does not match conflicting dependency (~> 1.43.0)

  Conflicting dependency chains:
    fog-core (= 1.45.0), 1.45.0 activated

  versus:
    vagrant-libvirt (> 0), 0.0.41 activated, depends on
    fog-core (~> 1.43.0)
```

Solution: update vagrant from vagrantup.com and try again.

## Composer install

### Problem installing dependencies

When running `vagrant up`, `vagrant provision` or `vagrant ssh -c 'composer install'` you encounter the following error:

```
  [RuntimeException]                                                                              
  Could not scan for classes inside "/vagrant/vendor/symfony/polyfill-php80/Resources/stubs" whi  
  ch does not appear to be a file nor a folder  
```

Solution: run `vagrant ssh -c 'composer install --prefer-source'` (not sure why this works, help wanted).