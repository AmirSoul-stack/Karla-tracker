# Mi registro — tracker de urticaria de Karla

La página (GitHub Pages) guarda cada registro en una hoja de Google en la cuenta de Luis, mediante un script de Google Apps Script.

## Archivos
| Archivo | Va en |
|---|---|
| `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` | Repositorio de GitHub |
| `Code.gs` | Apps Script de la hoja de Google (**no subirlo a GitHub**, contiene la clave) |

---

## Paso 1 — Crear la hoja (cuenta de Luis)
1. Google Drive → **Nuevo → Hojas de cálculo de Google**.
2. Nombre: **Tracker Karla – Urticaria**.

## Paso 2 — Pegar el script
1. En la hoja: **Extensiones → Apps Script**.
2. Borra lo que aparece y pega todo el contenido de `Code.gs`.
3. En la línea `const CLAVE = 'CAMBIA-ESTA-CLAVE';` pon un código propio, por ejemplo `olon-k-4821`. Anótalo: Karla lo escribirá una vez.
4. Guarda (ícono de disquete).

## Paso 3 — Crear las pestañas
1. Arriba, en el selector de funciones, elige **setup** y pulsa **Ejecutar**.
2. Google pedirá permisos: **Revisar permisos → tu cuenta → Configuración avanzada → Ir a (proyecto) (no seguro) → Permitir**. Es normal: el script es tuyo.
3. Vuelve a la hoja: deben aparecer las pestañas **Registros** y **Eventos** (Eventos ya trae la cronología desde octubre).

## Paso 4 — Publicar el puente
1. En Apps Script: **Implementar → Nueva implementación**.
2. Tipo (engranaje): **Aplicación web**.
3. Ejecutar como: **Yo**. Quién tiene acceso: **Cualquier persona**.
4. **Implementar** → copia la **URL de la aplicación web** (termina en `/exec`).

## Paso 5 — Conectar la página
En `index.html`, busca:
```js
URL: 'PEGA_AQUI_LA_URL_DEL_SCRIPT',
```
y pega la URL del paso 4 entre las comillas. **No pongas la clave en este archivo.**

## Paso 6 — Publicar en GitHub Pages
1. Nuevo repositorio, p. ej. `mi-registro`.
2. Sube `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. **Settings → Pages → Branch: main / (root) → Save**.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/mi-registro/`.

## Paso 7 — Probar
1. Abre la URL, escribe la clave, registra un día de prueba y pulsa **Guardar mi día**.
2. Revisa que aparezca una fila en la pestaña **Registros**.
3. Borra la fila de prueba (y en el celular de prueba, el registro local se reemplaza cuando Karla registre ese día).

## Paso 8 — En el Android de Karla
1. Abre la URL en **Chrome**.
2. Escribe el código de acceso (una sola vez).
3. Menú **⋮ → Instalar aplicación** (o **Agregar a pantalla principal**). Queda como app con ícono verde.
4. Recordatorio: crea una **alarma diaria** en el Reloj del teléfono a la hora en que la bebé ya duerme, con etiqueta "Mi registro".

---

## Mantenimiento
- **Cambiar productos o fechas de fin:** editar `CONFIG.PRODUCTOS` en `index.html` y subirlo a GitHub. Si agregas un producto nuevo, agrega también su `id` a `COLUMNAS` en `Code.gs` (y la columna en la hoja).
- **Si cambias `Code.gs`:** Implementar → Administrar implementaciones → lápiz → Versión: **Nueva versión** → Implementar. La URL no cambia.
- **Agregar hitos** (inicio/fin de productos, consultas, exámenes): una fila en la pestaña **Eventos** (`fecha` AAAA-MM-DD, `tipo`, `descripcion`). Aparecen en "Cambios recientes".
- **Sin internet:** la página guarda el registro en el teléfono y lo envía sola cuando vuelve la conexión.

## Privacidad
- El repositorio es público: se ve el código, **no los datos** (viven en la hoja privada de Luis).
- La clave no está en GitHub; solo en `Code.gs` y en el teléfono de Karla. Si se filtra, cámbiala en `Code.gs` (nueva versión) y Karla la vuelve a escribir.

## Escala del puntaje
Ronchas (0–3) + picazón (0–3) = 0–6 por día; la suma de 7 días (0–42) es la escala UAS7 que usan los alergólogos:
0 sin síntomas · 1–6 bien controlada · 7–15 leve · 16–27 moderada · 28–42 intensa.
