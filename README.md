# Proyecto Intermodular - 2.º ASIR (SmartPark Crevillent)

Documentación técnica del **Proyecto Intermodular de 2.º ASIR**: plataforma web para la consulta en tiempo real de **aparcamientos libres en Crevillent**.

- **Web de documentación (GitHub Pages)**: <https://zittai384.github.io/proyecto-intermodular/>
- **Repositorio**: <https://github.com/zittai384/proyecto-intermodular>

## Estructura del repositorio

```text
proyecto-intermodular/
├── docs/
│   ├── index.md                         # Portada e índice del proyecto
│   ├── eleccion-propuesta.md            # Análisis y elección de la propuesta
│   ├── ra1-1-caracterizacion-reto.md    # RA1.1 - Caracterización del reto
│   ├── ra1-2-analisis-contexto.md       # RA1.2 - Análisis del contexto (Crevillent) y DAFO
│   ├── ra1-3-alcance.md                 # RA1.3 - Definición del alcance y plataforma (Docker)
│   ├── ra1-4-requisitos.md              # RA1.4 - Requisitos (RF/RNF/RN) y matriz de trazabilidad
│   └── entorno-tecnologico.md           # Entorno tecnológico y decisiones técnicas iniciales
├── .gitignore                           # Exclusión de .venv/, site/ y secretos
├── mkdocs.yml                           # Configuración de MkDocs Material
├── requirements.txt                     # Dependencias de documentación
└── README.md
```

## Previsualización local con MkDocs

1. Crear y activar el entorno virtual (si aún no existe):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

2. Arrancar el servidor local de MkDocs:

   ```powershell
   mkdocs serve
   ```

3. Abrir en el navegador <http://127.0.0.1:8000/proyecto-intermodular/> (pulsar `Ctrl + C` para detenerlo).