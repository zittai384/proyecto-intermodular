# 1.4 Requisitos y matriz de trazabilidad (RA1.4)

## Requisitos funcionales (RF)

| ID | Requisito | Descripción | Prioridad |
| --- | --- | --- | --- |
| **RF-001** | Gestión de aparcamientos | Permitir al administrador dar de alta, editar, consultar y desactivar parkings o zonas con su nombre, dirección, coordenadas y capacidad total. | Alta |
| **RF-002** | Consulta y filtrado en mapa | Permitir a cualquier usuario visualizar los aparcamientos en un mapa interactivo y filtrarlos por disponibilidad, zona o cercanía. | Alta |
| **RF-003** | Actualización de plazas en tiempo real | Actualizar el contador de plazas libres cuando lleguen eventos de ocupación desde el simulador o desde el panel de operador. | Alta |
| **RF-004** | Panel de administración autenticado | Ofrecer un panel web restringido por usuario y contraseña para operadores autorizados de los aparcamientos. | Alta |
| **RF-005** | Histórico de ocupación | Registrar periódicamente los cambios de ocupación para consultar estadísticas básicas por franja horaria. | Media |
| **RF-006** | Ingesta mediante protocolo MQTT | Recibir mensajes JSON de entrada/salida de vehículos a través de un broker MQTT y reflejarlos en caché y base de datos. | Media |

## Requisitos no funcionales (RNF)

| ID | Requisito | Descripción | Prioridad |
| --- | --- | --- | --- |
| **RNF-001** | Tiempo de respuesta rápido | Las consultas de disponibilidad de plazas deben cargarse en menos de 2 segundos apoyándose en caché Redis. | Alta |
| **RNF-002** | Diseño *responsive* | La interfaz web debe adaptarse correctamente a pantallas de móvil, tablet y ordenador de escritorio. | Alta |
| **RNF-003** | Copia de seguridad diaria automática | Ejecutar un respaldo diario automatizado de la base de datos PostgreSQL y de la configuración crítica. | Alta |
| **RNF-004** | Comunicaciones cifradas HTTPS | Todo el tráfico web y de la API debe servirse cifrado mediante HTTPS/TLS a través del proxy inverso Nginx. | Alta |
| **RNF-005** | Despliegue reproducible en Docker | Todos los servicios deben levantarse de forma automatizada mediante `docker compose up -d` con variables de entorno en `.env`. | Alta |
| **RNF-006** | Monitorización y registro de logs | Centralizar logs de acceso/error y supervisar el estado de salud (*healthcheck*) de los contenedores. | Media |

## Requisitos del negocio (RN)

| ID | Requisito | Descripción | Prioridad |
| --- | --- | --- | --- |
| **RN-001** | Reducción del tráfico de búsqueda | Facilitar la localización rápida de plazas libres en Crevillent, priorizando los parkings disuasorios cuando el centro esté completo. | Alta |
| **RN-002** | Cumplimiento RGPD / LOPDGDD | Garantizar que los conductores consulten plazas sin ceder datos personales innecesarios y proteger las cuentas administrativas conforme al RGPD. | Alta |
| **RN-003** | Cero coste en licencias | Utilizar exclusivamente tecnologías *open source* para no generar costes de licencia al municipio o entidad gestora. | Alta |
| **RN-004** | Acceso público sin barreras | La consulta ciudadana de aparcamientos libres no debe requerir registro previo ni instalación de aplicación nativa. | Media |

## Cobertura por módulos de 2.º ASIR

- **ASGBD (Administración de Sistemas Gestores de Bases de Datos)**: diseño del esquema relacional y geoespacial en **PostgreSQL + PostGIS**, gestión de usuarios/privilegios de BD, optimización de consultas e implementación de copias de seguridad (`pg_dump`).
- **ASO (Administración de Sistemas Operativos)**: administración del servidor **Ubuntu Server**, gestión de usuarios, permisos, automatización mediante scripts/cron y orquestación de contenedores **Docker**.
- **IAW (Implantación de Aplicaciones Web)**: implantación del frontend web *responsive* con mapa Leaflet, despliegue de la API REST con **FastAPI** y control de versiones con Git/GitHub + documentación MkDocs.
- **Servicios de Red e Internet**: configuración del proxy inverso **Nginx**, resolución de nombres/puertos, broker de mensajería **MQTT** y consumo de servicios HTTP/REST.
- **Seguridad y Alta Disponibilidad**: cifrado **HTTPS/TLS**, aislamiento de contenedores en redes internas Docker, gestión segura de credenciales (`.env`), autenticación administrativa, *healthchecks* y política de backups.

## Matriz de trazabilidad de requisitos

La matriz relaciona cada requisito definido con los módulos de 2.º ASIR que lo cubren y su estado actual de planificación:

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | --- |
| **RF-001** | Sistema de gestión de aparcamientos (CRUD) | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Consulta y filtrado de plazas en mapa interactivo | Funcional | ✓ | - | ✓ | ✓ | - | Planificado |
| **RF-003** | Actualización de plazas libres en tiempo real | Funcional | ✓ | - | ✓ | ✓ | - | Planificado |
| **RF-004** | Panel de administración autenticado | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-005** | Registro histórico de ocupación | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-006** | Ingesta de eventos de sensores/simulador vía MQTT | Funcional | - | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-001** | Tiempo de carga < 2 segundos mediante caché | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño web *responsive* multiplataforma | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Backup diario automático de base de datos | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Cifrado obligatorio HTTPS/TLS en proxy inverso | No funcional | - | ✓ | - | ✓ | ✓ | Planificado |
| **RNF-005** | Despliegue reproducible con Docker Compose | No funcional | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-006** | Monitorización de estado y logs de servicios | No funcional | - | ✓ | - | ✓ | ✓ | Planificado |
| **RN-001** | Reducir tráfico de agitación en Crevillent | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Cumplimiento de normativa RGPD / LOPDGDD | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
| **RN-003** | Uso exclusivo de software libre (*open source*) | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RN-004** | Acceso ciudadano sin registro previo | Negocio | - | - | ✓ | ✓ | - | Planificado |