# 🏛️ Mi Municipio Seguro - MVP

Sistema completo de reportes de incidentes ciudadanos con mapas interactivos y notificaciones en tiempo real.

## 📋 Descripción

**Mi Municipio Seguro** es una aplicación web que permite a los ciudadanos reportar incidentes de seguridad en tiempo real y visualizarlos en un mapa interactivo. Las autoridades pueden gestionar estos reportes desde un panel de administración.

### ✨ Características Principales

- 🗺️ **Mapas Interactivos**: Visualiza incidentes en OpenStreetMap con Leaflet
- 📱 **Reportes Rápidos**: Formulario intuitivo con geolocalización automática
- 🔔 **Tiempo Real**: Notificaciones instantáneas con Socket.IO
- 👑 **Panel Admin**: Gestión completa de incidentes por autoridades
- 🔐 **Seguridad**: Autenticación JWT con roles (ciudadano/admin)
- 📊 **Dashboard**: Estadísticas y filtros para administradores
- 🎨 **Responsive**: Funciona perfectamente en móvil, tablet y desktop

## 🛠️ Stack Tecnológico

### Backend
- Node.js + Express
- MongoDB + Mongoose
- Socket.IO (WebSockets)
- JWT + bcrypt
- CORS, dotenv

### Frontend
- React 18
- Vite
- React Router v6
- Leaflet + react-leaflet (OpenStreetMap)
- Socket.IO Client
- Axios
- React Toastify

## 📁 Estructura del Proyecto

```
chia/
├── backend/                 # API Node.js + Express
│   ├── models/             # Modelos de MongoDB (User, Incident)
│   ├── routes/             # Rutas de la API (auth, incidents)
│   ├── middleware/         # Middleware de autenticación
│   ├── server.js           # Servidor principal
│   ├── package.json
│   ├── .env.example
│   └── README.md
│
├── frontend/               # App React + Vite
│   ├── src/
│   │   ├── components/    # Componentes reutilizables
│   │   ├── pages/         # Vistas principales
│   │   ├── context/       # Context API (Auth)
│   │   ├── utils/         # API client y Socket.IO
│   │   ├── App.jsx        # Componente raíz
│   │   └── main.jsx       # Entry point
│   ├── package.json
│   ├── vite.config.js
│   ├── .env.example
│   └── README.md
│
├── README.md              # Este archivo
└── GUIA_RAPIDA.md         # Guía de instalación rápida
```

## 🚀 Instalación Rápida

### Requisitos Previos
- Node.js v18 o superior
- MongoDB (local o Atlas)
- Git

### 1. Clonar o ubicarse en el proyecto
```powershell
cd C:\Users\TECNOPHONE\Desktop\chia
```

### 2. Configurar Backend

```powershell
# Ir a la carpeta backend
cd backend

# Instalar dependencias
npm install

# Configurar variables de entorno
copy .env.example .env
# Editar .env con tus configuraciones

# Iniciar servidor
npm run dev
```

El backend estará en: `http://localhost:4000`

### 3. Configurar Frontend (en otra terminal)

```powershell
# Ir a la carpeta frontend
cd frontend

# Instalar dependencias
npm install

# Configurar variables de entorno
copy .env.example .env
# (Opcional) Editar .env si cambias URLs

# Iniciar aplicación
npm run dev
```

La app estará en: `http://localhost:5173`

## 📖 Guía de Uso

### Para Ciudadanos

1. **Registrarse**
   - Abrir `http://localhost:5173`
   - Hacer clic en "Regístrate aquí"
   - Completar nombre, correo y contraseña

2. **Reportar un Incidente**
   - Hacer clic en el botón "📝 Reportar"
   - Seleccionar tipo de incidente
   - Describir lo sucedido
   - Hacer clic en "Obtener mi ubicación"
   - Enviar el reporte

3. **Ver Incidentes**
   - Los incidentes aparecen como marcadores en el mapa
   - Hacer clic en un marcador para ver detalles
   - Los nuevos incidentes aparecen automáticamente

### Para Administradores

1. **Acceder al Panel**
   - Iniciar sesión con cuenta admin
   - Hacer clic en "📊 Panel Admin"

2. **Gestionar Incidentes**
   - Ver estadísticas generales
   - Filtrar por estado (pendiente, en proceso, cerrado)
   - Cambiar estado de incidentes
   - Eliminar incidentes si es necesario

## 🎯 Funcionalidades del MVP

### ✅ Implementado

- [x] Registro y login de usuarios
- [x] Roles (ciudadano/admin)
- [x] Creación de reportes con geolocalización
- [x] Mapa interactivo con OpenStreetMap
- [x] Marcadores personalizados por tipo
- [x] Notificaciones en tiempo real (Socket.IO)
- [x] Panel de administración
- [x] Cambio de estados de incidentes
- [x] Filtros y estadísticas
- [x] Diseño responsive

### 📝 Para Futuras Versiones

- [ ] Web Push notifications (fuera de la app)
- [ ] Modo offline con service workers
- [ ] Mapas de calor
- [ ] Exportar reportes (PDF/Excel)
- [ ] Multi-municipio / multitenant
- [ ] Sistema de comentarios
- [ ] Fotos de incidentes
- [ ] Analytics y reportes avanzados

## 🔒 Seguridad

- Contraseñas hasheadas con bcrypt (10 rounds)
- Autenticación JWT con tokens de 7 días
- Middleware de protección en todas las rutas
- Validación de roles para acciones de admin
- CORS configurado para prevenir accesos no autorizados

## 🧪 Testing

### Crear un Usuario Admin Manualmente

Puedes crear un admin desde MongoDB o modificar un usuario existente:

```javascript
// En MongoDB Compass o mongosh
db.users.updateOne(
  { email: "admin@ejemplo.com" },
  { $set: { role: "admin" } }
)
```

### Datos de Prueba

**Usuario ciudadano:**
- Crear desde el registro normal

**Usuario admin:**
- Crear ciudadano y cambiar role en la BD a "admin"

## 🐛 Troubleshooting

### MongoDB no conecta
```powershell
# Windows: Iniciar servicio MongoDB
net start MongoDB

# O usar MongoDB Atlas (cloud) editando MONGODB_URI en .env
```

### Puerto 4000 o 5173 ocupado
```powershell
# Cambiar PORT en backend/.env
PORT=4001

# Vite usa 5173 por defecto, cambia en vite.config.js si es necesario
```

### Socket.IO no conecta
- Verifica que el backend esté corriendo
- Revisa las URLs en frontend/.env
- Abre la consola del navegador para ver errores

### Geolocalización no funciona
- Permite permisos de ubicación en el navegador
- Funciona en localhost, pero requiere HTTPS en producción

## 📊 API Endpoints

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| POST | `/api/auth/register` | Registrar usuario | No |
| POST | `/api/auth/login` | Iniciar sesión | No |
| GET | `/api/incidents` | Listar incidentes | Sí |
| GET | `/api/incidents/:id` | Ver un incidente | Sí |
| POST | `/api/incidents` | Crear incidente | Sí |
| PATCH | `/api/incidents/:id` | Actualizar estado | Admin |
| DELETE | `/api/incidents/:id` | Eliminar incidente | Admin |

## 🔌 Eventos Socket.IO

| Evento | Descripción | Payload |
|--------|-------------|---------|
| `incident:new` | Nuevo incidente creado | `{ incident }` |
| `incident:updated` | Incidente actualizado | `{ incident }` |
| `incident:deleted` | Incidente eliminado | `{ id }` |

## 📱 Capturas de Pantalla

### Vista del Mapa
- Mapa interactivo con incidentes
- Botón flotante para reportar
- Contador de incidentes activos

### Panel de Admin
- Dashboard con estadísticas
- Lista de incidentes con filtros
- Gestión de estados

## 🌐 Deploy

### Backend (Railway, Render, Heroku)
1. Crear cuenta en la plataforma
2. Conectar repositorio Git
3. Configurar variables de entorno
4. Deploy automático

### Frontend (Vercel, Netlify)
1. Conectar repositorio
2. Configurar build command: `npm run build`
3. Output directory: `dist`
4. Configurar variables de entorno (VITE_API_URL, VITE_SOCKET_URL)

### MongoDB (Atlas)
1. Crear cluster gratuito en MongoDB Atlas
2. Obtener connection string
3. Actualizar MONGODB_URI en backend

## 📚 Documentación Adicional

- [Backend README](./backend/README.md) - Documentación detallada del API
- [Frontend README](./frontend/README.md) - Documentación de la aplicación React
- [GUIA_RAPIDA.md](./GUIA_RAPIDA.md) - Tutorial paso a paso

## 👥 Contribuir

Este es un MVP educativo. Puedes:
- Reportar bugs
- Sugerir mejoras
- Hacer fork para tus propios proyectos
- Adaptar para tu municipio

## 📄 Licencia

ISC - Libre para uso educativo y personal

## 🙏 Créditos

- **Mapas**: OpenStreetMap
- **Íconos**: Emojis nativos
- **Inspiración**: Necesidad de seguridad ciudadana

---

**¡MVP completo y funcional! 🎉**

¿Dudas o problemas? Revisa los README individuales de backend y frontend para más detalles.
#   A p p - M i - C h i a - S e g u r a  
 #   A p p - M i - C h i a - S e g u r a  
 