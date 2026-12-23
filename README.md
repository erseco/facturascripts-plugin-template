# PluginTemplate para FacturaScripts

[![CI](https://github.com/erseco/facturascripts-plugin-template/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/erseco/facturascripts-plugin-template/actions/workflows/ci.yml)
[![Cobertura](https://codecov.io/gh/erseco/facturascripts-plugin-template/branch/main/graph/badge.svg)](https://codecov.io/gh/erseco/facturascripts-plugin-template)
[![FacturaScripts mínimo](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-template%2Fmain%2Ffacturascripts.ini&search=min_version%5Cs*%3D%5Cs*(%5B%5Cd.%5D%2B)&replace=%E2%89%A5%20%241&label=FacturaScripts&color=007bff)](https://facturascripts.com)

Plantilla base para crear plugins de FacturaScripts con una estructura mínima, tests, Docker y workflows de CI/release.

## Qué incluye

- **Estructura base**: `Init`, controladores, modelo, tabla XML y traducciones de ejemplo
- **Entorno Docker**: arranque rápido para desarrollar sobre FacturaScripts
- **Tests de ejemplo**: base para pruebas de plugin con PHPUnit
- **CI y releases**: workflows preparados para validar y empaquetar el plugin
- **Compatibilidad declarada**: FacturaScripts 2025 y PHP 8.1 o superior

## Instalación

1. Usa este repositorio como base para tu plugin
2. Renombra `PluginTemplate` al nombre real de tu plugin
3. Actualiza namespaces, `facturascripts.ini`, `README` y textos de traducción
4. Revisa las cabeceras de licencia y autoría antes de publicar

## Desarrollo

- `make upd`
- `make lint`
- `make test`
- `make format`
- `make package VERSION=1.0.0`

## Licencia

LGPL-3.0. Ver [LICENSE](LICENSE) para más detalles.
