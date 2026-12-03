# 1. Introducción

## 1.1. Título del reto

**AparcaTalavera: Infraestructura TI y plataforma web sencilla para consultar los aparcamientos libres en Talavera de la Reina.**

## 1.2. Contexto de la empresa u organización

El proyecto toma como referencia una pequeña entidad local ficticia de gestión de estacionamientos (**Movilidad Talavera S.L.** / servicio municipal colaborador) encargada de controlar varios aparcamientos públicos y zonas habilitadas en **Talavera de la Reina**.

Hasta el momento, cada aparcamiento gestiona su ocupación de forma aislada (anotaciones manuales u hojas de cálculo locales) y la organización no dispone de servidor propio, base de datos centralizada, servicios de red configurados ni plataforma web pública donde consultar la disponibilidad de plazas.

## 1.3. Problemática identificada

- **Falta de infraestructura TI centralizada**: no existen servidores, base de datos común ni copias de seguridad automatizadas.
- **Desconocimiento de plazas libres**: los conductores no pueden saber si un parking del centro o de las zonas comerciales tiene huecos antes de llegar a la entrada.
- **Tráfico innecesario**: dar vueltas buscando aparcamiento aumenta los atascos en horas punta y las emisiones en el casco urbano.
- **Falta de medidas de seguridad**: no hay accesos autenticados centralizados, cifrado HTTPS ni políticas de respaldo de la información.

## 1.4. Objetivos del proyecto

### Objetivo general

Diseñar e implantar desde cero una infraestructura sencilla en contenedores **Docker** y una **aplicación web en PHP + MySQL** que permita consultar las plazas de aparcamiento libres en **Talavera de la Reina** de forma rápida, segura y accesible desde cualquier dispositivo.

### Objetivos específicos

1. Desplegar un entorno virtualizado reproducible con **Docker y Docker Compose** sobre Linux.
2. Instalar y configurar un servidor web **Apache** con soporte **PHP** y certificado **HTTPS/SSL**.
3. Diseñar y administrar una base de datos **MySQL/MariaDB** con los aparcamientos, zonas, usuarios y plazas libres.
4. Crear una web sencilla y *responsive* para que los ciudadanos consulten y filtren los parkings disponibles, junto con un panel básico para actualizar las plazas.
5. Implementar medidas básicas de seguridad (red Docker aislada, acceso SSH seguro, usuarios con mínimos privilegios) y scripts de **copia de seguridad automática**.

## 1.5. Identificación y clasificación de interesados

| Interesado | Tipo | Rol en el proyecto | Interés | Influencia |
| --- | --- | --- | --- | --- |
| **Conductores y vecinos de Talavera** | Primario (Usuario final) | Consultan las plazas libres desde el móvil o PC | Alto | Medio |
| **Visitantes y clientes del comercio** | Secundario (Usuario final) | Localizan parkings cercanos al centro o recinto ferial | Alto | Bajo |
| **Entidad gestora / operadores de parking** | Primario (Cliente / Admin) | Actualizan capacidades y supervisan el estado de ocupación | Alto | Alto |
| **Ayuntamiento / Concejalía de Movilidad** | Secundario (Institucional) | Promueve la mejora del tráfico y la movilidad urbana | Medio | Alto |
| **Equipo de alumnos de 2.º ASIR** | Primario (Equipo técnico) | Diseña, despliega, configura y documenta el sistema | Alto | Alto |

## 1.6. Mapa de interesados

| Nivel de influencia / interés | Interesados | Estrategia de gestión |
| --- | --- | --- |
| **Alta influencia · Alto interés** | Entidad gestora / operadores, Equipo 2.º ASIR | Seguimiento continuo, validación del funcionamiento sencillo del panel y entrega de documentación. |
| **Alta influencia · Interés medio** | Ayuntamiento / Movilidad | Mantener informado del alcance piloto y del cumplimiento de normativa de datos. |
| **Influencia media/baja · Alto interés** | Conductores, vecinos y visitantes | Ofrecer una web clara, rápida y sin registro obligatorio. |

## 1.7. Análisis del contexto

- **Contexto empresarial**: organización pequeña de ámbito local que necesita digitalizar la consulta de plazas sin asumir costes elevados ni sistemas complejos.
- **Contexto tecnológico**: ausencia de infraestructura previa (sin servidores propios ni base de datos unificada), por lo que se parte desde cero con software libre.
- **Contexto del mercado**: en ciudades medianas no siempre existen aplicaciones locales específicas que agrupen parkings públicos y zonas disuasorias en una web ligera y gratuita.
- **Contexto social y geográfico (Talavera de la Reina)**: Talavera de la Reina (Toledo, Castilla-La Mancha, con alrededor de 84.000 habitantes) concentra gran actividad comercial y administrativa en su zona centro (calle San Francisco, Trinidad, Corredera del Cristo, Paseo del Prado), además de picos puntuales de tráfico durante el mercadillo semanal, las Ferias de San Isidro y San Mateo o eventos en Talavera Ferial. Facilitar la localización rápida de aparcamientos libres mejora la fluidez del tráfico urbano y la llegada de visitantes desde la comarca.

## 1.8. Análisis DAFO

| | Aspectos positivos | Aspectos negativos |
| --- | --- | --- |
| **Internos** | **Fortalezas**<br>- Proyecto sencillo, realista y adaptable a los conocimientos de 2.º ASIR.<br>- Coste cero en licencias al usar software libre.<br>- Despliegue rápido y portable gracias a Docker. | **Debilidades**<br>- Sin sensores físicos automáticos en calle (en el piloto la actualización es manual o simulada).<br>- Equipo técnico reducido en fase de aprendizaje. |
| **Externos** | **Oportunidades**<br>- Mejora directa de la movilidad en Talavera de la Reina.<br>- Posibilidad de ampliar el sistema en el futuro con más parkings o sensores reales.<br>- Apoyo al comercio local facilitando el estacionamiento. | **Amenazas**<br>- Posible desactualización de plazas si los operadores no actualizan el panel.<br>- Riesgos básicos de seguridad web si no se configura bien Apache, PHP y el cortafuegos. |