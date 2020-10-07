These are based on changes in https://github.com/svandragt/cuttlefish/pull/106.

# Installation Requirements

You are invited to use the vagrant VM for development and site creation purposes. This has the following requirements:

- [Virtualbox](https://www.virtualbox.org/wiki/Downloads)
- [Vagrant](https://www.vagrantup.com/downloads)

On a Debian based Linux such as Ubuntu, these can be installed via `sudo apt install vagrant virtualbox`.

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

No known issues.