# Entorno tecnológico

En esta página se define el entorno tecnológico inicial previsto para el desarrollo, despliegue y administración de la aplicación de consulta de **aparcamientos libres en una ciudad**.

## Sistemas operativos previstos

- **Servidores de producción y despliegue**: **Ubuntu Server 24.04 LTS** (o Debian estable), elegido por su estabilidad, soporte a largo plazo, bajo consumo de recursos y facilidad para automatizar despliegues con contenedores.
- **Entorno de desarrollo y administración**: **Windows 11** (equipo de trabajo actual) y **Ubuntu Desktop** en máquina virtual o aula, utilizando PowerShell/Bash como terminales de administración.
- **Clientes finales**: navegador web multiplataforma (PC, Android e iOS) mediante aplicación web *responsive*, sin depender de un sistema operativo concreto en el dispositivo del usuario.

## Herramientas de desarrollo y administración

- **Visual Studio Code**: editor principal para el código de la aplicación, archivos de configuración YAML/Docker y redacción de la documentación en Markdown.
- **Git y GitHub (con GitHub CLI `gh`)**: control de versiones, historial de cambios y trabajo sincronizado entre entorno local y repositorio remoto.
- **Python (`.venv`) y MkDocs Material**: entorno virtual aislado para generar y previsualizar localmente la memoria técnica del proyecto.
- **Docker y Docker Compose**: empaquetado de servicios en contenedores para mantener entornos idénticos entre desarrollo y producción.
- **OpenSSH y herramientas de red/API (`curl`, navegador DevTools)**: administración remota segura de los servidores y verificación de respuestas HTTP/JSON de la API.

## Tecnologías previstas

- **Frontend web**: HTML5, CSS3 y JavaScript con librería de mapas interactivos (**Leaflet** sobre **OpenStreetMap**) para mostrar la ubicación y ocupación de cada aparcamiento.
- **Backend / API REST**: **Python con FastAPI** (o Node.js con Express) para exponer los endpoints de consulta de plazas libres, zonas y actualización de estado.
- **Base de datos**: **PostgreSQL** (con extensión **PostGIS** para consultas geoespaciales por cercanía) para almacenar parkings, coordenadas, tarifas y registro histórico.
- **Caché y mensajería en tiempo real**: **Redis** (para cachear el estado actual de plazas libres con baja latencia) y protocolo **MQTT** (para recibir actualizaciones de ocupación desde sensores o simuladores).
- **Servidor web y proxy inverso**: **Nginx**, encargado de servir el frontend estático, redirigir peticiones hacia la API y gestionar certificados **HTTPS/TLS**.

## Servicios o componentes que inicialmente se consideran necesarios

1. **Proxy inverso y terminación TLS (Nginx)**: punto único de entrada HTTPS para el frontend y la API.
2. **Servicio de API REST (Backend)**: lógica de negocio, cálculo de plazas disponibles y filtrado por zona o proximidad.
3. **Base de datos relacional y geoespacial (PostgreSQL + PostGIS)**: persistencia de aparcamientos, usuarios administradores y estadísticas.
4. **Almacén de estado en memoria (Redis)**: lectura rápida de disponibilidad en tiempo real sin sobrecargar la base de datos.
5. **Módulo simulador / ingesta de ocupación**: componente inicial para simular la entrada y salida de vehículos mientras no se conecten sensores físicos reales.
6. **Servicio de monitorización y registro de logs**: supervisión básica del estado de los contenedores, uso de CPU/RAM y errores de la API.
7. **Copias de seguridad automatizadas**: respaldo periódico de la base de datos y de los archivos de configuración.

## Observaciones y decisiones técnicas iniciales

- **Contenedorización con Docker**: se opta por desplegar cada componente en su propio contenedor mediante `docker-compose.yml` para aislar dependencias y facilitar la puesta en marcha en cualquier servidor Linux.
- **Uso de datos abiertos y simulados en la fase inicial**: al no disponer inicialmente de sensores IoT físicos en vía pública, se utilizará un simulador de eventos y/o conjuntos de datos abiertos municipales para validar la arquitectura completa.
- **Seguridad desde el diseño**: todas las comunicaciones externas irán cifradas con **HTTPS**, las credenciales y claves de base de datos se gestionarán mediante variables de entorno (`.env` excluido de Git mediante `.gitignore`) y se separará la red interna de los contenedores del acceso público.
- **Aislamiento de herramientas locales**: la documentación con MkDocs se ejecuta dentro de un entorno virtual Python (`.venv`) excluido del repositorio mediante `.gitignore` para no subir dependencias binarias a GitHub.