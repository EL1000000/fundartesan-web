# Guía Paso a Paso: Despliegue en Vercel

## Paso 1: Preparar el Repositorio

### 1.1 Crear cuenta en GitHub (si no tienes)
- Ve a https://github.com
- Regístrate con tu email

### 1.2 Crear repositorio
- Haz clic en "New repository"
- Nombre: `fundartesan-web`
- Marca como "Public"
- Haz clic en "Create repository"

### 1.3 Subir código desde Replit
En tu Replit, ve a Shell y ejecuta:
```bash
git init
git add .
git commit -m "Initial commit - Fundartesan website"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/fundartesan-web.git
git push -u origin main
```

## Paso 2: Configurar Vercel

### 2.1 Crear cuenta en Vercel
- Ve a https://vercel.com
- Haz clic en "Sign Up"
- Conecta con tu cuenta de GitHub

### 2.2 Importar proyecto
- En Vercel dashboard, haz clic en "New Project"
- Selecciona tu repositorio `fundartesan-web`
- Haz clic en "Import"

### 2.3 Configurar variables de entorno
En la configuración del proyecto, agrega estas variables:

```
DATABASE_URL=postgresql://...tu-conexion-postgresql...
OPENAI_API_KEY=sk-...tu-api-key...
GOOGLE_SHEETS_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----...
GOOGLE_SHEETS_CLIENT_EMAIL=google-sheets-api@proyecto-web-464021.iam.gserviceaccount.com
GOOGLE_SHEETS_SPREADSHEET_ID=1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms
NODE_ENV=production
```

### 2.4 Configurar build settings
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

## Paso 3: Configurar Dominio

### 3.1 En Vercel
- Ve a tu proyecto → Settings → Domains
- Haz clic en "Add"
- Ingresa tu dominio: `tudominio.com.ar`

### 3.2 En NIC Argentina
Configura estos registros DNS:

**Para el dominio principal:**
```
Tipo: A
Nombre: @
Valor: 76.76.19.61
```

**Para www:**
```
Tipo: CNAME
Nombre: www
Valor: cname.vercel-dns.com
```

**Verificación personalizada (si es necesaria):**
```
Tipo: TXT
Nombre: _vercel
Valor: (te lo dará Vercel)
```

## Paso 4: Base de Datos PostgreSQL

### Opción A: Neon Database (Recomendado)
1. Ve a https://neon.tech
2. Crea una cuenta gratuita
3. Crea una nueva base de datos
4. Copia la connection string
5. Agrégala en Vercel como `DATABASE_URL`

### Opción B: Supabase
1. Ve a https://supabase.com
2. Crea proyecto gratuito
3. Ve a Settings → Database
4. Copia la connection string
5. Agrégala en Vercel

## Paso 5: Verificar Despliegue

### 5.1 Comprobar funcionamiento
- Visita tu dominio: `https://tudominio.com.ar`
- Prueba el formulario de contacto
- Verifica que funcione la gamificación
- Revisa el chat con IA

### 5.2 Monitorear logs
- En Vercel → Functions → View Function Logs
- Revisa errores si algo no funciona

## Paso 6: SSL y Seguridad

### 6.1 SSL automático
- Vercel habilita HTTPS automáticamente
- Redirige HTTP a HTTPS automáticamente

### 6.2 Verificar seguridad
- Visita https://ssllabs.com/ssltest/
- Ingresa tu dominio para verificar SSL

## Tiempos de Propagación

- **DNS**: 24-48 horas máximo
- **SSL**: 5-15 minutos
- **Deploy**: 2-5 minutos

## Troubleshooting Común

### Error: "Build failed"
- Revisa que todas las variables de entorno estén configuradas
- Verifica que no haya errores de TypeScript

### Error: "Database connection failed"
- Verifica que DATABASE_URL esté correcta
- Asegúrate que la base de datos esté activa

### Error: "Domain not working"
- Verifica configuración DNS en NIC Argentina
- Espera hasta 48 horas para propagación completa

## Costos
- **Vercel**: Gratis hasta 100GB bandwidth/mes
- **Neon Database**: Gratis hasta 512MB
- **Dominio**: Ya lo tienes

¡Total: $0/mes para empezar!