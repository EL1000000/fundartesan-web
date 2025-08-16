# Guía de Despliegue - Fundartesan Internacional

## Opciones de Hosting Recomendadas

### 1. Replit Deployments (Más Simple)
**Costo**: $7 USD/mes
**Ventajas**: 
- Configuración automática
- SSL incluido
- Escalamiento automático
- Mantenimiento mínimo

**Pasos**:
1. En Replit, ve a la pestaña "Deployments"
2. Configura las variables de entorno
3. Agrega tu dominio personalizado
4. Activa SSL automático

### 2. Vercel (Recomendado para React)
**Costo**: Gratis hasta 100GB bandwidth
**Ventajas**:
- Optimizado para React/Next.js
- CDN global
- SSL automático
- CI/CD integrado

**Pasos**:
1. Conecta tu repositorio GitHub
2. Configura variables de entorno
3. Despliega automáticamente

### 3. Railway
**Costo**: $5 USD/mes
**Ventajas**:
- Base de datos PostgreSQL incluida
- Fácil escalamiento
- Métricas en tiempo real

### 4. Render
**Costo**: $7 USD/mes
**Ventajas**:
- PostgreSQL gratuita hasta 1GB
- SSL automático
- Escalamiento automático

## Configuración del Dominio NIC Argentina

### Paso 1: Configuración DNS
En tu panel de NIC Argentina:

```
Tipo: CNAME
Nombre: www
Destino: tu-app.vercel.app (o tu hosting elegido)

Tipo: A
Nombre: @
IP: (depende del hosting)
```

### Paso 2: Verificación SSL
- La mayoría de hosting modernos incluyen SSL automático
- Verifica que https:// funcione correctamente

## Variables de Entorno para Producción

```bash
# Base de datos
DATABASE_URL=postgresql://user:password@host:port/database

# OpenAI (requerido)
OPENAI_API_KEY=sk-...

# Google Sheets (requerido)
GOOGLE_SHEETS_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----..."
GOOGLE_SHEETS_CLIENT_EMAIL=google-sheets-api@proyecto-web-464021.iam.gserviceaccount.com
GOOGLE_SHEETS_SPREADSHEET_ID=1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms

# SendGrid (opcional)
SENDGRID_API_KEY=SG...

# Configuración
NODE_ENV=production
PORT=80
```

## Checklist Pre-Despliegue

- [ ] Variables de entorno configuradas
- [ ] Base de datos PostgreSQL funcionando
- [ ] Credenciales Google Sheets válidas
- [ ] API Key OpenAI configurada
- [ ] Dominio configurado en DNS
- [ ] SSL habilitado
- [ ] Pruebas de formularios funcionando
- [ ] Sistema de gamificación operativo

## Monitoreo Post-Despliegue

### Métricas Importantes
- Tiempo de respuesta de la API
- Uso de base de datos
- Errores en logs
- Conversiones de formularios

### Logs a Revistar
- Errores de Google Sheets
- Fallos en OpenAI API
- Problemas de autenticación
- Errores de gamificación

## Costos Estimados Mensuales

| Servicio | Costo Base | Costo Total |
|----------|------------|-------------|
| Hosting (Vercel/Railway) | $0-7 | $0-7 |
| Dominio (renovación anual) | ~$10/año | ~$1 |
| Base de datos | $0-5 | $0-5 |
| **Total estimado** | | **$1-13/mes** |

## Backup y Seguridad

### Backup Automático
- Base de datos: backup diario automático
- Google Sheets: mantiene historial automáticamente
- Código: respaldado en GitHub

### Seguridad
- HTTPS obligatorio
- Variables de entorno encriptadas
- Sesiones seguras con PostgreSQL
- Validación de datos con Zod

## Soporte y Mantenimiento

### Actualizaciones
- Dependencias: revisar mensualmente
- Node.js: actualizar según hosting
- Base de datos: mantenimiento automático

### Monitoreo
- Uptime: 99.9% esperado
- Alertas automáticas por email
- Dashboard de métricas incluido