Welcome to the Cuttlefish documentation wiki!

## Basic Workflow

1. [Installation](Installation)
2. [Configuration](https://github.com/svandragt/cuttlefish/wiki/Configuration)
3. [Add content](https://github.com/svandragt/cuttlefish/wiki/Content)

Navigation: [milestones](https://github.com/svandragt/cuttlefish/issues)

## Installation

Framework requirements:

- [Composer 2](https://getcomposer.org/download/)
- [PHP 7.4](https://www.php.net/)

For example, these can be installed using Homebrew via `brew install php@7.4 composer`

Assuming those are installed, on a fresh project you can require the framework `composer require svandragt/cuttlefish` or download a zip from an example project such as [cuttlefish/blog](https://github.com/svandragt/cuttlefish-blog/) and start making changes.

## Contributors
Start working on Cuttlefish by checking out the repository and:

- [psh](https://github.com/svandragt/psh) To start a shell with the right tooling activated.
- [phive](https://github.com/phar-io/phive) Installs PHP linting.

then 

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