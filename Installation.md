Mana requires PHP 7.3+ and is tested using Caddy + Alpine linux, and the following packages:

```bash
sudo apt install docker.io docker-compose composer
```
### Installation

1. Check out this repository `git clone https://github.com/svandragt/mana` 

```bash
cd cuttlefish
# install php requirements
composer install
```

### Running the project

```bash
# build and run container:
composer serve

# add ip from docker into the hosts file:
CF_IP=$(ip a | grep "global docker0" | grep inet | xargs | cut -d' ' -f2 | cut -d'/' -f1)
echo "${CF_IP} cuttlefish.test" | sudo tee -a /etc/hosts
```

Open http://cuttlefish.test in the browser

# Troubleshooting

No known issues.