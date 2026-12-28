# 🔭 ARA 5829 · Curador · Telescopios y Binoculares

[![CI](https://github.com/allyxzs/ara5829/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5829/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5829/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5829/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5829/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Telescopios y Binoculares** en el rol de **Curador**. **Función:** Planificador de accesorios de observación. Cura selecciones con criterios, rankings personales y notas locales.

- 🔭 Planificador de accesorios de observación
- 🔭 Telescopios y Binoculares: clasifica favoritos con tus propios criterios
- 🔭 Prepara linterna roja, ropa abrigada y tu lista
- 🔭 Registra lo que viste y revisa la sesión después

## Captura
![ARA 5829 screenshot](docs/screenshot.png)

## Demostración
![ARA 5829 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5829.cr` with specs in `spec/ara5829_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
