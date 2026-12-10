# 📘 Manual Técnico y de Mantenimiento — AroMista Uruguay

**Sitio publicado en Netlify:** `https://aromistauy.netlify.app/`  
**WhatsApp Comercial:** `+598 92 447 127` (`59892447127`)  
**Google Apps Script (`SCRIPT_URL`):**  
`https://script.google.com/macros/s/AKfycbw0NepuB9WE1oxhSl_hfDVymouBHiKOGMmKKLbpdlDa9bybx-6G23ikP8pog_2Xag9B/exec`

---

## 1. Arquitectura y Estructura del Repositorio (GitHub)

```text
Tu-Repositorio-AroMista/
├── index.html                          # Tienda completa (UI, seguridad, carrito, MP SDK, blog CMS)
├── Code.gs                             # Respaldo del script de Google Sheets (corre en Apps Script)
├── netlify.toml                        # Configuración de build y bundler (esbuild) para Netlify
├── _headers                            # Cabeceras HTTP de seguridad (sin extensión .txt)
├── .env.example                        # Plantilla de referencia (NUNCA poner claves reales aquí)
├── README.md                           # Descripción del repositorio
├── MANUAL.md                           # Este manual de operación y mantenimiento
├── Logo.png                            # Logotipo y favicon
├── images/                             # Imágenes de perfumes (rutas locales usadas en Sheets)
├── blog-images/                        # Imágenes iniciales de los 15 artículos del blog
└── netlify/
    └── functions/
        ├── create-preference.js        # Valida precios/stock en Sheets y crea preferencia en MP
        └── mp-webhook.js               # Confirma pagos desde Mercado Pago y actualiza stock
```

### Cómo funciona el flujo completo
1. **Catálogo:** `index.html` lee los productos desde Google Sheets (`SCRIPT_URL`).
2. **Colección:** El menú filtra únicamente por **Árabes**, **Mujeres**, **Hombres** y **Ver Todo** (usando la columna `Categoría` de Sheets).
3. **Carrito Seguro:** `localStorage` (`aromistaCart`) guarda solo `{ id, quantity }`. Los precios y stock se verifican siempre contra el catálogo oficial en memoria y luego en el servidor (`create-preference.js`).
4. **Pagos:**
   - Productos con precio (`price > 0`) → **Mercado Pago Uruguay (Checkout Pro)** hasta 12 cuotas o débito.
   - Productos sin precio (`price` vacío o `0`) → Exclusivamente **WhatsApp ("Consultar Precio")**.
5. **Blog Editable:** Los artículos se leen de la pestaña `Blog` de Sheets (`?action=getBlog`). Si la pestaña está vacía, muestra los 15 artículos base locales. Las imágenes subidas desde `#/admin-blog` se guardan en **Google Drive**.

---

## 2. Mapa de Credenciales y Dónde Va Cada Una

| Credencial | Qué es | Pública / Secreta | Dónde se obtiene | Dónde se configura |
| :--- | :--- | :--- | :--- | :--- |
| **`SCRIPT_URL`** | URL `/exec` de Google Apps Script | Pública | Sheets → Extensiones → Apps Script → Implementar | `index.html`, `create-preference.js`, `mp-webhook.js` |
| **`BLOG_ADMIN_PASSWORD`** | Clave para editar el Blog en `#/admin-blog` | **Secreta** | La defines tú | Apps Script → Configuración del proyecto → Propiedades |
| **`MP_PUBLIC_KEY`** | Clave pública de Mercado Pago UY | Pública | Mercado Pago Developers → Tu App → Credenciales | `index.html` (`const MP_PUBLIC_KEY = '...'`) |
| **`MP_ACCESS_TOKEN`** | Clave privada de cobros de Mercado Pago | **MUY SECRETA** | Mercado Pago Developers → Tu App → Credenciales | **Solo** Netlify → Environment variables |
| **`MP_WEBHOOK_SECRET`** | Firma HMAC de notificaciones de pago | **Secreta** | Mercado Pago Developers → Webhooks | **Solo** Netlify → Environment variables |
| **`WHATSAPP_NUMBER`** | Número UY sin `+` (`59892447127`) | Pública | Tu WhatsApp | `index.html` (`const WHATSAPP_NUMBER = '...'`) |

> ⚠️ **Regla de Oro de Mercado Pago:** `MP_PUBLIC_KEY` (en `index.html`) y `MP_ACCESS_TOKEN` (en Netlify) **deben pertenecer exactamente a la misma aplicación y al mismo entorno** (ambas de **Prueba** o ambas de **Producción**).

---

## 3. Google Sheets (`Aromista.uy`) y Apps Script (`Code.gs`)

### 3.1. Columnas de la hoja principal de productos
La primera fila (encabezados exactos) de la hoja principal debe ser:
`id` | `name` | `images` | `price` | `description` | `Categoría` | `Stock`

- **`price`:** Número entero/decimal en UYU (ej: `1750`). Dejar **vacío** para que salga como *"Consultar Precio"* (WhatsApp).
- **`Stock`:** Número entero. `0` = *Agotado*. Vacío = sin límite numérico (`999`).
- **`Categoría`:** Valores separados por coma: `Arabe`, `Mujer`, `Hombre` (las tildes y espacios se normalizan automáticamente).
- **`images`:** Rutas relativas de GitHub (ej: `images/odisey aqua/1.webp, images/odisey aqua/2.webp`) o URLs `https://` separadas por coma.
- Las pestañas **`Clientes`**, **`Pedidos`** y **`Blog`** se crean automáticamente la primera vez que se usan.

### 3.2. Actualizar `Code.gs` (si algún día modificas el script)
1. Abre tu Google Sheet → **Extensiones → Apps Script**.
2. Edita y guarda (**Ctrl + S**).
3. Arriba a la derecha clic en **Implementar → Administrar implementaciones**.
4. Clic en el ícono del **Lápiz (Editar)** → **Versión: Nueva versión** → **Implementar**.
   *(Si creas una **Nueva implementación** en lugar de editar, cambiará la URL `/exec` y deberás actualizar `SCRIPT_URL` en `index.html`, `create-preference.js` y `mp-webhook.js`).*

### 3.3. Poner o cambiar la contraseña del Blog (`BLOG_ADMIN_PASSWORD`)
1. Google Sheet → **Extensiones → Apps Script**.
2. Barra lateral izquierda → **Engranaje (`Configuración del proyecto`)**.
3. Baja a **Propiedades de secuencia de comandos**:
   - Primera vez: **Agregar propiedad de secuencia de comandos** → Propiedad: `BLOG_ADMIN_PASSWORD` → Valor: tu clave → **Guardar**.
   - Para cambiarla: **Editar propiedades de secuencia de comandos** → cambia el valor → **Guardar**.
4. El cambio es inmediato (no requiere redeploy). Si tenías sesión abierta en el navegador, ve a `#/admin-blog` y pulsa **Cerrar Sesión**.

---

## 4. GitHub — Cómo Editar o Subir Archivos

1. Entra a tu repositorio en **github.com**.
2. **Para editar un archivo existente (ej: `index.html` o `MP_PUBLIC_KEY`):**
   - Haz clic en el archivo → ícono del **lápiz (Edit this file)** → realiza el cambio → botón verde **Commit changes...**.
3. **Para crear un archivo nuevo (ej: `MANUAL.md` o en `netlify/functions/`):**
   - **Add file → Create new file** → escribe el nombre (usa `/` para carpetas, ej: `netlify/functions/archivo.js`) → pega el contenido → **Commit changes...**.
4. **Para subir imágenes nuevas de perfumes en `images/`:**
   - Entra a `images/` (o crea la carpeta junto al archivo) → **Add file → Upload files** → arrastra tus `.webp` / `.jpg` → **Commit changes**.
   - Asegúrate de que la ruta escrita en la columna `images` de Google Sheets coincida **exactamente** (mayúsculas, espacios y extensión) con la carpeta y archivo en GitHub.

Cada **Commit** en la rama principal dispara automáticamente un nuevo despliegue en Netlify en ~30 segundos.

---

## 5. Netlify — Credenciales, Despliegue y Dominio Propio

### 5.1. Configurar variables de entorno
1. Entra a [app.netlify.com](https://app.netlify.com/) → tu sitio **`aromistauy`**.
2. Menú izquierdo → **Project configuration → Environment variables**.
3. Agrega / Edita (`Add a variable → Add a single variable → All deploy contexts`):
   - `MP_ACCESS_TOKEN` = tu Access Token de Mercado Pago.
   - `MP_WEBHOOK_SECRET` = la clave secreta del Webhook de Mercado Pago.

### 5.2. Hacer deploy limpio y verificar funciones
1. Menú izquierdo → **Deploys**.
2. Clic en **Trigger deploy → Clear cache and deploy site**.
3. Cuando diga **Published**, entra en el menú izquierdo a **Functions** (o **Logs & Metrics → Functions**) y confirma que aparezcan activas:
   - `create-preference`
   - `mp-webhook`

### 5.3. Conectar dominio propio (Hostinger + Netlify)
1. Compra **únicamente el dominio** en Hostinger (no necesitas plan de hosting).
2. En Netlify: **Domain management → Add a domain** → ingresa tu dominio → **Verify → Add domain**.
3. En Hostinger (**Dominios → DNS / Nameservers**):
   - **Opción A (Netlify DNS):** reemplaza los Nameservers en Hostinger por los 4 Nameservers (`nsone.net`) que indica Netlify.
   - **Opción B (Registros DNS en Hostinger):** crea registro `A` (`@` → `75.2.60.5`) y `CNAME` (`www` → `aromistauy.netlify.app`).
4. En Netlify → **Domain management → HTTPS**, verifica el certificado SSL activo y habilita **Force HTTPS**.
5. Actualiza la URL del Webhook en Mercado Pago cambiando `aromistauy.netlify.app` por tu nuevo dominio.

---

## 6. Mercado Pago Uruguay — Pruebas y Paso a Producción

Panel de desarrolladores: `https://www.mercadopago.com.uy/developers/panel/app`

### 6.1. Modo Pruebas (Sandbox)
1. En tu app (**AroMista Web**) selecciona el entorno **Prueba** → **Credenciales de prueba**:
   - `Public Key` → va en `index.html` (`MP_PUBLIC_KEY`).
   - `Access Token` → va en Netlify (`MP_ACCESS_TOKEN`).
2. En **Webhooks → Configurar notificaciones → Modo pruebas**:
   - URL: `https://aromistauy.netlify.app/.netlify/functions/mp-webhook`
   - Evento: **`Pagos` (`payment`)**.
   - Copia la **Clave secreta** y guárdala en Netlify como `MP_WEBHOOK_SECRET`.
3. **Probar compra (en ventana de Incógnito):**
   - Usa un email comprador distinto al de tu cuenta de vendedor.
   - Usa una Cédula Uruguaya válida (el formulario valida dígito verificador).
   - Tarjeta Visa de prueba: **`4509 9535 6623 3704`** | Vto: **`11/30`** | CVV: **`123`** | Titular: **`APRO`** (aprobado) u **`OTHE`** (rechazado) | Doc: `OTRO` `123456789`.

### 6.2. Pasar a Producción (Cobros Reales)
1. En Mercado Pago Developers → **Credenciales → Producción → Activar ambiente de producción**.
   - Sitio web: `https://aromistauy.netlify.app/` (o tu dominio propio).
2. Actualiza `MP_PUBLIC_KEY` en `index.html` (GitHub) con la **Public Key de Producción**.
3. En **Webhooks → Modo productivo**, configura `https://aromistauy.netlify.app/.netlify/functions/mp-webhook` (evento **`Pagos`**) y copia la **Clave secreta productiva**.
4. En Netlify (**Environment variables**), actualiza `MP_ACCESS_TOKEN` y `MP_WEBHOOK_SECRET` con los valores de **Producción**.
5. En Netlify haz **Deploys → Trigger deploy → Clear cache and deploy site**.
6. **Importante:** Para probar en producción usa la tarjeta/cuenta de un tercero (amigo/familiar); Mercado Pago bloquea autopagos con la cuenta del mismo vendedor.

---

## 7. Operación Diaria del Blog Editable (`#/admin-blog`)

1. Entra a `https://aromistauy.netlify.app/#/admin-blog` (o **Blog → Administrar Blog**).
2. Ingresa tu `BLOG_ADMIN_PASSWORD`.
3. **Solo primera vez:** haz clic en **Cargar 15 artículos iniciales a Sheets** (crea y puebla la pestaña `Blog`).
4. **Crear artículo:** pulsa **Nuevo**, llena Título, Autor, Resumen, Introducción, Contenido (usa los botones `Subtítulo`, `Párrafo`, `Negrita`, `Lista`) y sube la imagen desde **Subir Imagen** (se comprime y guarda automáticamente en tu Google Drive carpeta `AroMista Blog Images`). Pulsa **Guardar en Google Sheets**.
5. **Editar / Borrar:** en la lista de la derecha haz clic en **Editar** o **Borrar**.

---

## 8. Seguridad Implementada (Qué NO Modificar)

- **Nunca mover `MP_ACCESS_TOKEN` o `MP_WEBHOOK_SECRET` a `index.html`:** deben vivir solo en Netlify.
- **No guardar precios en `localStorage`:** `index.html` solo guarda IDs y cantidades, y `create-preference.js` vuelve a leer los precios reales desde Google Sheets.
- **CSP (`<meta http-equiv="Content-Security-Policy">`) y `_headers`:** si agregas un servicio externo nuevo (ej: Google Analytics o Píxel), deberás autorizar su dominio en el `<meta>` CSP de `index.html` o el navegador lo bloqueará.

---

## 9. Guía Rápida de Resolución de Problemas (Troubleshooting)

| Síntoma / Error | Causa Probable | Cómo Resolverlo |
| :--- | :--- | :--- |
| **"Error al conectar con el catálogo"** o no cargan perfumes | `SCRIPT_URL` desactualizada o permisos de Apps Script cerrados | Verifica en Apps Script que esté implementado como *Aplicación web → Cualquier usuario* y que `SCRIPT_URL` coincida en `index.html` y las 2 funciones de Netlify. |
| **Error 404 al pulsar Pagar** (`/.netlify/functions/create-preference`) | Falta el archivo en `netlify/functions/` o no desplegó Netlify | Revisa que la ruta en GitHub sea exactamente `netlify/functions/create-preference.js` y ejecuta **Clear cache and deploy site** en Netlify. |
| **Error 500: "Falta configurar MP_ACCESS_TOKEN"** | Variable no cargada o sin redeploy después de crearla | Agrega `MP_ACCESS_TOKEN` en Netlify → **All deploy contexts** y luego ejecuta **Clear cache and deploy site**. |
| **No aparece el botón azul de Wallet Brick** (pero sí el botón directo) | `MP_PUBLIC_KEY` (en `index.html`) y `MP_ACCESS_TOKEN` (en Netlify) son de distinto entorno (uno Prueba y otro Producción) o hay AdBlocker | Verifica que ambas credenciales sean del mismo entorno y aplicación. El botón directo de Checkout Pro sigue funcionando como respaldo. |
| **Error "Una de las partes es de prueba" o rechazo en pago de prueba** | Estás probando en el navegador con la misma sesión de vendedor de Mercado Pago | Abre una **ventana de Incógnito** y usa un email comprador diferente al de tu cuenta de Mercado Pago. |
| **Se cobró en MP pero no bajó el `Stock` en Google Sheets** | Webhook mal configurado o `MP_WEBHOOK_SECRET` distinto | Revisa en Mercado Pago **Webhooks** que la URL sea `https://aromistauy.netlify.app/.netlify/functions/mp-webhook`, evento `Pagos`, y revisa los logs en **Netlify → Functions → mp-webhook**. |
| **La foto de un perfume nuevo muestra el Logo de AroMista** | La ruta en `images` de Sheets no coincide exacto con el nombre de carpeta/archivo en GitHub (tildes, mayúsculas, espacios) | Compara letra por letra el nombre en GitHub con la celda `images` de Sheets. Evita `..` o comillas en el nombre del archivo. |
| **Imagen del Blog subida no se ve** | No aceptaste permisos de Google Drive en Apps Script | En Apps Script ejecuta cualquier cambio menor o re-implementa como **Nueva versión** y acepta los permisos de Google Drive cuando Google lo solicite. |
| **"Contraseña de administrador incorrecta" en `#/admin-blog`** | No se creó `BLOG_ADMIN_PASSWORD` o tiene espacios extra | Ve a Apps Script → **Engranaje → Propiedades de secuencia de comandos**, verifica `BLOG_ADMIN_PASSWORD` sin espacios al principio/final y vuelve a ingresar tras pulsar **Cerrar Sesión**. |
| **Para diagnosticar cualquier fallo técnico** | Necesitas ver el error exacto | Abre tu web en Chrome, presiona **F12 → Consola** (y pestaña **Red / Network**) para ver el mensaje rojo exacto antes de corregir. |
