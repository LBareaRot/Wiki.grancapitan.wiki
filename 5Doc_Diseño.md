# 5. Diseño del Sistema: SGC Lavadero ⚙️
## 5.1. Diseño General: Arquitectura y Capas
El proyecto consiste en el desarrollo de un Sistema Integral de Gestión de Citas (SGC) para un lavadero de vehículos, implementado bajo una Arquitectura de Servicios Distribuidos con un backend centralizado.

La solución adopta un API-First Design, donde la API RESTful de Spring Boot actúa como la única Capa de Lógica de Negocio (BLL) y el punto de acceso para todas las interfaces de usuario.

### 🏛️ Modelo Arquitectónico de Cuatro Capas
El sistema se estructura en un modelo de cuatro capas que garantiza la escalabilidad, la mantenibilidad y la coherencia de los datos en tiempo real:

* Capa de Presentación Policanal (Frontends): Múltiples interfaces adaptadas al entorno (Web, Móvil, Escritorio) para cubrir las necesidades de clientes y administradores.

* Capa de Servicios de Aplicación (API REST): Responsable de la validación, la lógica transaccional, la Clasificación Inteligente de Vehículos y la integración con servicios externos (SMTP para emails, Google Services).

* Capa de Persistencia (BBDD): MySQL 8.x como fuente única de verdad (Single Source of Truth) para el almacenamiento de datos relacionales (citas, tarifas, clientes, logs).

* Capa de Infraestructura (DevOps): Uso de Docker y Docker Compose para la containerización, asegurando la portabilidad y el despliegue coherente del stack completo.

### Diagrama Conceptual
Un diagrama visualiza el principio de Separación de Responsabilidades y el flujo de datos:
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend Web  │    │  App Android    │    │  Panel JavaFX   │
│   (Clientes)    │    │   (Clientes)    │    │ (Administrador) │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼─────────────┐
                    │     API REST Spring       │
                    │        Boot 3.x           │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │      MySQL Database       │
                    │     (Datos centralizados) │
                    └───────────────────────────┘
```

## 5.2. Diseño Detallado: Implementación Técnica
### 5.2.1. Arquitectura de Componentes y Flujo de Datos
Se define el rol específico de cada componente, las tecnologías utilizadas y su propósito dentro del ciclo de vida de la aplicación.
| Componente | Rol en el Sistema | Tecnologías Clave | Protocolo de Comunicación | Propósito y Contribución |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend Web** | Capa de Presentación Pública. | Thymeleaf, HTML5, CSS Grid/Flexbox. | HTTP(S) hacia API REST. | Provee el **Portal de Reservas** público. Diseño **Mobile-First** y *responsive* con Thymeleaf y CSS Grid. |
| **App Android** | Capa de Presentación Móvil Nativa. | Java Nativo, Retrofit. | HTTP(S) hacia API REST. | Ofrece una **Experiencia de Usuario (UX)** optimizada. Retrofit gestiona las peticiones HTTP con alto rendimiento. |
| **Panel JavaFX** | Capa de Presentación Administrativa. | JavaFX, Scene Builder. | HTTP(S) hacia API REST. | Herramienta de escritorio para la **gestión avanzada** (CRUD de citas, tarifas y horarios). |
| **API RESTful** | **Backbone: Lógica de Negocio Centralizada.** | Spring Boot 3.x (MVC, Data JPA), Java Mail. | JDBC hacia BBDD. | Centraliza la **Inteligencia de Negocio** (Clasificación Vehicular, Scheduler) y es el único punto de contacto con la BBDD. |
| **MySQL Database** | Capa de Persistencia (*Single Source of Truth*). | MySQL 8.x. | JDBC (JPA). | Almacena de forma **relacional** y persistente toda la información crítica del sistema. |
| **Docker / Compose** | Capa de Infraestructura (**DevOps**). | Docker, Docker Compose. | N/A | Facilita la **containerización** y el despliegue del *stack* completo en un único comando, asegurando la **consistencia** del entorno. |

### 5.2.2. Diseño de Lógica Central (Funcionalidades Clave)

**A. Clasificación Automática de Vehículos 🚗**
Implementación: Módulo dentro de la API REST (Service Layer).

* Objetivo: Determinar automáticamente la tarifa y el tiempo de servicio requerido al recibir el tipo de vehículo del cliente.

* Mecanismo: El frontend envía la información y la API aplica la lógica condicional (e.g., Turismo → Toggle Sedán/Ranchera) para devolver la categoría de servicio final.

**B. Sistema de Notificaciones Asíncronas 📧**
* Tecnología: Java Mail orquestado por la API REST.

* Funcionalidades: Envío de confirmaciones transaccionales inmediatas y activación de un Scheduler de Spring para el envío programado de recordatorios de cita (ej. 24h antes), minimizando ausencias (no-shows).

 **C. Gestión Flexible de Horarios y Disponibilidad**
* Lógica: La API valida las solicitudes de reserva consultando en tiempo real la MySQL Database.

* Propósito: Garantizar que el slot solicitado por el cliente esté libre, considerando la duración variable del servicio según la clasificación del vehículo.

### 5.2.3. Estructura de la API REST (Controladores)

(CREANDO)

### 5.2.4. Modelo de Datos Clave (Entidades JPA)

(CREANDO)