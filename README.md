<p align="center">
  <img src="assets/img/logo.svg" height="120" vspace="10" alt="Computatus Laravel Support">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-orange.svg" alt="Status">
  <img src="https://img.shields.io/badge/PHP-%3E%3D%208.4-777BB4.svg" alt="PHP Version">
  <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20.svg" alt="Laravel Version">
</p>

<p align="center">
  <a href="README.md">
    <img src="https://flagcdn.com/40x30/us.png" width="28" height="21" hspace="4" alt="English">
  </a>
  <a href="docs/README.pt-BR.md">
    <img src="https://flagcdn.com/40x30/br.png" width="28" height="21" hspace="4" alt="Português (Brasil)">
  </a>
  <a href="docs/README.es-ES.md">
    <img src="https://flagcdn.com/40x30/es.png" width="28" height="21" hspace="4" alt="Español">
  </a>
</p>


## About Computatus Laravel Support

> **Note:** This repository contains the Support package of the Computatus SDK. It is meant to be installed as a dependency of Laravel applications, not used as a standalone application.

**Computatus Laravel Support** is the support package of the Computatus SDK for Laravel applications. Its goal is to gather, in one place, the helpers, utilities and extensions shared by Computatus projects, built on top of Laravel's support layer (collections, strings, facades and service providers), so each project does not have to reimplement them.

This project is based on the [Laravel Framework](https://laravel.com/) ([laravel/framework](https://github.com/laravel/framework)), more specifically on its support component (`illuminate/support`), and builds on its concepts and usage.

> ⚠️ **Early stage project.** The API, structure and requirements described below may still change.

## Learning

Installation, configuration and usage documentation will be added as the package 
evolves. For now, this README is the main reference for the project.

The package uses the `Computatus\Sdk\Laravel\Support` namespace, autoloaded from `src/`.

Since the package builds on Laravel's support layer, the official Laravel 
documentation is the best starting point:

- [Laravel Documentation](https://laravel.com/docs)
- [Package Development](https://laravel.com/docs/packages)

Repository: [computatus/sdk.laravel.support.php](https://github.com/computatus/sdk.laravel.support.php)

## Testing

Tests are written with [Pest](https://pestphp.com/) on top of
[Orchestra Testbench](https://github.com/orchestral/testbench),
and run against SQLite and PostgreSQL:

```bash
composer pest:run          # SQLite, then PostgreSQL
composer pest:run:sqlite   # SQLite in memory
composer pest:run:pgsql    # PostgreSQL in Docker (started and removed by the script)
```

## Version Information

The package is being built for **Laravel 13** and requires **PHP 8.4 or higher**.

Version | Illuminate | Status                        | PHP Version
:-------|:-----------|:------------------------------|:-----------
0.x     | 13.x       | In development :construction: | >= 8.4

## Contributing

Contributions from the team are welcome. Create a branch from `master`, 
make your changes and open a merge/pull request for review.

## Credits

- Based on the [Laravel Framework](https://github.com/laravel/framework), by [Taylor Otwell](https://github.com/taylorotwell) and [its contributors](https://github.com/laravel/framework/graphs/contributors)

## Code of Conduct

Be respectful and constructive in issues, reviews and discussions.
Laravel's [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct)
is a good reference for what is expected.

## Security Vulnerabilities

If you discover a security vulnerability, please do not open a public issue. 
Report it directly to the Computatus team so it can be addressed promptly.

## License

**Computatus Laravel Support** is open source software licensed under 
the [MIT LICENSE](LICENSE.md), the same license as the Laravel Framework.
