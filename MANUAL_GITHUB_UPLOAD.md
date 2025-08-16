# Método Manual para Subir a GitHub

Si Git no funciona en Replit, usa este método manual:

## Paso 1: Descargar código desde Replit
1. En Replit, ve al menú de 3 puntos (...)
2. Selecciona "Download as zip"
3. Guarda el archivo en tu computadora
4. Descomprime el archivo

## Paso 2: Subir manualmente a GitHub
1. Ve a tu repositorio: https://github.com/EL1000000/fundartesan-web
2. Haz clic en "uploading an existing file" 
3. Arrastra todos los archivos descomprimidos
4. En el mensaje de commit escribe: "Initial upload - Fundartesan website"
5. Haz clic en "Commit changes"

## Paso 3: Continuar con Vercel
Una vez que los archivos estén en GitHub:
1. Ve a https://vercel.com
2. Conecta con GitHub
3. Importa el repositorio "fundartesan-web"
4. Configura las variables de entorno
5. Deploy automático

## Variables de entorno para Vercel:
```
DATABASE_URL=postgresql://...
OPENAI_API_KEY=sk-...
GOOGLE_SHEETS_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----...
GOOGLE_SHEETS_CLIENT_EMAIL=google-sheets-api@proyecto-web-464021.iam.gserviceaccount.com
GOOGLE_SHEETS_SPREADSHEET_ID=1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms
NODE_ENV=production
```

Este método es 100% confiable y no depende de Git en Replit.