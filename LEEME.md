# Mis Horas — APK para Android

App para marcar entrada y salida de uno o más trabajos, registrar ausencias (justificadas o no) y calcular las horas a favor o a recuperar con cortes cada media hora. La pantalla principal es un calendario con los feriados nacionales (consultados a ArgentinaDatos) y el 6 de julio de la Ciudad de Córdoba.

## Opción A: compilar gratis con GitHub (sin instalar nada)

1. Creá una cuenta en github.com (si no tenés) y un repositorio nuevo, por ejemplo `mis-horas`.
2. En el repositorio: **Add file → Upload files**, arrastrá **todo el contenido** de esta carpeta (incluida la carpeta `.github`) y tocá **Commit changes**.
   - Si la carpeta `.github` no se sube por estar oculta, creá a mano el archivo `.github/workflows/build.yml` con **Add file → Create new file** y pegá su contenido.
3. Entrá a la pestaña **Actions**: el build arranca solo y tarda unos 3–5 minutos.
4. Cuando termine, en **Releases** (columna derecha de la página del repo) vas a ver **MisHoras.apk**. Abrí esa página desde el celular y descargalo.
5. Al abrir el APK, Android te va a pedir permitir "instalar apps de origen desconocido" para el navegador. Aceptá e instalá.

## Opción B: Android Studio

Abrí esta carpeta con Android Studio y usá **Build → Build APK(s)**.

## Notas

- La app está firmada siempre con la misma clave (`app/mishoras.keystore`), así que las versiones nuevas se instalan encima sin perder los datos.
- Los datos quedan guardados solo en el teléfono. Usá **Resumen → Copia de seguridad**; el archivo se guarda en Descargas/MisHoras.
- Para cambiar la app, editá `app/src/main/assets/index.html` y volvé a subirlo: GitHub compila una versión nueva sola.
