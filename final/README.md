# Landing IRPH - Rafael Revelles Abogados

Landing page profesional para captación de clientes de reclamaciones IRPH en Granada.

## 📂 Estructura simplificada

```
├── index.html          # Página principal (todo en uno)
├── styles.css          # Estilos CSS completos
├── script.js           # JavaScript (FAQ, scroll, etc.)
└── assets/            
    └── logo/          
        └── Logo-Rafa-Revelles.jpg
```

## 🚀 Cómo usar

### Abrir directamente en el navegador

1. **Haz doble clic en `index.html`**
2. Se abrirá en tu navegador predeterminado
3. ¡Listo! La web funciona completamente sin servidor

### Usar con VSCode Live Server

1. Abre esta carpeta en VSCode
2. Instala la extensión "Live Server"
3. Click derecho en `index.html` → "Open with Live Server"
4. Se abrirá en `http://127.0.0.1:5500`

## 📧 Configurar el formulario de contacto

El formulario usa **Web3Forms**, un servicio gratuito para recibir emails sin backend:

1. Ve a https://web3forms.com
2. Registra tu email: `administracion@revellesabogados.es`
3. Copia tu Access Key
4. Abre `index.html` (línea 244) y busca:
   ```html
   <input type="hidden" name="access_key" value="TU_ACCESS_KEY_AQUI">
   ```
5. Reemplaza `TU_ACCESS_KEY_AQUI` con tu clave real
6. ¡Listo! Los formularios llegarán a tu email

**Alternativas gratuitas:**
- Formspree: https://formspree.io
- Getform: https://getform.io  
- EmailJS: https://www.emailjs.com

## ✅ Características

- ✅ **Sin instalación**: Abre directamente en cualquier navegador
- ✅ **Sin dependencias**: No necesita Node.js, npm, ni servidor
- ✅ **100% vanilla**: HTML5, CSS3, JavaScript puro
- ✅ **SEO optimizado**: Meta tags, JSON-LD schemas, Open Graph
- ✅ **Mobile-first**: Responsive design completo
- ✅ **Interactivo**: FAQ accordion, smooth scroll, animaciones
- ✅ **Formulario funcional**: Con Web3Forms (configuración requerida)

## 🌐 Subir a internet

### Hostinger / cPanel

1. Accede a tu hosting por FTP
2. Sube todos los archivos a `public_html/`
3. ¡Listo! Tu web estará en tu dominio

### GitHub Pages (gratis)

1. Sube estos archivos a un repositorio GitHub
2. Activa GitHub Pages en Settings → Pages
3. URL: `https://tu-usuario.github.io/tu-repo`

### Netlify (gratis)

1. Arrastra esta carpeta a https://app.netlify.com/drop
2. ¡Web online en segundos!

### Vercel (gratis)

1. Sube a GitHub
2. Importa en https://vercel.com
3. Deploy automático

## 📱 Compatibilidad

La web funciona perfectamente en:
- ✅ Chrome, Firefox, Safari, Edge
- ✅ Móviles iOS y Android
- ✅ Tablets
- ✅ Cualquier resolución de pantalla

## 🎨 Personalización

### Cambiar colores

Edita `styles.css` (líneas 8-20) para cambiar la paleta:

```css
:root {
    --color-primary: #C5A447;  /* Color dorado principal */
    --color-primary-dark: #A68735;
    /* ... */
}
```

### Editar contenido

Abre `index.html` en cualquier editor de texto y modifica:
- Textos
- Teléfonos
- Emails
- Direcciones
- FAQ

## 📞 Datos de contacto configurados

- **Nombre**: Rafael Revelles Abogados
- **Dirección**: Acera del Darro, 72, 3º Izq — 18005 Granada
- **Teléfono**: +34 958 52 20 02
- **Email**: administracion@revellesabogados.es
- **Horario**: Lunes a Viernes, 9:00-14:00 | 16:00-19:00

## 🔧 Editar en VSCode

1. Abre esta carpeta en VSCode
2. Edita `index.html` para cambiar contenido
3. Edita `styles.css` para cambiar estilos
4. Edita `script.js` para cambiar funcionalidad
5. Usa "Live Server" para ver cambios en tiempo real

## 📝 Notas importantes

- **No requiere instalación de software** (funciona con doble clic)
- **Debes configurar Web3Forms** para que el formulario funcione
- Todos los archivos son independientes y portables
- Las rutas son relativas (funcionan en cualquier ubicación)

## ⚖️ Licencia

© 2025 Rafael Revelles Abogados. Todos los derechos reservados.
