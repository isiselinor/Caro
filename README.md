# Sistema de Donaciones — Fondo único en dólares

Dos piezas:

1. **`Codigo.gs`** → Google Apps Script vinculado a tu planilla de respuestas. Calcula todo y además publica los datos como una mini-API (JSONP).
2. **`index.html`** (+ `netlify.toml`) → página pública estática que consume esa API y muestra totales, recaudación por moneda, buscador por nombre y "en qué se gastó el dinero".

---

## Parte A — Apps Script (el cerebro)

### A1. Pegar el código
1. Abrí tu planilla → **Extensiones → Apps Script**.
2. Borrá todo y pegá el contenido de **`Codigo.gs`**. Guardá (💾).
3. Volvé a la planilla y **recargá la página**. Aparece el menú **💰 Donaciones**.

### A2. Crear/reparar hojas
**💰 Donaciones → Sembrar / reparar hojas.** La primera vez te pide autorizar: aceptá con tu cuenta (en la pantalla "Google no verificó esta app" → *Configuración avanzada → Ir a (nombre) → Permitir*).

Esto crea/repara:
- **Tasas**: una fila por moneda con *Unidades por 1 USD* (editás a mano: dólar a 1180 → `1180`; USD/USDT = `1`).
- **Egresos**: columnas Fecha, Comercio, Categoría, Descripción, Moneda, Monto, Comprobante y **Monto USD (auto)**.

### A3. Generar el resumen
Cargá tasas y gastos, y luego **💰 Donaciones → Generar / actualizar Resumen**.

> **Es una foto:** cada vez que cambies tasas o cargues egresos, volvé a "Generar / actualizar Resumen".

---

## 🔧 Qué arreglé en esta versión

- **Egresos columna H daba `#ERROR!`** → tu planilla está en español (es-AR) y usa **`;`** como separador en las fórmulas. Ahora el script prueba `,` y `;` y se queda con el que funciona, usando **una sola `ARRAYFORMULA`** para toda la columna. Si volvés a ver el error, corré de nuevo "Sembrar / reparar hojas".
- **No sumaba las respuestas en el Resumen** → la causa más común es que la celda VERIFICADA dice algo distinto a lo esperado. Ahora cuentan como verificadas: **VERIFICADA, OK, SI, SÍ, X, TRUE, casilla tildada** (vacío / NO / pendiente nunca suman). Si querés ser más estricta, editá `CONFIG.VERIFIED_VALUES`.
- **Diagnóstico** → nuevo ítem en el menú **💰 Donaciones → Diagnóstico**. Te dice qué hoja de respuestas detectó, qué columna asoció a cada campo y cuántas filas tomó como verificadas. **Si el resumen sigue en cero, corré esto primero**: te va a mostrar exactamente qué columna no está matcheando.

> Si "Marca temporal" o "Monto" no se detectan, poné el nombre exacto de la pestaña en `CONFIG.RESPONSE_SHEET_NAME` (ej. `'Respuestas de formulario 1'`).

---

## Parte B — Publicar el Apps Script como App Web

La página necesita leer los datos. Para eso publicamos el script:

1. En el editor de Apps Script: **Implementar (Deploy) → Nueva implementación**.
2. Tipo (engranaje ⚙️) → **Aplicación web**.
3. Configuración:
   - **Ejecutar como:** Yo (tu cuenta).
   - **Quién tiene acceso:** **Cualquier persona**. ← imprescindible para que la web pública lo lea.
4. **Implementar** → autorizá si lo pide → copiá la **URL de la app web** (termina en **`/exec`**).

### Reimplementar cuando cambies el código (importante)
Apps Script "congela" la versión publicada. Si editás `Codigo.gs`, los cambios **no** salen solos. Para actualizar:

- **Implementar → Gestionar implementaciones → (lápiz ✏️ en tu implementación) → Versión: "Versión nueva" → Implementar.**

Así la URL `/exec` se mantiene igual (no tenés que tocar el `index.html`).

---

## Parte C — La página web (index.html)

1. Abrí **`index.html`** en un editor de texto.
2. Buscá arriba la línea:
   ```js
   var APP_SCRIPT_URL = "PEGAR_AQUI_LA_URL_DEL_APPS_SCRIPT_/exec";
   ```
   Reemplazá el texto por tu URL `/exec` de la Parte B. Guardá.

La página ya trae configurado:
- Botón **"Quiero donar"** → abre `https://forms.gle/KNwUvGybvkuLByYz5` en pestaña nueva.
- Pie: *Sistema creado por Isis Elinor* (link a Instagram) y *Responsable: Caro Clack*.

---

## Parte D — Subir a Netlify (hosting estático)

**Opción rápida (arrastrar y soltar):**
1. Entrá a https://app.netlify.com → **Add new site → Deploy manually**.
2. Arrastrá la carpeta que contiene `index.html` y `netlify.toml`.
3. Netlify te da una URL pública (ej. `https://tu-fondo.netlify.app`). ¡Listo!

**Opción con GitHub (recomendada si vas a actualizar seguido):**
1. Subí `index.html` y `netlify.toml` a un repositorio.
2. En Netlify: **Add new site → Import from Git** → elegí el repo.
3. Build command: vacío. Publish directory: `.`. Deploy.

> Cuando cambies algo en `index.html`, volvés a arrastrar la carpeta (o hacés *push* a Git) y Netlify republica.

---

## Resumen del flujo cuando entra una donación
1. La persona dona y completa el formulario → cae en la planilla.
2. Vos marcás **VERIFICADA** cuando confirmás el pago.
3. Cargás gastos en **Egresos** y ajustás **Tasas** si cambió el dólar.
4. **💰 Donaciones → Generar / actualizar Resumen**.
5. La web pública muestra todo al instante (botón **Recargar** del navegador para datos frescos).

---

## Verificación del parser de montos y mapeo de monedas (probado)

**Montos** (acepta formato europeo, miles, decimales y símbolos):

| Entrada | Resultado |
|---|---|
| `14.399,00` | 14399.00 |
| `14,399.00` | 14399.00 |
| `50000` | 50000 |
| `50.000` | 50000 |
| `1.234.567` | 1234567 |
| `10.5` / `10,5` | 10.5 |
| `$ 1.200,50` | 1200.50 |
| `2.999,99` | 2999.99 |

**Monedas** (por palabra clave en "Método de donación"):

| Método | Moneda |
|---|---|
| Mercado Pago / pesos / transferencia / efectivo | ARS |
| Zelle / dólar / USDT / PayPal / Binance / Wise | USD |

**Verificada cuenta:** VERIFICADA, OK, SI, SÍ, X, TRUE, casilla tildada. **No cuenta:** vacío, NO, pendiente.

> Para agregar otra moneda (ej. COP colombiano): en `Codigo.gs` descomentá el bloque de ejemplo en `CONFIG.CURRENCIES` (ponelo con `priority` menor que ARS para que "pesos colombianos" gane antes que "pesos") y sumá su fila en la hoja **Tasas**.
