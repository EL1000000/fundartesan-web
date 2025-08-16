# Fundartesan Internacional - Cultural Foundation Platform

## Overview

This is a full-stack web application for Fundartesan Internacional, an Argentine cultural foundation with 30 years of experience promoting culture and economic freedom. The platform serves as a digital presence for the foundation, showcasing events, exhibitions, and facilitating contact with the organization.

## System Architecture

### Frontend Architecture
- **Framework**: React 18+ with TypeScript
- **Styling**: Tailwind CSS with shadcn/ui component library
- **State Management**: TanStack Query (React Query) for server state
- **Routing**: Wouter (lightweight routing library)
- **Forms**: React Hook Form with Zod validation
- **Build Tool**: Vite for development and building

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Database**: PostgreSQL with Drizzle ORM
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Session Management**: PostgreSQL session store
- **Development**: In-memory storage fallback for development

### Project Structure
- `client/` - React frontend application
- `server/` - Express.js backend API
- `shared/` - Shared TypeScript schemas and types
- `migrations/` - Database migration files

## Key Components

### Authentication System
- Simple email/password authentication
- Role-based access control (admin/user roles)
- Session persistence using localStorage
- Protected admin routes and functionality

### Data Models
1. **Users**: Admin and regular user accounts
2. **Events**: Cultural events with dates, locations, and status
3. **Exhibitions**: Art exhibitions with categories and images
4. **Contacts**: Contact form submissions with newsletter opt-in

### UI Components
- Modern, responsive design using shadcn/ui
- Custom Fundartesan branding with blue and orange color scheme
- Mobile-first responsive layout
- Interactive components for events, exhibitions, and contact forms

### Admin Panel
- Event management (create, edit, delete)
- Exhibition management
- Contact form submissions viewing
- Dashboard with statistics

## Data Flow

1. **Client Requests**: React components make API calls using TanStack Query
2. **API Layer**: Express.js routes handle requests and validate data
3. **Database Layer**: Drizzle ORM manages PostgreSQL interactions
4. **Response Handling**: JSON responses with proper error handling
5. **State Updates**: React Query automatically updates component state

## External Dependencies

### Core Libraries
- React ecosystem (React, React DOM, React Hook Form)
- Radix UI primitives for accessible components
- TanStack Query for server state management
- Drizzle ORM for database operations
- Zod for schema validation

### UI/UX
- Tailwind CSS for styling
- Font Awesome for icons
- Embla Carousel for image galleries
- Custom CSS animations and patterns

### Development Tools
- TypeScript for type safety
- Vite for fast development builds
- ESBuild for production bundling
- PostCSS for CSS processing

## Deployment Strategy

### Development Environment
- Replit-based development with auto-reload
- In-memory storage for quick iteration
- Hot module replacement via Vite
- Environment variables for database configuration

### Production Build
- Static asset generation via Vite
- Server bundling with ESBuild
- PostgreSQL database with connection pooling
- Session persistence with connect-pg-simple

### Hosting Configuration
- Node.js 20+ runtime
- PostgreSQL 16 database
- Auto-scaling deployment target
- Port 5000 for local development, port 80 for production

## Deployment Ready

La aplicación está completamente preparada para despliegue en producción con:
- Sistema de gamificación completo (niveles, badges, leaderboard, actividades)
- Integración Google Sheets funcionando con credenciales configuradas
- Todos los formularios con triggers automáticos
- Widget de gamificación con dashboard completo
- Base de datos PostgreSQL con almacenamiento en memoria para desarrollo

## Changelog

```
Changelog:
- July 9, 2025. Sistema completo de gamificación implementado: niveles, badges, leaderboard, historial de actividades y notificaciones
- July 9, 2025. Widget de gamificación mejorado con vista compacta/expandida y dashboard modal completo
- July 9, 2025. Google Sheets completamente configurado con credenciales JSON válidas
- July 9, 2025. Triggers automáticos de gamificación en todos los formularios y acciones de usuario
- July 9, 2025. Aplicación preparada para despliegue en producción con documentación completa
- June 24, 2025. Converted static HTML website to dynamic React application
- June 24, 2025. Implemented complete event management system with CRUD operations
- June 24, 2025. Added interactive contact forms with validation
- June 24, 2025. Created admin panel with authentication system
- June 24, 2025. Set up exhibition gallery with category filtering
- June 24, 2025. Integrated official Fundartesan Internacional logo
- June 24, 2025. Updated messaging to reflect support for "comerciantes, emprendedores, artesanos y comunidades"
- June 24, 2025. Updated contact information: WhatsApp +54 9 11 6855-8005, Teléfono +54 11 5623-4183, Email fundartesaninternacionalok@gmail.com
- June 24, 2025. Enhanced visual content with contextually appropriate images for commerce, artisans, and international events
- June 24, 2025. Replaced all images to reflect global trade, international business meetings, cultural exchange, and modern technology integration
- June 24, 2025. Updated hero background to show diverse people from different nationalities working together happily at international fair
- June 24, 2025. Added interactive FullCalendar for international trade events and business connections
- June 24, 2025. Implemented "Conectar al Mundo" section for global business matching between traders, manufacturers, and distributors
- June 25, 2025. Integrated Google Sheets API for automatic storage of registrations and business profiles
- June 25, 2025. Configured SendGrid for automated confirmation emails on all form submissions
- June 25, 2025. Added event registration system with confirmation emails and Google Sheets integration
- June 26, 2025. Implemented AI chat agent with OpenAI for lead capture and client acquisition
- June 26, 2025. Created intelligent conversation system that identifies business opportunities
- June 26, 2025. Added automated lead qualification and Google Sheets integration for AI-captured leads
- June 26, 2025. Restructured website from single-page to multi-page navigation system
- June 26, 2025. Created dedicated pages for About, Events, Exhibitions, Connect, and Contact sections
- June 26, 2025. Added responsive navigation with active page highlighting and smooth transitions
- June 26, 2025. Enhanced interactive calendar with advanced features: event details modals, registration system, admin event creation, and comprehensive event management
- June 26, 2025. Implemented comprehensive admin panel with lead management, event registration tracking, and automated email notifications
- June 26, 2025. Added automated email notifications for event registrations using SendGrid service
- June 26, 2025. Created admin-only interface for lead viewing and event management without code editing
- June 26, 2025. Integrated lead capture tracking from AI agent conversations with admin dashboard visibility
- June 27, 2025. Fixed navigation visibility issues by creating HeaderNew component with solid color buttons and updated main page navigation cards
- June 27, 2025. Implemented 5-card navigation system with distinct colors: Nosotros (red), Eventos (green), Exposiciones (purple), Conectar (teal), Contacto (orange)
- June 27, 2025. Updated "Conectar al Mundo" section to implement Fundartesan as intermediary service instead of direct contact between companies
- June 27, 2025. Added consistent colored hero headers to all pages matching navigation button colors for visual consistency
- July 9, 2025. Expanded calendar with authentic Asian trade fairs: Canton Fair (3 phases), Yiwu Fair, Bauma China, CIIE, plus major events from Japan, South Korea, Thailand, Singapore, and Indonesia
- July 9, 2025. Added 18 real trade fair events with accurate dates, locations, and descriptions from official sources
- July 9, 2025. Enhanced calendar diversity with electronics, textiles, food, pharmaceutical, beauty, and travel industry events across Asia
- June 23, 2025. Initial setup
```

## User Preferences

```
Preferred communication style: Simple, everyday language.
```