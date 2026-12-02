# 1.1 Caracterización del reto (RA1.1)

## Título del reto

**SmartPark Crevillent: Sistema centralizado de consulta en tiempo real de aparcamientos libres en el casco urbano de Crevillent.**

## Contexto de la organización

El proyecto se plantea como solución tecnológica para una **entidad gestora de movilidad urbana / empresa concesionaria de aparcamientos municipales** colaboradora con el Ayuntamiento de Crevillent, encargada de operar las áreas de estacionamiento público, aparcamientos disuasorios y zonas de alta rotación comercial.

## Identificación y descripción de la problemática

En el centro urbano de Crevillent, la búsqueda de aparcamiento se vuelve especialmente compleja en horas punta, días de mercado semanal y festividades locales:

- **Falta de visibilidad previa**: los conductores desconocen si un parking o explanada disuasoria tiene plazas libres hasta llegar físicamente a la entrada.
- **Tráfico de agitación**: los vehículos circulan dando vueltas por calles estrechas buscando hueco, generando atascos, ruido y emisiones contaminantes.
- **Información fragmentada**: no existe una plataforma única que unifique la ocupación estimada o en tiempo real de los distintos puntos de estacionamiento del municipio.

## Objetivos del proyecto

### Objetivo general

Implantar una aplicación web accesible y segura que permita a cualquier conductor consultar en tiempo real las plazas de aparcamiento libres en Crevillent, apoyada en una infraestructura de servicios administrable y tolerante a fallos.

### Objetivos específicos

1. Disponer de un mapa interactivo con todos los aparcamientos y zonas habilitadas, mostrando el número de plazas libres y su estado (*Disponible*, *Pocas plazas*, *Completo*).
2. Exponer una API REST rápida y documentada para consultar y actualizar la ocupación de cada aparcamiento.
3. Incorporar un panel de administración protegido para gestionar altas, bajas, capacidades y mantenimiento de aparcamientos.
4. Garantizar el cifrado de comunicaciones (HTTPS), copias de seguridad automáticas y cumplimiento de la normativa de protección de datos.

## Identificación y clasificación de interesados (*Stakeholders*)

| Interesado | Categoría | Rol en el proyecto | Nivel de interés | Nivel de influencia |
| --- | --- | --- | --- | --- |
| **Conductores y vecinos de Crevillent** | Usuario final | Consultan plazas libres desde móvil o PC antes de desplazarse | Alto | Medio |
| **Visitantes y clientes de comercios** | Usuario final | Localizan parkings disuasorios o cercanos al centro | Alto | Bajo |
| **Comercios y hostelería local** | Beneficiario indirecto | Se benefician de una llegada más fluida de clientes | Medio | Medio |
| **Ayuntamiento / Concejalía de Movilidad** | Promotor institucional | Supervisa normativa, datos abiertos y mejora de la movilidad | Alto | Alto |
| **Operadores y administradores de parkings** | Usuario administrador | Gestionan capacidades, incidencias y actualización de plazas | Alto | Alto |
| **Equipo técnico 2.º ASIR (`zIttai384`)** | Equipo de desarrollo y sistemas | Diseña, despliega, asegura y mantiene la plataforma | Alto | Alto |

## Mapa de interesados

| Cuadrante | Interesados incluidos | Estrategia de gestión |
| --- | --- | --- |
| **Alta influencia · Alto interés** *(Gestionar de cerca)* | Ayuntamiento / Movilidad, Operadores de parkings, Equipo ASIR | Reuniones de seguimiento, validación de requisitos, formación y entrega de documentación técnica. |
| **Baja/Media influencia · Alto interés** *(Mantener informados)* | Conductores, vecinos y visitantes | Interfaz web sencilla, rápida y sin registro obligatorio; información clara del estado de ocupación. |
| **Media influencia · Medio interés** *(Consultar periódicamente)* | Comercios y asociaciones locales | Difusión de la herramienta y recogida de sugerencias sobre zonas de mayor demanda. |
| **Baja influencia · Bajo interés** *(Monitorear)* | Proveedores externos de mapas (OpenStreetMap) | Uso responsable de APIs y caché local para evitar dependencias críticas. |