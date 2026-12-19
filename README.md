# SONORA — Your Music. Your World.

Reproductor de música local para Android (sin conexión). Kotlin · Jetpack Compose · Material 3 · Media3 · Room · DataStore.

- Package: `com.sonora.music` · minSdk 26 · targetSdk/compileSdk 35 · Java 17 · versión 1.0.0

## Compilar el APK con GitHub Actions

1. Sube este proyecto a tu repositorio (rama `main`).
2. En la pestaña **Actions** se ejecuta *Build SONORA APK*. Al terminar, descarga el APK en **Artifacts**.
3. Para publicar una versión: `git tag v1.0.0 && git push origin v1.0.0`. El APK se adjunta al **Release**.

> GitHub añade siempre a cada release dos archivos automáticos: *Source code (zip)* y *Source code (tar.gz)*. No se pueden quitar; tu APK aparece junto a ellos.

### Firma (opcional)
Sin configuración, el APK se firma con la clave de debug (instalable, pero no apto para Play Store).
Para firmar con tu propia clave crea estos *secrets* en el repositorio:
`KEYSTORE_BASE64` (el .jks en base64), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

## Estructura

```
app/src/main/java/com/sonora/music/
  data/        MediaStoreScanner, MusicRepository, SettingsStore (DataStore), AppContainer
  data/database/  Room: overrides, favoritos, playlists, estadísticas, historial
  data/model/  Song, Album, Artist, Genre, PlaylistWithSongs
  player/      PlayerController (MediaController), EqualizerSupport
  services/    PlaybackService (MediaSession + ExoPlayer + Equalizer/BassBoost)
  ui/          SonoraRoot (navegación, permisos), theme/, components/, screens/, viewmodels/
```

## Notas
- Las ediciones de nombre, artista, álbum y portada se guardan en Room; los archivos originales no se modifican.
- Las portadas elegidas se copian al almacenamiento interno de la app.
- El ecualizador usa `android.media.audiofx.Equalizer` y `BassBoost` sobre la sesión de audio de ExoPlayer.
