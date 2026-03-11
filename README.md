# Evaluación de Riesgo Crediticio — PWA

App instalable como aplicación en celular y escritorio. Funciona offline.

## ⚡ Inicio rápido

```bash
# 1. Instalar dependencias
npm install

# 2. Desarrollo local
npm run dev

# 3. Construir para producción
npm run build

# 4. Previsualizar la versión de producción
npm run preview
```

## 📱 Instalar como app en celular

### Android (Chrome):
1. Abre la URL de la app en Chrome
2. Aparecerá un banner dorado abajo que dice **"Instalar como aplicación"**
3. Toca **"Instalar"**
4. La app aparece en tu pantalla de inicio como cualquier app

### iPhone (Safari):
1. Abre la URL en Safari
2. Toca el botón de **compartir** (cuadro con flecha ↑)
3. Selecciona **"Agregar a pantalla de inicio"**
4. Toca **"Agregar"**

## 🚀 Desplegar gratis

### Opción 1: Vercel (recomendado)
1. Sube el proyecto a GitHub
2. Ve a [vercel.com](https://vercel.com) y conecta tu cuenta de GitHub
3. Importa el repositorio
4. Vercel detecta Vite automáticamente → despliega
5. Te da una URL como `tu-proyecto.vercel.app`

### Opción 2: Netlify
1. Ejecuta `npm run build`
2. Ve a [netlify.com](https://netlify.com)
3. Arrastra la carpeta `dist/` al panel de Netlify
4. Listo, te da una URL pública

### Opción 3: GitHub Pages
1. Agrega `base: '/nombre-repo/'` en `vite.config.js`
2. Ejecuta `npm run build`
3. Sube la carpeta `dist/` a la rama `gh-pages`

## 📁 Estructura del proyecto

```
├── index.html          ← HTML con PWA meta tags + splash screen
├── main.jsx            ← Entry point de React
├── App.jsx             ← Toda la lógica de la aplicación
├── vite.config.js      ← Configuración de Vite
├── package.json        ← Dependencias
├── public/
│   ├── manifest.json   ← Configuración de la PWA
│   ├── sw.js           ← Service Worker (funciona offline)
│   ├── icon-192.svg    ← Ícono de la app
│   ├── icon-512.svg    ← Ícono grande
│   └── icon-maskable.svg ← Ícono adaptable (Android)
└── README.md
```

## 🔧 Características PWA

- ✅ Instalable en Android e iOS
- ✅ Funciona sin internet (offline)
- ✅ Splash screen mientras carga
- ✅ Banner de instalación automático
- ✅ Íconos SVG escalables
- ✅ Datos guardados en localStorage del dispositivo
