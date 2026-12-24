![Mi Música · Flutter y Android](portada.svg)

# Mi Música para Android

Un reproductor que empieza por las canciones del teléfono. La biblioteca permite filtrar pistas, crear listas y retomar la última canción sin que suene automáticamente al abrir la aplicación.

**Versión 3.1.0+4** · Flutter · Dart · Kotlin · MediaStore

## Cómo se conectan las piezas

- [Android](android_custom/MainActivity.kt) gestiona los permisos y consulta el catálogo del dispositivo a través de MediaStore.
- [Flutter](lib/main.dart) recibe la biblioteca mediante un canal de plataforma, presenta los controles y guarda el progreso de escucha.
- [GitHub Actions](.github/workflows/android-apk.yml) genera la estructura Android, aplica la configuración nativa y compila el APK.

## Compilar

1. Abre **Actions → Compilar APK Android** y selecciona **Run workflow**.
2. Descarga el artefacto cuando termine la compilación.
3. Instala el APK de prueba y concede acceso a la música para consultar la biblioteca.

El catálogo opcional de Jamendo requiere configurar el identificador JAMENDO_CLIENT_ID en GitHub Actions. La aplicación comprueba si cada pista permite la descarga. Consulta la licencia antes de reutilizarla.

## Comprobaciones pendientes

La continuidad de la reproducción con la pantalla apagada depende del servicio multimedia y del ahorro de batería del dispositivo. El [historial técnico](HISTORIAL.md) recoge las correcciones, las notas de firma y las pruebas pendientes.

[Ver más proyectos de Asterquil](https://github.com/Asterquil)
