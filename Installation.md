Mana requires PHP 7.3+ and is tested using Caddy + Alpine linux, and the following packages:

```bash
sudo apt install docker.io docker-compose composer
```
### Installation

1. Check out this repository `git clone https://github.com/svandragt/mana` 

```bash
cd mana
# install php requirements
composer install
```

### Running the project

```bash
# build and run server
composer run
# add ip from `ip a | grep "global docker0"`
echo "172.17.0.1 mana.test" | sudo tee >> /etc/hosts
```

Open http://mana.test in the browser

# Troubleshooting

No known issues.