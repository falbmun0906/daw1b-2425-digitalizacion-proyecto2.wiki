# Robot Maintenance Tracker

## 1. Overview

**Robot Maintenance Tracker** es una aplicación desarrollada en **Kotlin** con el objetivo de **digitalizar la gestión de mantenimiento de brazos robóticos** en entornos industriales.

Este software responde a los desafíos de **trazabilidad, coordinación y eficiencia** en el mantenimiento técnico de equipos críticos para la producción.

Forma parte de una estrategia más amplia de digitalización de la empresa ficticia **RoboLine S.A.**, como **primer paso hacia una infraestructura de producción inteligente (Industria 4.0)**.

---

## 2. Getting Started

### Requisitos

- JDK 17 o superior  
- IntelliJ IDEA (recomendado) o cualquier IDE compatible con Kotlin  
- Git  
- SQLite (en futuras versiones)

### Pasos de instalación

1. Clona el repositorio:  
   _aquí va código bash_  
   git clone https://github.com/falbmun0906/daw1b-2425-digitalizacion-proyecto2.git

2. Abre el proyecto con IntelliJ IDEA y ejecuta `Main.kt`.

3. Asegúrate de tener un archivo SQLite con estructura compatible (ver sección de Base de Datos).  
   *(Actualmente los datos se exportan en formato `.json` y `.txt`, pero la integración con SQLite está planificada.)*

---

## 3. Arquitectura del Proyecto

El proyecto sigue una arquitectura simple basada en el patrón **MVC**:

- `model/`: Contiene las clases de datos (`Robot`, `Mantenimiento`, etc.)
- `view/`: Interfaz visual desarrollada con **JavaFX**
- `controller/`: Gestión de la lógica y conexión entre vista y modelo
- `utils/`: Utilidades como la conexión a base de datos (en desarrollo)

---

## 4. Base de Datos

### Estado actual

Actualmente, **no se utiliza una base de datos SQLite**, sino que la información se **exporta en archivos `.json` y `.txt`**, organizados por entidad (robots, técnicos, mantenimientos). Esta solución permite una trazabilidad básica y persistencia de datos local.

### Plan futuro

Se prevé la integración de una base de datos **SQLite** con las siguientes tablas:

- `robots`: Información sobre los robots (modelo, ID, tipo)
- `mantenimientos`: Registros de mantenimientos realizados
- `tecnicos`: Información de técnicos asignados

Se aplicarán claves foráneas y restricciones para **garantizar la integridad de los datos**.

---

## 5. Guía para Desarrolladores

- Utiliza `val` por defecto en lugar de `var` cuando sea posible
- Aplica el formato de nombres **CamelCase** en clases y **snake_case** en bases de datos
- Comenta el código usando **KDoc**
- Los cambios deben enviarse mediante **pull requests**, con un título y descripción clara

---

## 6. To-Do List

- [ ] Añadir filtros por fecha de mantenimiento  
- [ ] Integrar sistema de notificaciones  
- [ ] Exportación de informes a PDF  
- [ ] Traducción de la interfaz a inglés  

---

## 🛠️ Devlog (Extracto inicial)

| Fecha       | Cambio realizado                                       | Justificación estratégica                                 |
|-------------|---------------------------------------------------------|-----------------------------------------------------------|
| 2025-03-05  | Inicio del proyecto. Definición de entidades principales | Mejora de trazabilidad y estructura lógica del sistema    |
| 2025-03-10  | Diseño inicial de la estructura del proyecto en Kotlin  | Organización del código y base para futuras extensiones   |
| 2025-03-18  | Implementación de clases Robot, Técnico y Mantenimiento | Separación de responsabilidades por entidad funcional     |
| 2025-03-25  | Lógica de gestión CRUD mediante consola                 | Sustitución de procesos manuales por automatización básica |
| 2025-04-01  | Exportación de datos a JSON y TXT                       | Persistencia de datos simple para auditoría y análisis    |
| 2025-04-10  | Documentación inicial con KDoc                          | Mejora de la mantenibilidad y apertura del código         |
| 2025-04-18  | Preparación del repositorio y subida a GitHub           | Profesionalización del software y visibilidad pública     |
| 2025-04-25  | Revisión del README y estructuración para código abierto| Mejora de la accesibilidad y potencial colaborativo       |
| 2025-05-01  | Planificación de integración futura con SQLite          | Evolución hacia un sistema de gestión de datos más robusto|