# 2. Entorno tecnológico

En esta página se documenta el entorno tecnológico inicial previsto para el desarrollo, despliegue y administración de **SmartPark Crevillent** (aplicación de consulta de aparcamientos libres en la ciudad).

## Sistemas operativos previstos

| Ámbito | Sistema operativo elegido | Justificación |
| --- | --- | --- |
| **Servidores de producción** | Ubuntu Server 24.04 LTS | Estabilidad, soporte a largo plazo (LTS), bajo consumo de recursos y plena compatibilidad con Docker Engine. |
| **Desarrollo y administración** | Windows 11 y Ubuntu Desktop | Trabajo local en Windows 11 con PowerShell y Visual Studio Code, junto con entornos Linux (aula/VM) vía Bash y SSH. |
| **Dispositivos cliente** | Multiplataforma (navegador web) | Acceso mediante navegador web *responsive* en PC, Android e iOS sin necesidad de instalar aplicación nativa. |

## Herramientas de desarrollo y administración

- **Visual Studio Code**: editor principal para la redacción de la memoria técnica en Markdown, configuración YAML/Docker y código fuente de la aplicación.
- **Git y GitHub (junto con GitHub CLI `gh`)**: control de versiones distribuido, historial de commits y sincronización entre entorno local y repositorio remoto por HTTPS.
- **Python 3.12 (`.venv`) y MkDocs Material**: entorno virtual aislado para construir, previsualizar en local (`mkdocs serve`) y publicar la documentación técnica en GitHub Pages.
- **Docker y Docker Compose**: empaquetado y orquestación reproducible de todos los servicios de la plataforma.
- **OpenSSH y utilidades HTTP/red (`curl`, DevTools)**: administración remota segura de los servidores Linux y comprobación de respuestas REST/TLS.

## Tecnologías previstas

- **Frontend web**: HTML5, CSS3 y JavaScript con librería **Leaflet** sobre mapas de **OpenStreetMap** para visualizar el mapa de Crevillent y el estado de cada aparcamiento.
- **Backend / API REST**: **Python con FastAPI** para exponer los endpoints de consulta de plazas libres, filtrado y administración.
- **Base de datos**: **PostgreSQL** con extensión **PostGIS** para gestionar los aparcamientos, coordenadas geográficas e histórico de ocupación.
- **Caché y mensajería en tiempo real**: **Redis** (caché de baja latencia para consulta inmediata de plazas) y **Eclipse Mosquitto (MQTT)** para recibir eventos de ocupación desde sensores o simuladores.
- **Servidor web y proxy inverso**: **Nginx**, encargado de servir el frontend estático, enrutar peticiones hacia la API y gestionar certificados **HTTPS/TLS**.

## Servicios o componentes que inicialmente se consideran necesarios

1. **Proxy inverso y terminación TLS (Nginx)**: punto único de entrada HTTPS para la web y la API REST.
2. **Servicio Backend / API REST (FastAPI)**: lógica de negocio, cálculo de plazas libres y autenticación del panel administrativo.
3. **Base de datos relacional y geoespacial (PostgreSQL + PostGIS)**: persistencia de aparcamientos, ubicaciones, capacidades e histórico.
4. **Caché de estado en memoria (Redis)**: entrega rápida del estado actual de plazas para cumplir el tiempo de carga inferior a 2 segundos.
5. **Broker MQTT y módulo simulador de ocupación**: recepción y simulación de eventos de entrada/salida de vehículos en fase piloto.
6. **Monitorización y registro de logs**: supervisión del estado de los contenedores (*healthchecks*), recursos y trazas de error.
7. **Servicio de copias de seguridad automatizadas**: ejecución diaria programada (`cron` + `pg_dump`) de respaldos de la base de datos.

## Observaciones y decisiones técnicas iniciales

!!! note "Decisiones clave de arquitectura y seguridad"
    - **Elección de Docker como plataforma**: frente a GNS3 y AWS, se opta por Docker y Docker Compose para mantener un entorno portátil, gratuito y reproducible entre desarrollo y producción.
    - **Uso inicial de datos simulados**: al no disponer de sensores IoT físicos en calle en esta fase inicial, se implementará un simulador de eventos MQTT para validar todo el flujo en tiempo real.
    - **Seguridad desde el diseño**: comunicaciones cifradas con HTTPS, redes internas aisladas entre contenedores y gestión de secretos mediante archivos `.env` excluidos de Git en `.gitignore`.
    - **Aislamiento de la documentación**: las dependencias de MkDocs se instalan en un entorno virtual `.venv` excluido en `.gitignore` y registradas en `requirements.txt`.