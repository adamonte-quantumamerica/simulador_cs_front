# Simulador CS - Frontend
Frontend React para la plataforma de simulación de inversiones en energía solar comunitaria.
# Vercel cambios
Mod 1 imagenes
## 🚀 Tecnologías

29/08/25

- **React 18**: Biblioteca de UI
- **Tailwind CSS**: Framework de estilos
- **React Router**: Navegación SPA
- **React Query**: Estado del servidor
- **Framer Motion**: Animaciones
- **Chart.js**: Gráficos
- **Axios**: Cliente HTTP

## 📁 Estructura del Proyecto

```
simulador_cs_front/
├── public/               # Archivos estáticos
│   ├── images/          # Imágenes del proyecto
│   └── index.html      # Template HTML
├── src/
│   ├── components/     # Componentes reutilizables
│   │   ├── Layout/    # Componentes de layout
│   │   └── UI/        # Componentes de UI
│   ├── context/       # Context API
│   ├── pages/         # Páginas principales
│   ├── services/      # APIs y utilidades
│   └── index.js       # Punto de entrada
├── package.json       # Dependencias
├── vercel.json       # Configuración de Vercel
└── tailwind.config.js # Configuración de Tailwind
```

## 🔧 Instalación Local

1. **Instalar dependencias**:
```bash
npm install
```

2. **Configurar variables de entorno** (crear `.env.local`):
```
REACT_APP_API_URL=http://localhost:8000/api/v1
REACT_APP_ENV=development
```

3. **Ejecutar en desarrollo**:
```bash
npm start
```

La aplicación estará disponible en `http://localhost:3000`

## 🌐 Deploy en Vercel

### Prerrequisitos
- Cuenta en [Vercel](https://vercel.com)
- Backend desplegado con URL de API

### Variables de Entorno en Vercel
Configurar en el dashboard de Vercel:

```
REACT_APP_API_URL=https://tu-backend.vercel.app/api/v1
REACT_APP_ENV=production
```

### Pasos para Deploy

1. **Conectar repositorio a Vercel**:
   - Fork este repositorio
   - Conecta tu cuenta de GitHub a Vercel
   - Importa el repositorio en Vercel

2. **Configurar variables de entorno**:
   - Ve a tu proyecto en Vercel
   - Settings → Environment Variables
   - Agrega `REACT_APP_API_URL` con la URL de tu backend

3. **Deploy automático**:
   - Cada push a `main` desplegará automáticamente
   - Build command: `npm run build`
   - Output directory: `build`

## 📱 Características

### Páginas Principales
- **Home**: Landing page con información general
- **Proyectos**: Catálogo de proyectos solares
- **Simulador**: Herramienta de simulación de inversiones
- **Contacto**: Formulario de contacto

### Componentes Clave
- **Navbar**: Navegación responsive
- **Footer**: Enlaces y información de contacto
- **Simulador**: Motor de cálculo interactivo
- **Cards de Proyecto**: Vista previa de proyectos

### Funcionalidades
- Diseño responsive (mobile-first)
- Animaciones suaves con Framer Motion
- Formularios validados con React Hook Form
- Notificaciones con React Hot Toast
- Gráficos interactivos con Chart.js

## 🎨 Diseño

### Paleta de Colores
- **Primario**: Verde (#10B981) - Energía renovable
- **Secundario**: Amarillo (#F59E0B) - Solar
- **Acento**: Azul (#3B82F6) - Confianza

### Tipografía
- Font family: Inter, system fonts
- Responsive typography con Tailwind

### Layout
- Mobile-first design
- Grid y Flexbox layouts
- Componentes modulares

## 🔌 Integración con API

### Configuración
```javascript
// src/services/api.js
const API_BASE_URL = process.env.REACT_APP_API_URL;
```

### Endpoints Utilizados
- `GET /projects/` - Obtener proyectos
- `POST /simulations/create/` - Crear simulación
- `POST /contact/` - Enviar contacto

### Estado Global
- Context API para estado de aplicación
- React Query para cache de datos del servidor

## 📊 Performance

### Optimizaciones Implementadas
- Code splitting con React.lazy
- Imágenes optimizadas
- Bundle minificado en producción
- Lazy loading de rutas

### Métricas Web Vitals
- LCP (Largest Contentful Paint) optimizado
- FID (First Input Delay) < 100ms
- CLS (Cumulative Layout Shift) < 0.1

## 🧪 Testing

```bash
# Ejecutar tests
npm test

# Coverage
npm run test -- --coverage
```

## 🔧 Scripts Disponibles

```bash
# Desarrollo
npm start

# Build para producción
npm run build

# Tests
npm test

# Análisis de bundle
npm run build && npx serve -s build
```

## 📝 Desarrollo

### Estructura de Componentes
```javascript
// Ejemplo de componente
import React from 'react';
import { motion } from 'framer-motion';

const MyComponent = ({ children, ...props }) => {
  return (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      {...props}
    >
      {children}
    </motion.div>
  );
};

export default MyComponent;
```

### Manejo de Estado
```javascript
// Context API
const AppContext = createContext();

// React Query
const { data, isLoading, error } = useQuery(
  'projects',
  fetchProjects,
  { staleTime: 5 * 60 * 1000 }
);
```

### Rutas
```javascript
// React Router setup
<Routes>
  <Route path="/" element={<HomePage />} />
  <Route path="/projects" element={<ProjectsPage />} />
  <Route path="/simulator" element={<SimulatorPage />} />
</Routes>
```

## 🚀 Deploy Manual

Si prefieres deploy manual:

```bash
# Build
npm run build

# Deploy en Vercel CLI
npx vercel --prod
```

## 📞 Soporte

Para reportar problemas o solicitar funcionalidades:
- Crear issue en GitHub
- Contacto: [tu-email@domain.com]

## 📄 Licencia

Este proyecto está bajo la Licencia MIT.
