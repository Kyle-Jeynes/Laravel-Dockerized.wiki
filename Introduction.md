# Introduction

This guide is based on the DNS provider [GoDaddy](https://godaddy.co.uk). For more on DNS providers, seek the [Traefik Documentation]().

# Getting your API Keys

Head over to the [developer API](https://developer.godaddy.co.uk), sign in and acquire your keys. Ensure that your keys are in `prod`.

# Setting up

- Download the latest release from the releases.
- Edit the traefik directory `.env` file and add your `domain.tld` and GoDaddy keys for ACME DNS propagation.
- Build the container `docker-compose up -d --build`
- Edit your `laravel/.env` to add your SQL password etc...
- Clone your Laravel application into `laravel/src` and edit your `.env` configuration. Use the `.production.example.env` as a guide.
- Build your sql and php-fpm containers by running `docker-compose up -d --build` inside the `laravel` directory.
- Download composer files, migrate and generate an application key:
  ```bash
  docker exec -it -u root laravel_laravel-php-fpm_1 /bin/bash
  php artisan generate:key
  php artisan migrate --force
  ```