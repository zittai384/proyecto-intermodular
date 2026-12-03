# Entorno tecnológico

En esta página se documentan las decisiones tecnológicas iniciales del proyecto **AparcaTalavera** (consulta de aparcamientos libres en **Talavera de la Reina**), planteadas de forma sencilla y realista para 2.º ASIR.

## Sistemas operativos previstos

- **Entorno de servidor y contenedores**: **Ubuntu Server / Linux**, base de los contenedores Docker por su estabilidad, bajo consumo de recursos y facilidad de administración.
- **Entorno de desarrollo**: **Windows 11** (equipo actual con PowerShell) y **Ubuntu Desktop** en clase o máquina virtual.
- **Clientes finales**: cualquier navegador web moderno en PC, Android o iOS gracias al diseño web *responsive*.

## Herramientas de desarrollo y administración

- **Visual Studio Code**: edición de código PHP/HTML/CSS, ficheros YAML/Docker y documentación en Markdown.
- **Git, GitHub y GitHub CLI (`gh`)**: control de versiones y sincronización entre copia local y repositorio remoto por HTTPS.
- **Python (`.venv`) y MkDocs Material**: entorno virtual aislado para previsualizar en local (`mkdocs serve`) y publicar la documentación en GitHub Pages.
- **Docker y Docker Compose**: despliegue sencillo de los servicios en contenedores.
- **OpenSSH y navegador web**: administración remota y comprobación del funcionamiento de la web.

## Tecnologías previstas

- **Frontend**: **HTML5, CSS3** (diseño *responsive* sencillo) y algo de **JavaScript** básico si es necesario para filtros.
- **Backend**: **PHP**, conectado a la base de datos mediante PDO o `mysqli`.
- **Servidor web**: **Apache HTTP Server** con soporte **HTTPS/SSL**.
- **Base de datos**: **MySQL / MariaDB** para almacenar los aparcamientos, zonas, plazas libres y usuarios administradores.

## Servicios o componentes que inicialmente se consideran necesarios

1. **Contenedor Web (Apache + PHP)**: sirve la web pública de consulta de plazas libres y el panel de administración.
2. **Contenedor Base de Datos (MySQL / MariaDB)**: almacena la información de los aparcamientos de Talavera de la Reina y sus plazas disponibles.
3. **Red interna Docker y HTTPS**: aísla el contenedor de base de datos del exterior y cifra las conexiones web.
4. **Script de copias de seguridad**: script sencillo en Bash (`mysqldump`) programado para respaldar la base de datos.

## Observaciones y decisiones técnicas iniciales

- **Sencillez ante todo**: se descartan arquitecturas complejas (sensores IoT reales, colas de mensajería o microservicios pesados) para centrarse en un stack clásico **LAMP en Docker** totalmente abordable en 2.º ASIR.
- **Actualización inicial desde panel**: las plazas libres se actualizarán de forma sencilla desde el panel de operador (o mediante datos de prueba iniciales).
- **Seguridad y buenas prácticas**: las contraseñas de base de datos se gestionarán mediante variables de entorno (`.env` excluido en `.gitignore`) y el entorno virtual `.venv` tampoco se subirá a GitHub.