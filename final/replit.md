# Rafael Revelles Abogados - Landing IRPH

## Descripción

Landing page profesional en HTML/CSS/JS puro para captación de clientes de reclamaciones IRPH (Índice de Referencia de Préstamos Hipotecarios) en Granada.

## Estructura Simplificada

```
final/
├── index.html          # Página principal completa
├── styles.css          # Estilos CSS
├── script.js           # JavaScript (FAQ, scroll)
└── assets/logo/        # Logo del despacho
```

## Características

### Técnicas
- **Frontend**: HTML5, CSS3, JavaScript vanilla
- **Sin backend**: Formulario con Web3Forms
- **Sin dependencias**: No requiere Node.js ni npm
- **Portable**: Funciona con doble clic en index.html

### Funcionalidades
- ✅ Landing page completa con todas las secciones
- ✅ Formulario de contacto (requiere configurar Web3Forms)
- ✅ FAQ accordion interactivo
- ✅ Scroll suave
- ✅ Botón scroll to top
- ✅ Mobile-first responsive design
- ✅ SEO completo (meta tags, JSON-LD, Open Graph)

### SEO Implementado
- Meta tags optimizados para "reclamar IRPH Granada"
- JSON-LD schemas: LegalService, LocalBusiness, FAQPage
- Open Graph y Twitter Cards
- Canonical URLs
- robots.txt y sitemap.xml en documentación

## Configuración del Formulario

El formulario usa **Web3Forms** (servicio gratuito):

1. Registrarse en https://web3forms.com
2. Obtener Access Key
3. Editar `index.html` línea 244:
   ```html
   <input type="hidden" name="access_key" value="TU_ACCESS_KEY_AQUI">
   ```
4. Reemplazar con tu clave

Los emails llegarán a: `administracion@revellesabogados.es`

## Uso en Replit

Esta es una versión standalone que **no requiere workflow** porque no tiene servidor.

Para previsualizar en Replit:
1. Puedes usar la extensión de navegador web
2. O configurar un servidor HTTP simple si lo deseas

## Uso Local (VSCode)

### Opción 1: Doble clic
- Haz doble clic en `index.html`
- Se abre en tu navegador

### Opción 2: Live Server (recomendado)
1. Instala extensión "Live Server" en VSCode
2. Click derecho en `index.html` → "Open with Live Server"
3. Se abre en `http://127.0.0.1:5500`

## Deployment

### Hostinger / cPanel
Sube todos los archivos a `public_html/`

### GitHub Pages
1. Sube a GitHub
2. Activa Pages en Settings

### Netlify / Vercel
Arrastra la carpeta o conecta con GitHub

## Datos de Contacto

- **Nombre**: Rafael Revelles Abogados
- **Dirección**: Acera del Darro, 72, 3º Izq — 18005 Granada
- **Teléfono**: +34 958 52 20 02
- **Email**: administracion@revellesabogados.es
- **Horario**: Lunes a Viernes, 9:00-14:00 | 16:00-19:00

## Próximas Mejoras Potenciales

- Base de datos para almacenar leads (requeriría backend)
- Panel de administración
- Calculadora IRPH interactiva
- Integración con CRM
- Sistema de emails automáticos
- Chat en vivo

## Conversión de Proyecto

Este proyecto originalmente tenía un backend Node.js + Express + TypeScript, pero se simplificó a HTML/CSS/JS puro para facilitar:
- Edición directa en VSCode
- Despliegue en cualquier hosting
- Sin necesidad de servidor Node.js
- Portabilidad total

## Licencia

© 2025 Rafael Revelles Abogados. Todos los derechos reservados.
