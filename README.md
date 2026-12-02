# Proyecto Intermodular - 2.º ASIR

Documentación técnica del **Proyecto Intermodular** de 2.º ASIR: aplicación web para la **consulta en tiempo real de aparcamientos libres en una ciudad**.

- **Web de documentación (GitHub Pages)**: <https://zittai384.github.io/proyecto-intermodular/>
- **Repositorio**: <https://github.com/zittai384/proyecto-intermodular>

## Estructura del repositorio

```text
proyecto-intermodular/
├── docs/
│   ├── index.md                # Portada e introducción del proyecto
│   ├── planteamiento.md        # Planteamiento del problema y objetivos
│   └── entorno-tecnologico.md  # Entorno tecnológico y decisiones iniciales
├── .gitignore                  # Exclusión de .venv/, site/ y secretos
├── mkdocs.yml                  # Configuración de MkDocs Material
├── requirements.txt            # Dependencias de documentación
└── README.md
```

## Previsualización local con MkDocs

1. Crear y activar el entorno virtual (si no existe):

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