# 2. Marco Tecnológico

## 2.1. Alcance funcional

### Incluido en el proyecto

- Listado web público de los aparcamientos y zonas habilitadas de **Talavera de la Reina**, mostrando plazas libres, plazas totales y estado (*Libre*, *Pocas plazas*, *Completo*).
- Buscador y filtro sencillo por zona o disponibilidad.
- Panel de administración con inicio de sesión para que el operador pueda dar de alta aparcamientos y actualizar el número de plazas libres.
- Base de datos centralizada para almacenar parkings, usuarios administradores y registros básicos de cambios.

### Excluido en esta fase

- Pasarela de pago online y reservas anticipadas.
- Lectura automática de matrículas o barreras físicas con sensores IoT reales.
- Aplicación móvil nativa en Google Play o App Store (se cubre mediante web *responsive*).

## 2.2. Alcance técnico y plataforma de virtualización

### Tecnologías propuestas

- **Plataforma de virtualización / contenedores**: **Docker y Docker Compose**.
- **Sistema operativo**: **Ubuntu Server / Linux** en los contenedores/servidor y **Windows 11** en el equipo de desarrollo.
- **Servidor web**: **Apache HTTP Server** con soporte **HTTPS/SSL**.
- **Aplicación web**: **HTML5, CSS3 y PHP** (conexión directa a base de datos mediante PDO/mysqli).
- **Base de datos**: **MySQL / MariaDB**.
- **Control de versiones y documentación**: **Git, GitHub, MkDocs Material** y **GitHub Pages**.

### Elección y justificación de la plataforma (GNS3, AWS o Docker)

| Criterio | GNS3 | AWS | Docker |
| --- | --- | --- | --- |
| **Uso principal** | Simulación de redes (routers y switches) | Nube pública con servicios gestionados | Contenedores ligeros de aplicaciones y servicios |
| **Consumo en el equipo** | Alto | Bajo en local (requiere internet y cuenta cloud) | Muy bajo |
| **Facilidad de despliegue** | Media | Media | Alta (`docker compose up -d`) |
| **Coste** | Gratuito | Gratuito limitado / riesgo de cargos | Totalmente gratuito |

**Decisión**: se elige **Docker (con Docker Compose)** porque permite levantar de forma muy sencilla y en pocos segundos un contenedor para el servidor web (**Apache + PHP**) y otro para la base de datos (**MySQL/MariaDB**), aislados en una red interna propia y con volúmenes persistentes, sin depender de costes cloud ni consumir demasiada RAM en los equipos del aula o de casa.

## 2.3. Alcance temporal

| Fase | Contenido principal | Entregable / Hito |
| --- | --- | --- |
| **1. Planteamiento** | Definición del reto en Talavera de la Reina, alcance y requisitos | Documentación inicial en GitHub Pages |
| **2. Entorno y diseño** | Preparación de Git, MkDocs, diseño de BD y `docker-compose.yml` | Estructura Docker y esquema SQL listos |
| **3. Implantación** | Montaje de Apache, PHP, MySQL, SSH/red, HTTPS y script de backups | Aplicación operativa en contenedores |
| **4. Pruebas y cierre** | Validación de requisitos, seguridad, memoria final y defensa | Proyecto completo y verificado |

## 2.4. Alcance de recursos

- **Equipo y roles**: alumno de 2.º ASIR (`zIttai384`) con supervisión del profesorado del ciclo, encargándose de sistemas, redes, base de datos, web y documentación.
- **Recursos materiales**: ordenador personal / equipos del aula con Windows o Ubuntu, Visual Studio Code, Git/GitHub y Docker.
- **Presupuesto**: **0 € en licencias** al emplear exclusivamente software libre y GitHub Pages gratuito.

## 2.5. Requisitos del sistema

### Requisitos funcionales (RF)

- **RF-001 · Gestión de aparcamientos**: el administrador puede crear, editar y eliminar aparcamientos de Talavera de la Reina con su dirección, zona y capacidad total.
- **RF-002 · Consulta y filtrado de plazas**: cualquier usuario puede ver el listado de parkings con sus plazas libres y filtrarlos por zona o disponibilidad.
- **RF-003 · Actualización de plazas libres**: el operador autenticado puede modificar rápidamente las plazas ocupadas o libres desde el panel web.
- **RF-004 · Autenticación de usuarios administradores**: el acceso al panel de gestión requiere usuario y contraseña almacenados de forma segura (hash).

### Requisitos no funcionales (RNF)

- **RNF-001 · Tiempo de carga rápido**: las consultas de la web deben cargar en menos de 2 segundos.
- **RNF-002 · Diseño *responsive***: la web debe verse correctamente tanto en móvil como en ordenador.
- **RNF-003 · Backup diario automático**: debe existir un script programado que realice copia de seguridad de la base de datos MySQL/MariaDB.
- **RNF-004 · Seguridad HTTPS**: la comunicación web debe estar cifrada mediante HTTPS/SSL en Apache.

### Requisitos de negocio (RN)

- **RN-001 · Mejorar la información ciudadana**: facilitar la búsqueda de aparcamiento libre en las principales zonas de Talavera de la Reina.
- **RN-002 · Cumplimiento RGPD / LOPD**: no recoger datos personales innecesarios de los ciudadanos que consultan la web y proteger las credenciales de administración.

## 2.6. Especificación de requisitos por módulos

- **ASGBD (Administración de Sistemas Gestores de Bases de Datos)**:
  - Instalación y configuración de **MySQL / MariaDB** en contenedor Docker.
  - Creación de tablas principales (`aparcamientos`, `zonas`, `usuarios`).
  - Configuración de usuario específico con permisos limitados a la base de datos del proyecto.
  - Script de backup automático (`mysqldump`) con rotación básica.
- **ASO (Administración de Sistemas Operativos)**:
  - Configuración de entorno Linux (Ubuntu/Debian) con Docker y Docker Compose.
  - Gestión de usuarios, permisos de archivos y volúmenes persistentes.
  - Automatización de copias de seguridad y mantenimiento mediante scripts Bash y `cron`.
- **IAW (Implantación de Aplicaciones Web)**:
  - Instalación y configuración del servidor **Apache** con módulo **PHP**.
  - Desarrollo de web sencilla en HTML/CSS/PHP conectada a MySQL/MariaDB (consulta pública y panel de actualización).
  - Control de versiones del código y documentación con Git y GitHub.
- **Servicios de Red e Internet**:
  - Configuración de acceso remoto seguro por **SSH** al servidor anfitrión.
  - Configuración de nombres/DNS local básico y virtual hosts en **Apache**.
- **Seguridad y Alta Disponibilidad**:
  - Aislamiento de los contenedores mediante una **red Docker personalizada** (la base de datos no queda expuesta directamente al exterior).
  - Configuración de **HTTPS/SSL** en Apache y cortafuegos básico (`ufw`/`iptables` en el servidor).
  - Política de copias de seguridad y análisis básico de amenazas (inyección SQL, contraseñas débiles, exposición de puertos).

## 2.7. Matriz de trazabilidad de requisitos

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | --- |
| **RF-001** | Sistema de gestión de aparcamientos (CRUD) | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Consulta y filtrado de aparcamientos libres | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Panel de actualización de plazas por operador | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-004** | Autenticación segura de administradores | Funcional | ✓ | - | ✓ | - | ✓ | Planificado |
| **RNF-001** | Tiempo de carga < 2 segundos | No funcional | - | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño *responsive* | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Backup diario automático de la BD | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Cifrado HTTPS/SSL en servidor Apache | No funcional | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RN-001** | Facilitar consulta de plazas en Talavera de la Reina | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Cumplimiento RGPD/LOPD | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |