# Análisis y elección de propuesta

Antes de iniciar la definición técnica del proyecto se analizaron **dos propuestas posibles** adaptadas al entorno socioeconómico de **Crevillent** y a las competencias de 2.º ASIR.

## Propuestas analizadas

### Propuesta A: Plataforma de consulta de aparcamientos libres en Crevillent (*SmartPark Crevillent*)

- **Descripción**: aplicación web y API REST desplegada en contenedores para consultar en tiempo real las plazas disponibles en parkings públicos, solares habilitados y zonas reguladas del municipio.
- **Entorno de referencia**: áreas municipales de movilidad, concesionarias de estacionamiento y zonas comerciales del centro de Crevillent.
- **Ventajas**:
  - Resuelve un problema cotidiano y visible en el casco urbano de Crevillent.
  - Permite integrar todos los módulos de 2.º ASIR: bases de datos geoespaciales (ASGBD), servidores Linux y Docker (ASO), frontend/API web (IAW), proxy inverso/DNS/MQTT (Servicios de Red) y TLS/backups/alta disponibilidad (Seguridad).
  - Escalable desde un simulador inicial hasta sensores IoT reales.
- **Desventajas**:
  - La sensorización física completa en calle tiene un coste elevado, por lo que en fase de proyecto se requiere un módulo simulador o fuentes de datos abiertas.
  - Exige sincronización rápida de estado para que la información sea fiable.

### Propuesta B: Portal web y catálogo digital para comercios locales de Crevillent

- **Descripción**: plataforma multiempresa para que pequeños comercios locales muestren su catálogo y horarios en internet.
- **Entorno de referencia**: comercios minoristas y sector tradicional (textil/alfombras y comercio de proximidad) de Crevillent.
- **Ventajas**:
  - Estructura clásica de base de datos relacional y web sencilla de implantar.
  - Bajo requerimiento de datos en tiempo real.
- **Desventajas**:
  - Menor recorrido en servicios de red avanzados, mensajería en tiempo real o arquitecturas distribuidas propias de ASIR.
  - Alta competencia con plataformas comerciales ya existentes (redes sociales, tiendas prefabricadas).

## Comparativa resumida

| Criterio | Propuesta A: Aparcamientos libres | Propuesta B: Catálogo comercial |
| --- | --- | --- |
| **Impacto ciudadano en Crevillent** | Alto (movilidad, tráfico y comercio) | Medio (visibilidad online local) |
| **Cobertura de módulos ASIR** | Muy alta (incluye tiempo real, caché y proxy) | Media (orientada principalmente a IAW/ASGBD) |
| **Diferenciación técnica** | Alta (mapa interactivo + estado en tiempo real) | Baja (similar a CMS convencionales) |
| **Viabilidad en fase piloto** | Alta mediante Docker y simulador de ocupación | Alta |

## Propuesta elegida y justificación

Se selecciona la **Propuesta A: Plataforma de consulta de aparcamientos libres en Crevillent (*SmartPark Crevillent*)** por los siguientes motivos:

1. **Alineación total con 2.º ASIR**: exige diseñar una infraestructura real con base de datos, caché en memoria, API REST, proxy inverso con HTTPS, monitorización y copias de seguridad.
2. **Utilidad directa en Crevillent**: reduce el tiempo de búsqueda de estacionamiento en calles estrechas y zonas comerciales, beneficiando tanto a vecinos y visitantes como al propio comercio local.
3. **Viabilidad técnica**: permite validar la arquitectura completa en local y servidor mediante **Docker** y un simulador de ocupación sin depender de hardware IoT propietario desde el primer día.