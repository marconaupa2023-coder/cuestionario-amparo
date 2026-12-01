# Cuestionario Amparo: app Android

Proyecto Capacitor listo para generar el APK. El cuestionario está en `www/index.html`.

## Requisitos (una sola vez)
- Node.js 18 o superior: https://nodejs.org
- JDK 17: https://adoptium.net
- Android Studio (incluye el Android SDK): https://developer.android.com/studio

## Generar el APK con Android Studio
1. Abre una terminal dentro de esta carpeta y ejecuta:
   ```
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
2. En Android Studio espera a que termine la sincronización de Gradle.
3. Menú **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Cuando termine, pulsa **locate** en el aviso. El archivo es `app-debug.apk`.
5. Pásalo al celular (cable, Drive o WhatsApp), ábrelo y acepta "instalar apps de orígenes desconocidos".

## Generar el APK solo con la terminal
Después del paso 1 anterior, con `ANDROID_HOME` apuntando a tu Android SDK:
```
cd android
./gradlew assembleDebug        (en Windows: gradlew.bat assembleDebug)
```
El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Cambiar el nombre o el ícono
- Nombre: `appName` en `capacitor.config.json`, antes de `npx cap add android`.
- Ícono: en Android Studio, clic derecho en `res` > New > Image Asset.

## Después de editar www/index.html
```
npx cap sync android
```
y vuelve a compilar.

## Nota
Las tipografías se descargan de Google Fonts si hay internet; sin conexión la app usa las del sistema y funciona igual.

## Sin instalar nada: compilar en línea con GitHub
1. Crea una cuenta gratis en https://github.com y un repositorio nuevo (por ejemplo `cuestionario-amparo`).
2. En el repositorio pulsa **Add file > Upload files** y arrastra TODO el contenido de esta carpeta
   (incluida la carpeta oculta `.github`). Si no la ves en Windows, activa Ver > Elementos ocultos.
3. Pulsa **Commit changes**.
4. Ve a la pestaña **Actions**, abre **Construir APK** y espera unos 5 a 10 minutos hasta que salga la marca verde.
5. Abre esa ejecución y, abajo en **Artifacts**, descarga **cuestionario-amparo-apk**. Dentro del zip está `app-debug.apk`.
