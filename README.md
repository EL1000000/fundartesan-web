# Fundartesan Internacional - Plataforma Web

Plataforma web dinámica para Fundartesan Internacional que facilita el intercambio cultural y comercial global, conectando artesanos, comerciantes y emprendedores mediante un sistema de intermediación profesional.

## Características Principales

- **Sistema de Eventos**: Calendario interactivo con 18+ ferias comerciales asiáticas auténticas
- **Gamificación Completa**: Sistema de puntos, niveles, logros y clasificaciones
- **IA Conversacional**: Agente inteligente para captura de leads y atención al cliente
- **Integración Google Sheets**: Almacenamiento automático de registros y contactos
- **Sistema de Intermediación**: Conexión entre empresas a través de Fundartesan
- **Emails Automáticos**: Confirmaciones vía SendGrid

## Tecnologías

- **Frontend**: React 18 + TypeScript + Tailwind CSS
- **Backend**: Node.js + Express + PostgreSQL 
- **Base de Datos**: Neon Database (PostgreSQL serverless)
- **Autenticación**: Sesiones con PostgreSQL
- **ORM**: Drizzle ORM
- **Build**: Vite + ESBuild

## Configuración de Producción

### Variables de Entorno Requeridas

```bash
DATABASE_URL=postgresql://...
OPENAI_API_KEY=sk-...
GOOGLE_SHEETS_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----...
GOOGLE_SHEETS_CLIENT_EMAIL=...@...iam.gserviceaccount.com
GOOGLE_SHEETS_SPREADSHEET_ID=1ABC...
SENDGRID_API_KEY=SG... (opcional)
NODE_ENV=production
PORT=80
```

### Instalación y Despliegue

```bash
# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales

# Desarrollo
npm run dev

# Producción
npm run build
npm start
```

### Estructura del Proyecto

```
├── client/          # Frontend React
│   ├── src/
│   │   ├── components/  # Componentes UI
│   │   ├── pages/       # Páginas principales
│   │   └── lib/         # Utilidades y configuración
├── server/          # Backend Express
│   ├── services/    # Servicios (AI, Email, Sheets)
│   └── routes.ts    # API endpoints
├── shared/          # Esquemas y tipos compartidos
└── migrations/      # Migraciones de base de datos
```

## Funcionalidades

### Sistema de Gamificación
- Puntos por acciones (formularios, registros, chat)
- Sistema de niveles (1-50+)
- Insignias y logros desbloqueables
- Tabla de clasificación
- Historial de actividades

### Gestión de Eventos
- Calendario interactivo FullCalendar
- Registro en eventos con confirmación
- Administración desde panel admin
- Integración con Google Sheets

### IA y Automatización
- Chatbot inteligente con OpenAI GPT-4o
- Captura automática de leads
- Emails de confirmación automáticos
- Análisis de conversaciones

## Contacto

**Fundartesan Internacional**
- WhatsApp: +54 9 11 6855-8005
- Teléfono: +54 11 5623-4183
- Email: fundartesaninternacionalok@gmail.com

## Licencia

© 2025 Fundartesan Internacional. Todos los derechos reservados.