# Historial de cambios

Formato basado en Keep a Changelog. Versionado semantico (MAJOR.MINOR.PATCH).

## [1.2.2] - 2026-12-08
### Corregido
- Se revierte el error introducido a proposito en `sumar` (resta en lugar de sumar). Jenkins, CircleCI y GitHub Actions lo detectaron en la etapa de pruebas y bloquearon la construccion de imagenes.
### Agregado
- CHANGELOG con todas las versiones etiquetadas.

## [1.2.1] - 2026-12-08
### Corregido
- Publicacion en GitHub Container Registry: la imagen ahora lleva la etiqueta `org.opencontainers.image.source`, sin la cual GHCR respondia `denied`.

## [1.2.0] - 2026-12-08
### Agregado
- CircleCI (`.circleci/config.yml`): jobs `pruebas` y `contenedores` con prueba de comunicacion api -> db.
- GitHub Actions: job `publicar` que sube `ghcr.io/derlyrg2907/calculadora-api` desde `main` y desde etiquetas `v*`.
### Cambiado
- En GitHub Actions el job `docker` ahora depende de `pruebas`.

## [1.1.0] - 2026-12-08
### Agregado
- `Jenkinsfile` del proyecto: pruebas en contenedor efimero, construccion de los dos contenedores y prueba de comunicacion api -> db.
- Disparo automatico con Poll SCM cada 2 minutos.
- Carpeta `jenkins/`: Jenkins LTS con JCasC, credencial `db-password` y volumen persistente.
### Cambiado
- Jenkins pasa del ejercicio `inventario-ci` (Entrega 2) al repositorio del proyecto, segun la retroalimentacion.

## [1.0.0] - 2026-11-24
### Agregado
- Entrega 1: API Flask y PostgreSQL en dos contenedores con Docker Compose, red propia, volumen y variables en `.env`.
- `.env.example`, `.dockerignore` y README con los comandos para levantar los contenedores.
- GitHub Actions construye las imagenes y prueba la comunicacion entre contenedores.

## [0.4.0] - 2026-11-10
### Agregado
- Configuracion por ambiente (`config.py`) y primer pipeline de GitHub Actions con pytest.

## [0.3.0] - 2026-11-10
### Agregado
- Funcion `potencia` (pull request #1).

## [0.2.1] - 2026-11-10
### Corregido
- Revert de un error en `sumar` sin reescribir el historial.

## [0.2.0] - 2026-11-10
### Agregado
- Funciones `multiplicar` y `dividir`, con conflicto de fusion resuelto.

## [0.1.0] - 2026-11-10
### Agregado
- Calculadora con `sumar`, `restar` y sus pruebas.
