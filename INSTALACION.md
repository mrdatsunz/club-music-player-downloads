# Instalar CLUB en Android

CLUB requiere **Android 8 o posterior**. [Descargar la última versión](https://github.com/mrdatsunz/club-music-player-downloads/releases/latest)

## Primera instalación

1. Abre la última versión de CLUB en el móvil.
2. En **Assets**, descarga el archivo `Club-<versión>.apk`.
3. Abre el APK. Si Android lo pide, permite que el navegador o el gestor de archivos instale esta aplicación. Pulsa **Instalar**.

## Actualizar Aurora o CLUB

Abre el APK y pulsa **Actualizar** para conservar listas, favoritos, historial y ajustes. También puedes buscar la nueva versión desde **Ajustes → Descargas y actualizaciones**. [Canal oficial de actualizaciones](https://aurora-music-descargas.versatilebeam.chatgpt.site/)

Si Android avisa de un conflicto con la aplicación instalada, verifica que ambos instaladores proceden de una fuente oficial antes de desinstalar. Puedes guardar una copia desde **Ajustes → Biblioteca y Conexiones → Biblioteca y almacenamiento → Exportar biblioteca**.

## Verificar el APK

GitHub muestra la suma SHA-256 junto al APK de cada versión. Comprueba el archivo con `Get-FileHash .\Club-0.7.52.apk -Algorithm SHA256` en PowerShell o con `shasum -a 256 Club-0.7.52.apk` en macOS o Linux. Ajusta el nombre del archivo a la versión que descargaste. [Ver las versiones y sus sumas](https://github.com/mrdatsunz/club-music-player-downloads/releases)
