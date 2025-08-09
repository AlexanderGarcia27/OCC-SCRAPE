# 🚀 Guía de Despliegue - Scrapin-OCC

Esta guía te ayudará a desplegar tu aplicación de scraping con el backend en Render y el frontend en Vercel.

## 📁 Estructura del Proyecto

```
Scrapin-OCC/
├── backend/           # Backend para Render
│   ├── package.json
│   ├── server.js
│   ├── scrape.js
│   ├── render.yaml
│   └── README.md
├── frontend/          # Frontend para Vercel
│   ├── index.html
│   ├── vacantes.html
│   ├── img/
│   ├── package.json
│   ├── vercel.json
│   └── README.md
└── DEPLOYMENT_GUIDE.md
```

## 🖥️ Paso 1: Desplegar Backend en Render

### 1.1 Preparar Repositorio
1. Sube la carpeta `backend/` a un repositorio de GitHub
2. Asegúrate de que el archivo `package.json` esté en la raíz del repositorio

### 1.2 Configurar en Render
1. Ve a [render.com](https://render.com) y crea una cuenta
2. Conecta tu cuenta de GitHub
3. Haz clic en "New +" → "Web Service"
4. Selecciona tu repositorio del backend
5. Configura:
   - **Name**: `scrapin-occ-backend`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: `Free` (para pruebas)

### 1.3 Variables de Entorno
En la sección "Environment Variables" agrega:
- `NODE_ENV`: `production`
- `LOCATIONIQ_API_KEY`: `tu-api-key-de-locationiq`

### 1.4 Obtener URL del Backend
Una vez desplegado, Render te dará una URL como:
`https://scrapin-occ-backend-xxxx.onrender.com`

**¡GUARDA ESTA URL!** La necesitarás para el frontend.

## 🌐 Paso 2: Desplegar Frontend en Vercel

### 2.1 Actualizar URLs del Backend
Antes de desplegar, actualiza las URLs en:

**`frontend/index.html` (línea ~52):**
```javascript
const API_BASE_URL = window.location.hostname === 'localhost' 
    ? 'http://localhost:3000/api'
    : 'https://TU-URL-DE-RENDER.onrender.com/api'; // ⬅️ CAMBIAR AQUÍ
```

**`frontend/vacantes.html` (línea ~88):**
```javascript
const API_BASE_URL = window.location.hostname === 'localhost' 
    ? 'http://localhost:3000/api'
    : 'https://TU-URL-DE-RENDER.onrender.com/api'; // ⬅️ CAMBIAR AQUÍ
```

### 2.2 Preparar Repositorio
1. Sube la carpeta `frontend/` a un repositorio de GitHub
2. Asegúrate de incluir todas las imágenes en `img/`

### 2.3 Configurar en Vercel
1. Ve a [vercel.com](https://vercel.com) y crea una cuenta
2. Conecta tu cuenta de GitHub
3. Haz clic en "New Project"
4. Selecciona tu repositorio del frontend
5. Configura:
   - **Framework Preset**: `Other`
   - **Root Directory**: `./` (si subiste solo la carpeta frontend)
   - **Build Command**: dejar vacío
   - **Output Directory**: dejar vacío

### 2.4 Configurar CORS en Backend
Una vez que tengas la URL de Vercel (ej: `https://tu-app.vercel.app`), actualiza el CORS en `backend/server.js`:

```javascript
app.use(cors({
  origin: [
    'http://localhost:3000',
    'https://tu-app.vercel.app',  // ⬅️ CAMBIAR AQUÍ
    /\.vercel\.app$/
  ],
  credentials: true
}));
```

## 🔧 Paso 3: Configuraciones Adicionales

### 3.1 API de LocationIQ
1. Ve a [locationiq.com](https://locationiq.com)
2. Crea una cuenta gratuita
3. Obtén tu API key
4. Configúrala en las variables de entorno de Render

### 3.2 Verificar Funcionamiento
1. Ve a tu URL de Vercel
2. Realiza una búsqueda de prueba
3. Verifica que los resultados se muestren correctamente
4. Prueba la funcionalidad del mapa

## 🐛 Solución de Problemas

### Backend no responde
- Verifica que las variables de entorno estén configuradas
- Revisa los logs en Render
- Asegúrate de que Puppeteer esté funcionando (puede tardar en cargar)

### Frontend no se conecta al Backend
- Verifica que las URLs estén actualizadas correctamente
- Comprueba la configuración de CORS
- Revisa la consola del navegador para errores

### Error de CORS
- Actualiza la configuración de CORS en `backend/server.js`
- Redespliega el backend después de los cambios

### Puppeteer falla
- Render puede tener limitaciones con Puppeteer
- Los servicios gratuitos pueden tener timeout
- Considera usar un plan de pago para mejor rendimiento

## 📝 URLs Finales

Después del despliegue tendrás:
- **Frontend**: `https://tu-app.vercel.app`
- **Backend**: `https://tu-backend.onrender.com`
- **API Health Check**: `https://tu-backend.onrender.com/health`

## 🚨 Notas Importantes

1. **Render Free Tier**: Los servicios gratuitos de Render se "duermen" después de 15 minutos de inactividad
2. **Primera Carga**: El primer scraping puede tardar más mientras Render "despierta" el servicio
3. **Limitaciones**: Puppeteer en servicios gratuitos puede tener timeouts
4. **Monitoreo**: Usa el endpoint `/health` para verificar que el backend esté funcionando

## 🔄 Actualizaciones

Para actualizar:
1. **Backend**: Haz push a tu repositorio, Render se redesplegará automáticamente
2. **Frontend**: Haz push a tu repositorio, Vercel se redesplegará automáticamente

¡Tu aplicación estará lista para usar! 🎉
