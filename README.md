# Encuesta de Protección Financiera · MetLife / Seguros Norhein

Aplicativo web en línea con dos páginas:

- **`index.html`** — enlace **público** que envías al cliente. Contesta su encuesta en línea desde cualquier dispositivo con internet.
- **`asesor.html`** — enlace **privado** (con contraseña) donde tú o tu equipo consultan las respuestas recibidas y descargan el PDF de diagnóstico.

Backend sin costo basado en **Google Sheets + Google Apps Script**. No requiere servidor ni suscripción.

---

## 📁 Archivos del proyecto

```
encuesta-norhein/
├── index.html         ← Encuesta pública del cliente
├── asesor.html        ← Tablero privado del asesor
├── apps-script.gs     ← Código backend (se pega en Google Apps Script)
├── logo-metlife.png   ← Logo oficial de MetLife
├── logo-norhein.png   ← Logo oficial de Seguros Norhein
└── README.md          ← Este archivo
```

> **Nota sobre los logos:**
> - `logo-metlife.png` se muestra sobre una placa blanca (co-branding corporativo estándar) tanto en el header como en el PDF.
> - `logo-norhein.png` se integra directamente al header azul marino usando `mix-blend-mode: screen`, que hace desaparecer el fondo oscuro del logo dejando visibles solo las líneas luminosas de la brújula.
> - Para actualizar cualquier logo, reemplaza el archivo PNG manteniendo el mismo nombre; no hace falta tocar el código.

---

## 🚀 Instalación paso a paso (una sola vez, ~15 minutos)

### Paso 1 · Crear la Hoja de Google

1. Entra a [sheets.new](https://sheets.new) con la cuenta `sistemasdeventaefectiva@gmail.com`.
2. Nombra el archivo: **"Encuestas Norhein - Respuestas"**.
3. No necesitas crear columnas; el script lo hará automáticamente.

### Paso 2 · Pegar el código del backend

1. En la misma hoja, abre el menú **Extensiones → Apps Script**.
2. Borra el código de ejemplo (`function myFunction() {}`).
3. Abre el archivo `apps-script.gs` de este proyecto y copia TODO su contenido.
4. Pégalo en el editor de Apps Script.
5. **IMPORTANTE:** edita las dos primeras líneas de configuración:
   ```js
   const ADMIN_TOKEN  = 'CAMBIAR_POR_UN_TOKEN_SEGURO_2026';   // Tu contraseña del tablero
   const NOTIFY_EMAIL = 'sistemasdeventaefectiva@gmail.com';   // Tu correo
   ```
   - Cambia `ADMIN_TOKEN` por una cadena larga y única (ej. `norhein-metlife-2026-xyz789`). Esta será la contraseña del tablero.
   - El `NOTIFY_EMAIL` es donde llegarán los avisos de nuevas encuestas.
6. Guarda con `Ctrl+S` / `Cmd+S` y nombra el proyecto: **"Encuesta Norhein - Backend"**.

### Paso 3 · Publicar el backend como Web App

1. En Apps Script haz clic en **Implementar → Nueva implementación**.
2. Haz clic en el engrane ⚙️ junto a "Seleccionar tipo" → elige **Aplicación web**.
3. Configura así:
   - **Descripción:** `Backend Encuesta Norhein v1`
   - **Ejecutar como:** `Yo (sistemasdeventaefectiva@gmail.com)`
   - **Quién tiene acceso:** `Cualquier usuario` ← importante, aunque suene inseguro, es necesario para que la encuesta pública funcione. La seguridad real está en el `ADMIN_TOKEN`.
4. Haz clic en **Implementar**.
5. La primera vez te pedirá autorización → aceptar todos los permisos (de Google Drive y Gmail).
6. Al final te mostrará una URL que termina en `/exec` — algo como:
   ```
   https://script.google.com/macros/s/AKfycbxxxxxxxxxxxxxxxxxxxxxx/exec
   ```
7. **Cópiala.** La vas a necesitar en el siguiente paso.

### Paso 4 · Configurar las páginas HTML

Edita `index.html` → busca este bloque cerca del inicio del `<script>`:

```js
window.APP_CONFIG = {
  WEBHOOK_URL: 'PEGAR_AQUI_LA_URL_DE_APPS_SCRIPT',
  ASESOR_NOMBRE: 'Promotoría Seguros Norhein',
  ASESOR_TELEFONO: '442 573 5373',
  ASESOR_CORREO: 'contacto@segurosnorhein.com'
};
```

Pega la URL que copiaste en `WEBHOOK_URL`. Ajusta nombre, teléfono y correo del asesor.

Edita `asesor.html` → busca el mismo bloque:

```js
window.APP_CONFIG = {
  WEBHOOK_URL: 'PEGAR_AQUI_LA_URL_DE_APPS_SCRIPT',
  ADMIN_TOKEN: 'CAMBIAR_POR_UN_TOKEN_SEGURO_2026'
};
```

Pega la **misma URL** y el **mismo token** que pusiste en el Apps Script.

### Paso 5 · Subir a GitHub Pages

1. Crea un nuevo repositorio público en tu cuenta de GitHub `svefectiva` (ej. `encuesta-norhein`).
2. Sube los tres archivos: `index.html`, `asesor.html`, y opcionalmente el README.
   - **No subas `apps-script.gs`** si prefieres mantener el código del backend privado (aunque no contiene secretos).
3. En el repo: **Settings → Pages → Source: Deploy from a branch → Branch: main, folder: /(root)**.
4. En 1-2 minutos tendrás dos URLs funcionando:
   - **Cliente:** `https://svefectiva.github.io/encuesta-norhein/`
   - **Asesor:** `https://svefectiva.github.io/encuesta-norhein/asesor.html`

---

## 📲 Uso diario

### Enviar la encuesta a un cliente
Comparte por WhatsApp o correo el enlace del cliente:
```
https://svefectiva.github.io/encuesta-norhein/
```

### Revisar las respuestas
Entra tú o tu equipo al enlace privado:
```
https://svefectiva.github.io/encuesta-norhein/asesor.html
```
Escribe la contraseña (`ADMIN_TOKEN`) y verás:
- Tabla de todas las encuestas recibidas
- Buscador por nombre o teléfono
- Filtros por nivel de protección y urgencia
- Estadísticas rápidas (hoy, urgentes, expuestos)
- Botón **Ver** → abre el detalle completo del prospecto
- Botón **PDF** → descarga el diagnóstico listo para imprimir
- Botón **WhatsApp** → abre chat con el prospecto con mensaje prellenado
- Botón **CSV** → exporta todas las respuestas a Excel

### También puedes revisar en Google Sheets
La Hoja de Google crece automáticamente con cada respuesta. La puedes usar como CRM ligero o conectarla con tu sistema de cartera.

---

## 🔒 Seguridad

- La página del cliente es **pública** (como cualquier formulario de Google Forms).
- La página del asesor está protegida por contraseña (`ADMIN_TOKEN`). Esta contraseña vive en el navegador del asesor. No es seguridad bancaria pero es suficiente para datos de prospectos.
- Los datos viajan por HTTPS directamente a la infraestructura de Google.
- Para mayor seguridad: cambia el `ADMIN_TOKEN` periódicamente actualizándolo tanto en `apps-script.gs` (volver a implementar como Nueva versión) como en `asesor.html`.

---

## 🛠 Modificaciones útiles

### Cambiar las preguntas
Edita directamente los `<section class="step">` en `index.html`. Añade/quita opciones de las listas `option-card`.

### Cambiar los colores de marca
Al inicio de `index.html` y `asesor.html`, en el bloque `:root { ... }`, ajusta:
- `--metlife-blue` / `--metlife-navy` (azul MetLife)
- `--norhein-red` (rojo Norhein)
- `--accent-gold` (dorado de acento)

### Cambiar la lógica de diagnóstico
En `index.html`, función `diagnosticar(d)`. Puedes ajustar pesos y umbrales.

### Enviar aviso a varios correos
En `apps-script.gs`:
```js
const NOTIFY_EMAIL = 'correo1@gmail.com, correo2@gmail.com';
```

---

## ❓ Solución de problemas

**"No pudimos enviar tu encuesta"** desde la vista del cliente
→ Revisa que la URL en `WEBHOOK_URL` esté completa y termine en `/exec`.

**"unauthorized" en el tablero del asesor**
→ El `ADMIN_TOKEN` en `asesor.html` no coincide con el de `apps-script.gs`. Deben ser idénticos.

**Al cambiar el código del Apps Script no se actualiza**
→ Debes hacer **Implementar → Administrar implementaciones → ✏️ Editar → Versión: Nueva versión → Implementar**. Cada cambio requiere una nueva versión.

**No llegan los correos de notificación**
→ Revisa la carpeta de spam en Gmail. El primer correo puede tardar en entregarse mientras Google valida el script.

---

**Promotoría Seguros Norhein** · Agente autorizado MetLife México
Desarrollado por *Sistemas de Venta Efectiva · by Moisés Aram*
