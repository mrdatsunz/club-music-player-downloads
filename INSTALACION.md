# Instalar y actualizar Aurora en Android

Aurora requiere **Android 8 o posterior**. El canal oficial reúne la versión actual, el historial y las sumas de comprobación. [Descargas de Aurora](https://aurora-music-descargas.versatilebeam.chatgpt.site/)

## Primera instalación

1. En el teléfono, abre [la última versión en GitHub](https://github.com/mrdatsunz/aurora-music-player-downloads/releases/latest) y pulsa el archivo **.apk** en **Assets**.
2. Abre el archivo descargado. Si Android te pide autorizar la instalación desde el navegador o gestor de archivos, concede el permiso a esa aplicación para poder continuar.
3. Pulsa **Instalar**. Cuando termine, abre Aurora.

## Actualización

En Aurora, abre **Ajustes → Descargas y actualizaciones** y sigue las indicaciones. También puedes descargar el APK oficial e instalarlo sobre tu versión actual. Si Android indica que el paquete entra en conflicto con el instalado, comprueba el origen de ambas versiones antes de desinstalar Aurora. La opción **Ajustes → Biblioteca y almacenamiento → Exportar biblioteca** permite guardar una copia de tu biblioteca.

## Comprobar el archivo

Compara el SHA-256 de tu APK con la suma de su versión en el canal oficial. En PowerShell puedes usar `Get-FileHash .\Aurora-0.7.50.apk -Algorithm SHA256`. En Linux o macOS puedes usar `shasum -a 256 Aurora-0.7.50.apk` si tienes ese comando instalado. [Sumas oficiales](https://aurora-music-descargas.versatilebeam.chatgpt.site/checksums.txt)
