# Requirements

Cuttlefish requires:

- [Composer 2](https://getcomposer.org/download/)
- [PHP 7.4](https://www.php.net/)

For example, these can be installed using Homebrew via `brew install php@7.4 composer`

## Optional Requirements

- [psh](https://github.com/svandragt/psh) To start a shell with the right tooling activated.
- Contributors: 
  - [phive](https://github.com/phar-io/phive) Installs PHP linting.

# Installation

```bash
$ git clone https://github.com/svandragt/cuttlefish && cd cuttlefish
$ composer setup
```


# Running the project

```bash
$ composer serve
> php -S localhost:8080 -t site/www/
[Sun Jul  4 21:30:01 2021] PHP 7.4.20 Development Server (http://localhost:8080) started
```
Open [localhost:8080](http://localhost:8080) in the browser!

# Troubleshooting

There are no known issues.

# Next step
Continue with the [site configuration](https://github.com/svandragt/cuttlefish/wiki/Configuration).