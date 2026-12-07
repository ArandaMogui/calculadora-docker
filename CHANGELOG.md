# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y este proyecto adhiere a [Versionado Semántico](https://semver.org/lang/es/).

## [3.0.0] - 2026-12-06
### Agregado
- Pipeline de Integración y Entrega Continua en **CircleCI** (`.circleci/config.yml`) con Flake8, Pytest en contenedor `python:3.12.7-slim`, pruebas de integración y publicación automática en **Docker Hub**.
- Archivo `Dockerfile.db` y etiquetado parametrizado por build y commit (`IMAGE_TAG`) para ambas imágenes (`calculadora-app` y `calculadora-db`).
- Archivo `CHANGELOG.md` y etiquetas anotadas en Git bajo versionado semántico.
### Cambiado
- Actualización de `.github/workflows/docker-build.yml` en **GitHub Actions** para ejecutar Flake8, Pytest con artefacto JUnit, build de ambas imágenes y pruebas de integración.
- Actualización de `Jenkinsfile` para construir y etiquetar `calculadora-app` y `calculadora-db` y validar bloqueo ante fallos controlados.

## [2.1.0] - 2026-12-05
### Corregido
- Adaptación de la etapa de integración en `Jenkinsfile` (`3951eaf`) usando `docker compose exec` para resolver el aislamiento de red en Docker-out-of-Docker.
- Parametrización del puerto local de PostgreSQL (`POSTGRES_HOST_PORT=15432` en `5e5a006`).
- Reemplazo de evidencias por capturas reales de Jenkins (`4fcabc8`) y ajuste de `Poll SCM` a `H/2 * * * *`.

## [2.0.0] - 2026-11-24
### Agregado
- Infraestructura Jenkins LTS en Docker (`Dockerfile.jenkins`, `docker-compose.jenkins.yml`) con volumen `jenkins_home_data` y socket binding.
- Pipeline declarativo (`Jenkinsfile`) con gestión segura de credenciales (`Credentials Binding`), Flake8 y suite de 11 pruebas Pytest (`5977196`).

## [1.0.0] - 2026-11-10
### Agregado
- Aplicación Calculadora en Python 3.12.7 / Flask 3.1.1 (`app/app.py`) con persistencia en PostgreSQL 16.6.
- Contenerización multi-contenedor (`Dockerfile`, `docker-compose.yml`), red bridge `calculator-network`, volumen `postgres-data` y flujo inicial de GitHub Actions.