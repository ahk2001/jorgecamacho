# Jorge Camacho — Estudio de Tatuajes

Sitio web estático del estudio **Jorge Camacho Tattoo Studio** (Manzanares, Ciudad Real).

## Estructura del proyecto

```text
.
├── index.html          # Página principal generada
├── styles.css          # Hoja de estilos principal
├── main.js             # Interactividad (filtros, lightbox, showcase, modal de presupuesto)
├── studio.json         # Configuración de datos y contenido del estudio
├── vercel.json         # Cabeceras de seguridad para despliegue estático
└── assets/
    └── images/         # Fotografías del estudio, artista y portafolio
```

## Actualización de contenido

1. Editar los datos en `studio.json` (por ejemplo, teléfono/WhatsApp o nuevas piezas).
2. Regenerar los archivos estáticos con `gerar_site.py`:
   ```bash
   python ../../gerar_site.py --config studio.json --out .
   ```
3. Confirmar los cambios y hacer push a `main`.
