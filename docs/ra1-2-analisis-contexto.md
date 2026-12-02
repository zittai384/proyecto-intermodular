# 1.2 Análisis del contexto (RA1.2)

## Contexto empresarial / organizativo

- **Perfil de la entidad**: organización local de tamaño pequeño-medio (entre 10 y 25 trabajadores entre personal administrativo, operarios de mantenimiento y soporte técnico) dedicada a la gestión de espacios de estacionamiento y movilidad urbana.
- **Modelo de servicio**: gestión mixta de parkings subterráneos/en superficie y control de zonas de estacionamiento regulado mediante convenio o concesión municipal, evolucionando hacia servicios digitales de información ciudadana.

## Contexto tecnológico

- **Infraestructura actual**: sistemas locales poco integrados (hojas de cálculo para control de capacidades, contadores independientes en barreras antiguas y ausencia de una plataforma web unificada).
- **Nivel de digitalización**: **medio-bajo**. Existe conectividad a internet y equipos de oficina estándar, pero no hay infraestructura centralizada de API, base de datos geoespacial ni despliegue automatizado mediante contenedores.
- **Necesidad detectada**: modernizar el ecosistema hacia servicios web estandarizados, seguros y fácilmente replicables.

## Contexto del mercado

- **Sector**: *Smart Mobility* y *Smart Parking* orientado a municipios pequeños y medianos.
- **Competencia y referentes**: grandes soluciones comerciales (como *Parkopedia*, *Easypark* o plataformas propietarias de grandes capitales) suelen tener costes de licencia elevados y están poco adaptadas a solares disuasorios o parkings locales de municipios medianos.
- **Tendencias**: uso de estándares abiertos (APIs REST, OpenStreetMap/Leaflet, protocolos IoT ligeros como MQTT) y despliegues en contenedores Docker para reducir costes y evitar dependencia de un único proveedor.

## Contexto social y geográfico (Crevillent)

- **Ubicación**: **Crevillent** (provincia de Alicante, comarca del Baix Vinalopó), municipio de alrededor de **30.000 habitantes** situado junto a la N-340 y con conexión directa con Elche y la autovía A-7.
- **Particularidades urbanas**:
  - Casco histórico con calles estrechas y baja disponibilidad de estacionamiento en superficie.
  - Concentración de actividad comercial, centros educativos, mercado semanal y eventos de gran afluencia (Moros y Cristianos, Semana Santa) que saturan las zonas céntricas.
  - Existencia de solares y parkings disuasorios en el perímetro del núcleo urbano que a menudo permanecen infrautilizados por desconocimiento de su disponibilidad real.
- **Relación con el entorno**: el sistema permite redirigir el tráfico procedente de pedanías y municipios vecinos hacia áreas de estacionamiento con plazas libres antes de que entren al centro congestionado.

## Análisis DAFO

| | Positivo (Ayuda al objetivo) | Negativo (Dificulta el objetivo) |
| --- | --- | --- |
| **Origen interno** | **Fortalezas**<br>- Solución ligera y basada en software libre (sin costes de licencias).<br>- Arquitectura modular en Docker fácil de mantener y escalar.<br>- Conocimiento directo de las necesidades de tráfico de Crevillent. | **Debilidades**<br>- Sin sensores físicos IoT propios en la fase inicial (requiere simulador o carga manual).<br>- Equipo técnico reducido para soporte 24/7.<br>- Baja madurez digital previa en la entidad. |
| **Origen externo** | **Oportunidades**<br>- Creciente demanda ciudadana de servicios *Smart City* y movilidad sostenible.<br>- Disponibilidad de mapas libres (OpenStreetMap) y herramientas *open source*.<br>- Posible integración futura con paneles informativos municipales o datos abiertos. | **Amenazas**<br>- Posibles picos de tráfico web en eventos locales o fiestas.<br>- Riesgos de ciberseguridad (ataques a la API o denegación de servicio).<br>- Resistencia inicial al cambio o datos desactualizados si falla la ingesta. |