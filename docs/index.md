# AparcaTalavera · Proyecto Intermodular (2.º ASIR)

## Portada

| Dato | Información |
| --- | --- |
| **Título del proyecto** | **AparcaTalavera**: Plataforma web sencilla para consultar aparcamientos libres en Talavera de la Reina |
| **Alumno** | `zIttai384` |
| **Ciclo formativo** | 2.º ASIR (Administración de Sistemas Informáticos en Red) |
| **Localidad** | Talavera de la Reina (Toledo) |
| **Fecha** | Diciembre de 2026 |
| **Repositorio** | [zittai384/proyecto-intermodular](https://github.com/zittai384/proyecto-intermodular) |

## Resumen y caracterización del reto

**AparcaTalavera** es un proyecto de infraestructura y desarrollo web pensado para facilitar la consulta en tiempo real de las plazas de aparcamiento libres en los principales parkings y zonas de estacionamiento de **Talavera de la Reina** (Toledo).

Actualmente, en las zonas céntricas y comerciales de Talavera de la Reina (entorno de la calle San Francisco, Corredera del Cristo, Trinidad, avenida Pío XII o recinto ferial en fechas señaladas), los conductores pierden tiempo dando vueltas en busca de aparcamiento por no disponer de un sitio unificado donde ver si quedan plazas libres. Al mismo tiempo, la entidad gestora ficticia del servicio carece de una infraestructura propia centralizada, servidores web, base de datos ni mecanismos de seguridad y copias de seguridad.

El reto consiste en diseñar e implantar desde cero una **infraestructura de sistemas y una aplicación web sencilla**, desplegada mediante **contenedores Docker** sobre **Linux**, con servidor web **Apache**, aplicación en **PHP** y base de datos **MySQL/MariaDB**. Desde una página web adaptable a móvil (*responsive*), cualquier conductor podrá consultar los aparcamientos disponibles y sus plazas libres, mientras que un operador autorizado podrá actualizar la ocupación desde un panel sencillo, todo ello protegido con **HTTPS**, aislamiento de red en Docker y **copias de seguridad automáticas**.