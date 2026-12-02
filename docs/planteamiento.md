# Planteamiento y objetivos

## Problema detectado

En las zonas urbanas con alta densidad de tráfico, los conductores invierten una cantidad significativa de tiempo buscando plaza libre de aparcamiento. Esto provoca:

- Congestión innecesaria en las vías céntricas.
- Aumento del consumo de combustible y de emisiones contaminantes.
- Desconocimiento de la ocupación real de los parkings antes de desplazarse hasta ellos.

## Objetivo general

Diseñar, desplegar y administrar la infraestructura de una aplicación web accesible desde cualquier dispositivo que permita **consultar en tiempo real la disponibilidad de plazas libres de aparcamiento** en una ciudad.

## Objetivos específicos

1. **Centralizar la información de ocupación** de distintos aparcamientos y zonas urbanas en una única API.
2. **Mostrar la disponibilidad sobre un mapa interactivo** con indicación visual de plazas libres, ocupadas o completas.
3. **Garantizar una infraestructura segura y portable**, basada en servicios desacoplados mediante contenedores y comunicaciones cifradas con HTTPS.
4. **Documentar todo el ciclo técnico** del proyecto mediante control de versiones en Git/GitHub y publicación web con MkDocs.

## Alcance inicial

En esta fase inicial del proyecto se contempla:

- Consulta pública de zonas y plazas libres sin necesidad de registro previo para el conductor.
- Panel/endpoint administrativo para dar de alta aparcamientos y actualizar su capacidad.
- Módulo de simulación de ocupación para validar el sistema antes de integrarlo con sensores IoT reales o datos abiertos municipales.