# Entorno tecnológico

En esta página se documenta el entorno tecnológico inicial previsto para el desarrollo, despliegue y administración de la aplicación de consulta de **aparcamientos libres en una ciudad**.

## Sistemas operativos previstos

| Ámbito | Sistema operativo elegido | Justificación |
| --- | --- | --- |
| **Servidores de producción** | Ubuntu Server 24.04 LTS | Estabilidad, soporte a largo plazo (LTS), bajo consumo y amplia compatibilidad con Docker y servicios de red. |
| **Desarrollo y administración** | Windows 11 y Ubuntu Desktop | Trabajo local en Windows 11 con PowerShell/VS Code y entornos Linux (aula o máquina virtual) mediante Bash y SSH. |
| **Dispositivos cliente** | Multiplataforma (navegador web) | Acceso mediante navegador en PC, Android e iOS gracias al diseño web *responsive*, sin requerir instalación nativa. |

## Herramientas de desarrollo y administración

- **Visual Studio Code**: editor principal para la redacción de la documentación en Markdown, ficheros YAML/Docker y código fuente de la aplicación.
- **Git y GitHub (junto con GitHub CLI `gh`)**: control de versiones distribuido, seguimiento de commits y sincronización entre el repositorio local y remoto mediante HTTPS.
- **Python 3.12 (`.venv`) y MkDocs Material**: entorno virtual aislado para construir, previsualizar en local (`mkdocs serve`) y publicar la documentación técnica.
- **Docker y Docker Compose**: aislamiento y orquestación de los distintos servicios de la aplicación para reproducir el mismo entorno en desarrollo y producción.
- **OpenSSH y utilidades HTTP (`curl`, DevTools)**: administración remota segura de los servidores Linux y comprobación de endpoints REST y cabeceras HTTP.

## Tecnologías previstas

- **Frontend web**: HTML5, CSS3 y JavaScript con **Leaflet** sobre **OpenStreetMap** para representar el mapa de la ciudad y la disponibilidad de cada aparcamiento en tiempo real.
- **Backend / API REST**: **Python con FastAPI**, encargado de servir los endpoints de consulta de plazas libres, filtrado por zona y actualización de ocupación.
- **Base de datos**: **PostgreSQL** con la extensión **PostGIS** para almacenar la información de los parkings, coordenadas geográficas, capacidades e histórico.
- **Caché y mensajería en tiempo real**: **Redis** para consultar con baja latencia el estado actual de ocupación y protocolo **MQTT** para recibir eventos de entrada/salida desde sensores o simuladores.
- **Servidor web y proxy inverso**: **Nginx**, responsable de servir el contenido estático, enrutar peticiones a la API y gestionar el cifrado **HTTPS/TLS**.

## Servicios o componentes que inicialmente se consideran necesarios

1. **Proxy inverso y terminación TLS (Nginx)**: punto único de entrada HTTPS para el frontend y la API REST.
2. **Servicio Backend / API REST**: lógica de negocio, cálculo de plazas disponibles y validación de datos.
3. **Base de datos relacional y geoespacial (PostgreSQL + PostGIS)**: persistencia de aparcamientos, ubicaciones y registro histórico.
4. **Caché de estado en memoria (Redis)**: lectura rápida de ocupación en tiempo real para evitar sobrecargar la base de datos ante muchas consultas simultáneas.
5. **Servicio simulador / ingesta MQTT**: generador inicial de eventos de ocupación de vehículos para pruebas antes de conectar sensores reales.
6. **Monitorización y registro de logs**: supervisión básica de disponibilidad de contenedores, consumo de recursos y trazas de error.
7. **Copias de seguridad automatizadas**: respaldo periódico de la base de datos y de la configuración del sistema.

## Observaciones y decisiones técnicas iniciales

!!! note "Decisiones clave de arquitectura y seguridad"
    - **Despliegue en contenedores**: cada componente funcionará en su propio contenedor Docker gestionado con `docker-compose.yml` para facilitar la portabilidad y el mantenimiento.
    - **Datos simulados en la fase inicial**: al no contar inicialmente con sensores IoT físicos instalados en la vía pública, la arquitectura se validará con un simulador de plazas y conjuntos de datos abiertos municipales.
    - **Seguridad y gestión de secretos**: las comunicaciones externas irán cifradas con HTTPS, los contenedores se comunicarán por una red interna aislada y las credenciales se almacenarán en archivos `.env` excluidos del repositorio mediante `.gitignore`.
    - **Aislamiento del entorno de documentación**: las dependencias de MkDocs se instalan en un entorno virtual `.venv` excluido de Git en `.gitignore` y listadas en `requirements.txt` para facilitar su reproducción en cualquier equipo.