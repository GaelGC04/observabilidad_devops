# Implementación de solución de observabilidad con Prometheus y Grafana

## Integrantes:
* **Sara Cecilia Lopez Solis**
* **Sebastián Quiñonez Nava**
* **Marco Antonio Pinedo del Río**
* **Jorge Gael García Castorena**
---

## Descripción del proyecto
Este repositorio contiene la configuración y los archivos necesarios para desplegar una solución completa de observabilidad en un entorno de producción sobre un servidor AWS EC2. Esta arquitectura permite el monitoreo continuo de los recursos del servidor y de los contenedores de Docker.

El sistema recolecta métricas, visualiza indicadores clave de rendimiento mediante paneles y gestiona notificaciones por correo electrónico ante incidentes críticos.

## Arquitectura
La solución está construida sobre un entorno de contenedores gestionado con Docker compose e incluye los siguientes componentes:

* **Prometheus:** Motor principal para la recolección de métricas mediante el modelo de scraping.
* **Grafana:** Plataforma de visualización para los dashboards de monitoreo.
* **Alertmanager:** Gestor de enrutamiento y envío de alertas por correo electrónico mediante SMTP.
* **Node Exporter:** Recolector de métricas a nivel de sistema operativo.
* **cAdvisor:** Recolector de métricas de uso de recursos por cada contenedor de Docker.
* **Blackbox Exporter:** Sonda para la verificación de disponibilidad HTTP de servicios web.

### Aplicaciones monitoreadas
* **Django + Apache:** Monitoreado a través del endpoint `/metrics` utilizando `django-prometheus`.
* **Tomcat / Java:** Monitoreado mediante la exposición de métricas de la JVM en el puerto 9404.
* **WordPress:** Monitoreo de disponibilidad HTTP con Blackbox exporter.
* **MariaDB:** Monitoreado a nivel de base de datos utilizando `mysqld-exporter`.
