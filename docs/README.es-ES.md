<p align="center">
  <img src="../assets/img/logo.svg" height="120" vspace="10" alt="Computatus Laravel Support">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-en%20desarrollo-orange.svg" alt="Status">
  <img src="https://img.shields.io/badge/PHP-%3E%3D%208.4-777BB4.svg" alt="PHP Version">
  <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20.svg" alt="Laravel Version">
</p>

<p align="center">
  <a href="../README.md">
    <img src="https://flagcdn.com/40x30/us.png" width="28" height="21" hspace="4" alt="English">
  </a>
  <a href="README.pt-BR.md">
    <img src="https://flagcdn.com/40x30/br.png" width="28" height="21" hspace="4" alt="Português (Brasil)">
  </a>
  <a href="README.es-ES.md">
    <img src="https://flagcdn.com/40x30/es.png" width="28" height="21" hspace="4" alt="Español">
  </a>
</p>

## Acerca de Computatus Laravel Support

> **Nota:** Este repositorio contiene el paquete Support del Computatus SDK. Está pensado para instalarse como dependencia de aplicaciones Laravel, no para usarse como una aplicación independiente.

**Computatus Laravel Support** es el paquete de soporte del Computatus SDK para aplicaciones Laravel. Su objetivo es reunir, en un solo lugar, los helpers, utilidades y extensiones compartidos por los proyectos Computatus, construidos sobre la capa de soporte de Laravel (collections, strings, facades y service providers), para que cada proyecto no tenga que reimplementarlos.

Este proyecto está basado en el [Laravel Framework](https://laravel.com/) ([laravel/framework](https://github.com/laravel/framework)), más específicamente en su componente de soporte (`illuminate/support`), y parte de sus conceptos y de su forma de uso.

> ⚠️ **Proyecto en fase inicial.** La API, la estructura y los requisitos descritos a continuación aún pueden cambiar.

## Aprendizaje

La documentación de instalación, configuración y uso se agregará a medida que el paquete
evolucione. Por ahora, este README es la referencia principal del proyecto.

El paquete usa el namespace `Computatus\Sdk\Laravel\Support`, con autoload desde `src/`.

Como el paquete se construye sobre la capa de soporte de Laravel, la documentación
oficial de Laravel es el mejor punto de partida:

- [Documentación de Laravel](https://laravel.com/docs)
- [Desarrollo de paquetes](https://laravel.com/docs/packages)

Repositorio: [computatus/sdk.laravel.support.php](https://github.com/computatus/sdk.laravel.support.php)

## Pruebas

Las pruebas están escritas con [Pest](https://pestphp.com/) sobre
[Orchestra Testbench](https://github.com/orchestral/testbench)
y se ejecutan en SQLite y PostgreSQL:

```bash
composer pest:run          # SQLite, luego PostgreSQL
composer pest:run:sqlite   # SQLite en memoria
composer pest:run:pgsql    # PostgreSQL en Docker (iniciado y eliminado por el script)
```

## Información de versiones

El paquete se está desarrollando para **Laravel 13** y requiere **PHP 8.4 o superior**.

Versión | Illuminate | Estado                       | Versión de PHP
:-------|:-----------|:-----------------------------|:--------------
0.x     | 13.x       | En desarrollo :construction: | >= 8.4

## Contribuir

Las contribuciones del equipo son bienvenidas. Crea una rama a partir de `master`,
realiza tus cambios y abre un merge/pull request para revisión.

## Créditos

- Basado en el [Laravel Framework](https://github.com/laravel/framework), de [Taylor Otwell](https://github.com/taylorotwell) y [sus contribuidores](https://github.com/laravel/framework/graphs/contributors)

## Código de conducta

Sé respetuoso y constructivo en issues, revisiones y discusiones.
El [Código de Conducta](https://laravel.com/docs/contributions#code-of-conduct) de Laravel
es una buena referencia de lo que se espera.

## Vulnerabilidades de seguridad

Si descubres una vulnerabilidad de seguridad, no abras un issue público.
Repórtala directamente al equipo Computatus para que pueda atenderse con rapidez.

## Licencia

**Computatus Laravel Support** es software open source licenciado bajo
la [MIT LICENSE](../LICENSE.md), la misma licencia del Laravel Framework.
