# Despensa

App web instalable para saber qué hay en la despensa. Funciona sin conexión y no usa servidor ni base de datos: los datos se guardan en cada móvil.

## Instalar en iPhone

1. Abre la web en Safari.
2. Toca Compartir y después Añadir a pantalla de inicio.
3. Abre la app desde el icono una vez con internet. Desde entonces funciona sin conexión.

## Usarla en varios móviles

En la pestaña Copia, exporta en un móvil e importa el archivo en el otro. Al combinar se queda el cambio más reciente de cada producto.

## Asistente

La pestaña Asistente acepta órdenes en bloque y preguntas, dictadas o escritas. Sin clave usa un modo básico que funciona sin conexión. Con una clave de Groq (gratuita) o de la API de Claude, guardada solo en el móvil, entiende lenguaje libre. No pongas nunca la clave en este repositorio.

## Archivos

- `index.html`: la app completa, sin dependencias
- `sw.js`: funcionamiento sin conexión
- `manifest.webmanifest` e iconos: instalación
