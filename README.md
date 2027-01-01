# Despensa

App web instalable para saber qué hay en la despensa. Funciona sin conexión: guarda en el móvil y sincroniza la casa con Firebase por detrás.

## Instalar en iPhone

1. Abre la web en Safari.
2. Toca Compartir y después Añadir a pantalla de inicio.
3. Abre la app desde el icono una vez con internet. Desde entonces funciona sin conexión.

## Usarla en varios móviles

En la pestaña Copia, exporta en un móvil e importa el archivo en el otro. Al combinar se queda el cambio más reciente de cada producto.

## Código de casa

Se pide una vez por móvil. Es la contraseña de la única cuenta de Firebase (`casa@despensa.example`). No lo escribas en este repositorio. Las reglas de la base de datos están en `firebase-reglas.json`. La configuración del proyecto va en `CLOUD`, dentro de `index.html`; mientras sea `null`, la app funciona sin sincronizar.

La versión sin base de datos está en la rama `main`.

## Armarios y estantes

Hay dos niveles: armario y estante. Se guardan en `casa/lugares`; un lugar con `de` vacío es un armario. El campo `estante` de cada producto es el id de su lugar, sea un estante o directamente un armario.

## Historial

Cada acción guarda quién, qué y cuándo en `casa/historial`. El nombre lo pone cada móvil, así que es orientativo: todos comparten la misma cuenta. Las reglas no dejan modificar ni borrar lo ya guardado. Al cambiar `firebase-reglas.json` hay que publicarlo a mano en Firebase.

## Asistente

La pestaña Asistente acepta órdenes en bloque y preguntas, dictadas o escritas. Sin clave usa un modo básico que funciona sin conexión. Con una clave de Groq (gratuita) o de la API de Claude, guardada solo en el móvil, entiende lenguaje libre. No pongas nunca la clave en este repositorio.

## Archivos

- `index.html`: la app completa, sin dependencias
- `sw.js`: funcionamiento sin conexión
- `manifest.webmanifest` e iconos: instalación
