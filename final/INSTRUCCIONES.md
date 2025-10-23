# 📋 Instrucciones de Uso - Landing IRPH

## ✅ Todo está listo para usar

Tu landing page está completamente funcional y lista para abrir en cualquier navegador.

## 🚀 Cómo abrir la web

### En tu ordenador (VSCode o cualquier editor):

1. **Descarga** esta carpeta `final/` a tu ordenador
2. **Haz doble clic** en `index.html`
3. ¡Se abrirá en tu navegador! 🎉

### Con Live Server en VSCode (recomendado):

1. Abre la carpeta `final/` en VSCode
2. Instala la extensión "Live Server" (gratis)
3. Click derecho en `index.html` → "Open with Live Server"
4. La web se abrirá en `http://127.0.0.1:5500`

## ⚠️ IMPORTANTE: Configurar el formulario

El formulario **NO FUNCIONARÁ** hasta que configures tu email. Es muy fácil:

### Paso 1: Obtener tu Access Key (gratis)

1. Ve a https://web3forms.com
2. Introduce tu email: `administracion@revellesabogados.es`
3. Te enviarán un Access Key (clave única)

### Paso 2: Configurar en el HTML

1. Abre `index.html` en VSCode o cualquier editor
2. Busca la línea **244** (o busca "TU_ACCESS_KEY_AQUI")
3. Verás esto:
   ```html
   <input type="hidden" name="access_key" value="TU_ACCESS_KEY_AQUI">
   ```
4. Reemplaza `TU_ACCESS_KEY_AQUI` con tu clave real
5. Guarda el archivo

¡Listo! Ahora los formularios llegarán a tu email automáticamente.

## 📁 Archivos incluidos

```
final/
├── index.html          ← Página web completa
├── styles.css          ← Diseño y colores
├── script.js           ← Interactividad (FAQ, scroll)
├── assets/logo/        ← Logo del despacho
├── README.md           ← Documentación técnica
├── INSTRUCCIONES.md    ← Este archivo
└── .gitignore          ← Para Git (opcional)
```

## 🌐 Subir a internet

### Opción 1: Hostinger (tu hosting actual)

1. Accede a tu panel de Hostinger
2. Ve a "Administrador de archivos" o usa FTP (FileZilla)
3. Sube **todos los archivos** de esta carpeta a `public_html/`
4. ¡Tu web estará online en tu dominio!

### Opción 2: GitHub Pages (gratis)

1. Sube estos archivos a GitHub
2. Activa Pages en Settings
3. URL gratis: `https://tu-usuario.github.io`

### Opción 3: Netlify (gratis, muy fácil)

1. Ve a https://app.netlify.com/drop
2. Arrastra esta carpeta completa
3. ¡Web online en 30 segundos!

## ✏️ Personalizar la web

### Cambiar textos

1. Abre `index.html` en VSCode
2. Busca el texto que quieres cambiar
3. Edita y guarda
4. Recarga el navegador para ver cambios

### Cambiar colores

1. Abre `styles.css`
2. Ve a las primeras líneas (8-20)
3. Cambia los valores de color:
   ```css
   --color-primary: #C5A447;  /* Color dorado */
   ```

### Cambiar logo

1. Guarda tu nuevo logo en `assets/logo/`
2. Abre `index.html`
3. Busca `Logo-Rafa-Revelles.jpg`
4. Reemplaza por el nombre de tu archivo

## 📞 Contacto configurado

- **Teléfono**: +34 958 52 20 02
- **Email**: administracion@revellesabogados.es
- **Dirección**: Acera del Darro, 72, 3º Izq — 18005 Granada

Si quieres cambiarlos, edita `index.html` y busca estos datos.

## ❓ Preguntas frecuentes

### ¿Necesito instalar algo?
No. Solo necesitas un navegador web.

### ¿Funciona sin internet?
Sí para verla localmente. Pero las fuentes de Google requieren internet.

### ¿Por qué no funciona el formulario?
Debes configurar Web3Forms (ver arriba).

### ¿Puedo usar otro servicio de formularios?
Sí. Alternativas: Formspree, Getform, EmailJS.

### ¿Cómo edito la web?
Con cualquier editor de texto. Recomendamos VSCode (gratis).

## 🎯 Próximos pasos recomendados

1. ✅ Configurar Web3Forms para el formulario
2. ✅ Probar la web en tu móvil
3. ✅ Subir a tu hosting (Hostinger)
4. ✅ Verificar que el formulario envía emails
5. ✅ Compartir la URL con clientes

## 💡 Ventajas de esta versión

- ✅ No necesita servidor Node.js
- ✅ Funciona en cualquier hosting
- ✅ Editable directamente en VSCode
- ✅ Muy ligera y rápida
- ✅ Compatible con todos los navegadores
- ✅ SEO optimizado

## 🆘 ¿Necesitas ayuda?

Si tienes dudas sobre:
- Cómo subir a Hostinger
- Configurar Web3Forms
- Editar textos o colores
- Cualquier otra cosa

Revisa el `README.md` para más detalles técnicos.

---

**¡Tu landing page está lista! 🎉**

Solo falta configurar el formulario y subirla a tu hosting.
