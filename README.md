# 📊 Monitoring Lab

Plataforma de observabilidad basada en **Prometheus** y **Grafana** diseñada para monitorizar aplicaciones Docker e infraestructura Cloud siguiendo buenas prácticas DevOps.

El objetivo de este proyecto es construir una plataforma de monitorización reutilizable, desacoplada de cualquier aplicación y preparada para integrarse en diferentes entornos.

---

# 🎯 Objetivos

* Monitorizar la infraestructura.
* Monitorizar contenedores Docker.
* Monitorizar aplicaciones.
* Centralizar métricas en Prometheus.
* Visualizar métricas mediante Grafana.
* Crear dashboards reutilizables.
* Configurar una plataforma completamente automatizada.

---

# 🏗️ Arquitectura

```text
                    Grafana
                        │
                        ▼
                  Prometheus
                 /          \
                /            \
      Node Exporter      cAdvisor
             │                │
             └────── EC2 / Docker ──────┘
```

---

# 📂 Estructura del proyecto

```text
monitoring-lab/
│
├── docker-compose/
│   └── docker-compose.yml
│
├── prometheus/
│   └── prometheus.yml
│
└── grafana/
    ├── dashboards/
    └── provisioning/
        ├── dashboards/
        └── datasources/
```

---

# 📦 Componentes

## Prometheus

Responsable de recopilar y almacenar todas las métricas de infraestructura y aplicaciones.

---

## Grafana

Herramienta de visualización utilizada para construir dashboards, paneles de control y alertas.

---

## Node Exporter

Exporta métricas del sistema operativo:

* CPU
* Memoria
* Disco
* Red
* Sistema de archivos
* Load Average

---

## cAdvisor

Exporta métricas de Docker:

* CPU por contenedor
* Memoria
* Red
* Disco
* Estado de los contenedores
* Reinicios

---

# 📈 Dashboards previstos

Durante el desarrollo del laboratorio se implementarán diferentes paneles para monitorizar:

* Infraestructura.
* Contenedores Docker.
* Aplicación TaskFlow.
* Pipeline CI/CD.
* Despliegues Blue/Green.
* Rollbacks automáticos.
* Rendimiento del sistema.

---

# 🛠️ Tecnologías

* Docker
* Docker Compose
* Prometheus
* Grafana
* Node Exporter
* cAdvisor

---

# 🗺️ Roadmap

* [x] Creación de la estructura del proyecto.
* [ ] Configuración de Docker Compose.
* [ ] Instalación de Prometheus.
* [ ] Instalación de Grafana.
* [ ] Integración de Node Exporter.
* [ ] Integración de cAdvisor.
* [ ] Creación de dashboards.
* [ ] Configuración de alertas.
* [ ] Monitorización del pipeline CI/CD.
* [ ] Métricas de la aplicación.

---

# 🎯 Objetivo final

El propósito de este repositorio es desarrollar una plataforma de observabilidad completamente independiente de la aplicación, reutilizable en cualquier proyecto basado en Docker y preparada para evolucionar junto al laboratorio DevOps mediante la incorporación de Infraestructura como Código (Terraform), monitorización avanzada y despliegues en la nube.

---

# 📚 Proyecto relacionado

Esta plataforma forma parte del laboratorio DevOps desarrollado en:

**devops-lab**

Mientras que **devops-lab** se centra en la integración y despliegue continuo (CI/CD), este repositorio está orientado exclusivamente a la observabilidad y monitorización de la infraestructura y las aplicaciones.
