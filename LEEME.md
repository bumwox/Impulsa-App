# Impulsa: app instalable (APK)

**¿Ya creaste el repositorio antes?** No repitas todo: en GitHub entra a la carpeta `www`, aprieta **Add file → Upload files**, sube el `index.html` nuevo de esta carpeta (reemplaza al anterior) y aprieta **Commit changes**. GitHub compila el APK nuevo solo; sigue desde el paso 4.

Esta carpeta tiene todo lo necesario para que GitHub compile el APK de Impulsa. No necesitas instalar nada en tu computador.

## Qué hay adentro

- `www/index.html`: la app completa (estudiante y docente), lista para funcionar sin internet.
- `assets/`: el ícono de la app y la pantalla de carga con el logo.
- `.github/workflows/compilar-apk.yml`: las instrucciones para que GitHub arme el APK.
- `package.json` y `capacitor.config.json`: la configuración de la app (nombre «Impulsa», identificador `cl.udp.impulsa`).

## Pasos para obtener el APK

1. Entra a GitHub y crea un repositorio nuevo, por ejemplo `impulsa-app`. Puede ser privado.
2. En el repositorio vacío, elige **uploading an existing file** y arrastra **todo el contenido** de esta carpeta (no la carpeta misma). Luego aprieta **Commit changes**.
   - Ojo: la carpeta `.github` empieza con punto y en Mac o Windows puede estar oculta. En Mac, en el Finder, aprieta `Cmd + Shift + .` para verla. Si no la ves en GitHub después de subir, sigue el paso 3.
3. Solo si falta `.github`: en el repositorio, ve a **Add file → Create new file**, escribe como nombre `.github/workflows/compilar-apk.yml`, pega el contenido del archivo del mismo nombre que viene en esta carpeta y guarda con **Commit changes**.
4. Ve a la pestaña **Actions**. Verás «Compilar APK de Impulsa» en marcha (tarda entre 5 y 10 minutos). Si GitHub pide habilitar Actions, acepta.
5. Cuando aparezca el check verde, entra a esa ejecución y, abajo en **Artifacts**, descarga **impulsa-apk**. Es un .zip: adentro está `app-debug.apk`.
6. Pasa el APK a tu teléfono Android, ábrelo y acepta «instalar apps de origen desconocido» si el teléfono lo pide.

## Qué incluye la app instalada

- El ícono de Impulsa con Compi.
- El botón atrás del teléfono: vuelve a la pantalla anterior, igual que la flecha de la app. En la primera pantalla, cierra la app.
- Funciona sin conexión a internet.

## Si cambias el diseño

Reemplaza `www/index.html` por la versión nueva y vuelve a subirla al repositorio. GitHub compila un APK nuevo automáticamente.

## Nota

Es un APK de prueba (versión «debug»): sirve para instalar en tu teléfono y presentar, pero no para publicar en Google Play.
