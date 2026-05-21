# Mi Agenda — Guía de instalación

Tu app de tareas y calendario, lista para usar. Esta guía te lleva paso a paso desde tener el archivo a tenerla instalada en tu celular.

---

## Qué incluye este paquete

```
mi-agenda/
├── index.html              ← La app (toda la lógica está aquí dentro)
├── manifest.json           ← Le dice al celular que es una "app instalable"
├── sw.js                   ← Permite que funcione sin internet
├── icons/                  ← Íconos en distintos tamaños
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   ├── icon-180.png
│   ├── icon-32.png
│   └── icon-source.svg     ← Versión editable para cambiar el diseño
└── README.md               ← Este archivo
```

---

## Cómo instalarla en tu celular (5 pasos, ~10 minutos)

Las PWA necesitan estar publicadas en una dirección web con HTTPS para que el celular permita instalarlas. La forma más fácil y gratis es Netlify Drop.

### Paso 1 — Sube el folder a Netlify

1. Entra a **https://app.netlify.com/drop** desde tu computadora
2. Vas a ver una caja grande que dice "Drag and drop your site folder here"
3. **Arrastra la carpeta `mi-agenda` completa** (no los archivos sueltos, la carpeta entera) a esa caja
4. Espera unos 10–20 segundos
5. Netlify te dará una URL del estilo `https://nombre-aleatorio-12345.netlify.app`

> No necesitas crear cuenta para esto. La URL queda viva permanentemente con ese nombre raro. Si después quieres cambiar el nombre a algo como `mi-agenda.netlify.app`, créate cuenta gratis y desde el panel cambias el subdominio.

### Paso 2 — Abre la URL en tu celular

1. Copia la URL que te dio Netlify
2. Mándatela a ti mismo por WhatsApp o email
3. Ábrela en **Chrome** desde tu celular Android

### Paso 3 — Instálala como app

En Chrome del celular:

1. Toca los tres puntos arriba a la derecha (⋮)
2. Toca **"Instalar app"** o **"Añadir a pantalla principal"**
3. Acepta
4. Listo: ya tienes el ícono en tu pantalla de inicio, igual que cualquier otra app

> Si no aparece "Instalar app", verifica que estás en Chrome (no en otro navegador) y que la URL empieza con `https://`. La app también te mostrará un banner para instalar después de 5 segundos.

### Paso 4 — Personalízala

Abre la app y toca el ícono de **ajustes** (engranaje arriba a la derecha):

- **Nombre de la app**: cambia "Mi Agenda" por lo que quieras (ej. "Pendientes Juan")
- **Tema**: claro / oscuro / automático
- **Categorías**: edita nombres, colores, o agrega/elimina categorías
- **Datos**: descarga respaldos JSON cuando quieras

### Paso 5 — Úsala

- **+** (botón flotante abajo a la derecha): agregar tarea
- Toca cualquier tarea para editarla
- Toca el círculo a la izquierda de una tarea para marcarla como hecha
- **Calendario / Lista / Próximas**: cambia de vista con los tabs arriba
- **PDF** (ícono arriba): genera el PDF para compartir por WhatsApp

---

## Cómo compartir tu calendario por WhatsApp

1. Toca el ícono de documento (PDF) arriba a la derecha
2. Elige rango: **Esta semana** / **Próximos 7 días** / **Este mes**
3. (Opcional) Filtra categorías que quieras incluir
4. Toca **Generar PDF**
5. Se descarga un PDF en tu celular
6. Abre WhatsApp, comparte → selecciona el archivo descargado

El PDF tiene tu nombre de app arriba, las tareas agrupadas por día, con horas, categorías con sus colores, y notas.

---

## Cosas que tienes que saber (las honestas)

### ✅ Lo que esta app SÍ hace
- Funciona offline 100% (después de la primera carga)
- Se instala como app nativa en Android (ícono, abre fullscreen, etc.)
- Guarda todas tus tareas en tu celular
- Exporta a PDF con tu marca
- Tema claro / oscuro
- Categorías personalizables con colores
- Adjuntos: fotos (comprimidas) y links
- Respaldos manuales en JSON

### ⚠️ Lo que esta app NO hace (limitaciones honestas)
- **No sincroniza entre dispositivos automáticamente.** Los datos viven en el navegador de tu celular. Si abres la app en tu compu (misma URL de Netlify), verás una agenda vacía hasta que importes un respaldo JSON.
- **Si borras los datos del navegador o desinstalas la app, pierdes las tareas.** Por eso: **exporta JSON cada semana** (Ajustes → Respaldar) y guárdalo en tu Google Drive.
- **No envía notificaciones push.** Esta es una limitación de PWAs en iOS y requiere setup adicional en Android. Para V2.
- **El "límite" de almacenamiento del navegador es ~5–10 MB.** Suficiente para miles de tareas, pero si subes muchas fotos grandes te llenas. La app comprime las imágenes automáticamente.

---

## Plan para sincronizar entre celular y computadora (manual)

Como no hay backend, el flujo manual es:

1. **Una vez por semana**, en tu celular: Ajustes → Exportar → se descarga `mi-agenda-backup-2026-05-20.json`
2. Comparte ese archivo a Google Drive desde el celular (botón compartir → Drive)
3. Si vas a tu compu y abres la app: descarga el JSON de Drive, en Ajustes → Importar
4. Trabaja en compu, vuelve a exportar JSON, lo subes a Drive, lo importas en celular

Es manual pero funciona. Si esto se vuelve molesto, considera el upgrade a AppSheet pagado ($5/mes) que sincroniza solo.

---

## Cómo cambiar el diseño / marca

### Cambiar el ícono
1. Edita `icons/icon-source.svg` con cualquier editor de texto, Figma, o Illustrator
2. Exporta a PNG en estos tamaños y reemplaza los archivos: 192px, 512px, y un maskable de 512px
3. Resube el folder a Netlify (drag and drop de nuevo sobre tu site, sobrescribe)

### Cambiar el nombre de la app
- Desde **dentro de la app**: Ajustes → Nombre de la app. Esto cambia el nombre que ves dentro.
- Para el nombre que aparece en la pantalla de inicio del celular: edita `manifest.json`, cambia `"name"` y `"short_name"`, y vuelve a desplegar.

### Cambiar los colores
- Los colores principales están en el CSS dentro de `index.html`, busca `:root {` y `[data-theme="dark"] {`. Cambia los valores hex.
- Los colores de categorías se editan dentro de la app: Ajustes → Categorías.

---

## Solución de problemas comunes

**"No me aparece la opción de instalar"**
→ Necesitas Chrome en Android (no Firefox ni Samsung Internet). Verifica que la URL es `https://` (no `http://`). Espera 5 segundos a que aparezca el banner azul.

**"Mis tareas desaparecieron"**
→ Probablemente borraste datos del navegador. Si tienes un respaldo JSON, impórtalo. Por eso es importante exportar JSON regularmente.

**"El PDF se ve raro"**
→ Genera de nuevo. Si el problema persiste, verifica que tienes conexión a internet la primera vez que generas un PDF (descarga jsPDF).

**"Quiero usar la app en mi compu"**
→ Solo abre la misma URL de Netlify en cualquier navegador. Funciona idéntico. Recuerda que los datos son por dispositivo: importa el JSON si quieres ver lo mismo en ambos.

**"Quiero un APK real, no PWA"**
→ Pasos para convertir a APK real (avanzado, opcional):
1. Ve a https://www.pwabuilder.com
2. Pega la URL de tu app en Netlify
3. Sigue el flujo para Android — te genera un `.apk` descargable
4. Habilita "Instalar de fuentes desconocidas" en tu celular para sideloadear
5. Esto sigue siendo gratis pero requiere unos minutos extra

---

## Próximos pasos sugeridos (opcionales)

1. **Hoy**: Sube a Netlify e instálala en tu celular. Agrega 5–10 tareas reales para probar.
2. **Esta semana**: Personaliza nombre, colores, categorías. Usa la app de verdad.
3. **En 7 días**: Genera tu primer PDF, mándalo por WhatsApp a alguien. Toma nota de qué te gustaría que se viera diferente.
4. **Cuando tengas tiempo**: Considera generar el APK real con PWABuilder (15 min extra) o investigar AppSheet si quieres cloud sync automático.

---

¡Disfruta tu agenda!
