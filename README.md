# Mi IPTV

Aplicación Android para **televisión en vivo**. No incluye catálogo de películas ni series.

## Incluye
- Diseño horizontal oscuro azul, inspirado en un decodificador de TV.
- Reproductor integrado con AndroidX Media3 / ExoPlayer.
- Carga de listas M3U por URL o archivo local.
- Carrusel horizontal de canales debajo del reproductor.
- Categorías tomadas de `group-title` y logos desde `tvg-logo`.
- Filtro básico para excluir categorías y archivos típicos de películas/series.
- Acciones seleccionables con control remoto Android TV.

## Compilar
1. Abre la carpeta `MiIPTV` en Android Studio.
2. Instala Android SDK 35 si Android Studio lo solicita.
3. Espera la sincronización de Gradle.
4. Selecciona **Build > Build APK(s)**.

El APK de depuración se genera en `app/build/outputs/apk/debug/app-debug.apk`.

También se incluye un flujo de GitHub Actions que compila el APK al subir cambios a `main`/`master` o al ejecutarlo manualmente.

**Nota:** el filtro VOD es heurístico; las listas M3U usan formatos muy distintos. Una entrada etiquetada incorrectamente podría requerir ajuste. La reproducción depende de que la fuente esté activa y permita el acceso desde la app. Usa únicamente listas y emisiones para las que tengas autorización.
