# 1.3 Definición del alcance (RA1.3)

## Alcance funcional

### Incluido en el proyecto

- Visualización en mapa interactivo de los aparcamientos y zonas habilitadas de Crevillent.
- Consulta en tiempo real del número de plazas libres, capacidad total y estado de ocupación mediante código de colores.
- Búsqueda y filtrado de aparcamientos por nombre, zona, disponibilidad o proximidad.
- Panel de administración autenticado para gestionar aparcamientos (alta, edición, cierre temporal) y actualizar plazas.
- Simulador de ocupación mediante eventos MQTT / API para validar el comportamiento dinámico del sistema.

### Excluido en esta primera fase

- Pasarela de pago online o cobro automático por matrícula.
- Reserva garantizada de plaza con barrera física automatizada.
- Aplicaciones móviles nativas independientes en Google Play / App Store (se cubre con web *responsive*).

## Alcance técnico

- **Plataforma de despliegue**: **Docker y Docker Compose** sobre servidor Linux (Ubuntu Server 24.04 LTS).
- **Componentes tecnológicos**:
  - **Frontend**: HTML5, CSS3, JavaScript + Leaflet (OpenStreetMap).
  - **Backend / API REST**: Python con FastAPI.
  - **Base de datos**: PostgreSQL + extensión PostGIS.
  - **Caché y mensajería**: Redis + broker MQTT (Eclipse Mosquitto).
  - **Proxy inverso y seguridad**: Nginx con cifrado HTTPS/TLS y redirección HTTP -> HTTPS.
  - **Documentación**: MkDocs Material alojado en GitHub Pages.

## Alcance temporal

| Fase | Descripción | Entregable / Hito principal |
| --- | --- | --- |
| **Fase 1 · Análisis y definición** | Elección de propuesta, caracterización del reto, contexto, alcance y requisitos | Memoria técnica inicial en MkDocs + GitHub Pages |
| **Fase 2 · Entorno y diseño** | Preparación de repositorio Git/GitHub, entorno tecnológico y esquema de BD | Página *Entorno tecnológico* y arquitectura Docker definida |
| **Fase 3 · Implantación de servicios** | Despliegue de contenedores (PostgreSQL, Redis, FastAPI, Nginx) y simulador | API funcional, base de datos poblada y proxy HTTPS |
| **Fase 4 · Interfaz y pruebas** | Desarrollo del mapa web *responsive*, pruebas de carga, seguridad y backups | Aplicación operativa, matriz de trazabilidad verificada |
| **Fase 5 · Cierre y presentación** | Documentación final, manual de operación y defensa del proyecto | Proyecto completo publicado y validado |

## Alcance de recursos

- **Equipo**: 1 alumno/administrador de sistemas de 2.º ASIR (`zIttai384`) asumiendo roles de infraestructura, bases de datos, redes, seguridad y documentación, con seguimiento docente.
- **Hardware / Entorno**: equipo de desarrollo Windows 11, máquina virtual o servidor Linux con Docker Engine, y repositorio gratuito en GitHub.
- **Presupuesto estimado**: **0 € en licencias de software** (todo el stack es *open source*: Ubuntu, Docker, PostgreSQL, Redis, FastAPI, Nginx, Leaflet, MkDocs). En un despliegue público real únicamente se contemplaría el coste de un servidor VPS básico (~5–15 €/mes) y un dominio propio (~10–12 €/año).

## Elección y justificación de la plataforma de virtualización (GNS3, AWS o Docker)

| Criterio | GNS3 | AWS | Docker |
| --- | --- | --- | --- |
| **Enfoque principal** | Simulación de topologías de red (routers/switches) | Infraestructura cloud pública de pago por uso | Contenedorización ligera de aplicaciones y servicios |
| **Consumo de recursos locales** | Alto (máquinas virtuales e imágenes de red) | Nulo en local (depende de internet y facturación) | Muy bajo (comparte kernel Linux) |
| **Portabilidad y reproducibilidad** | Media | Baja/Media (acoplamiento a servicios AWS) | Muy alta (`docker-compose.yml` idéntico en cualquier PC) |
| **Coste** | Gratuito (requiere imágenes locales) | Gratuito limitado / riesgo de facturación | Totalmente gratuito y *open source* |

### Decisión final: **Docker**

Se elige **Docker (con Docker Compose)** frente a GNS3 y AWS por las siguientes razones:

1. **Adecuado para arquitecturas de microservicios**: nuestro proyecto combina Nginx, FastAPI, PostgreSQL/PostGIS, Redis y MQTT; Docker permite aislar cada servicio en su contenedor y definir redes internas privadas en un único `docker-compose.yml`.
2. **Reproducibilidad sin costes**: el proyecto se levanta en segundos tanto en el ordenador del aula como en el equipo personal o en un servidor Ubuntu, sin depender de tarjetas de crédito ni cuotas de AWS.
3. **Cercanía al entorno profesional**: facilita pasar en el futuro de Docker en servidor local a un VPS o incluso a contenedores en AWS si el Ayuntamiento decidiera escalarlo.