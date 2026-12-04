# Laboratorio 12 - Google Maps

## 1. Configuración del proyecto

Proyecto Android con Kotlin y Jetpack Compose preparado según LAB-S12.

- Paquete: `com.example.lab12_maps`.
- Android SDK 35, mínimo SDK 23 y JDK 17.
- Maps Compose `4.4.1`, con sus módulos utils y widgets.
- Secrets Gradle Plugin `2.0.1` para leer la clave desde `secrets.properties`.
- Manifiesto con permiso INTERNET y referencia `${MAPS_API_KEY}`.

### Configurar una clave autorizada

Copiar `secrets.properties.example` como `secrets.properties` y reemplazar el valor de ejemplo. Este archivo está excluido de Git. El valor de respaldo de `local.defaults.properties` permite compilar, pero no autentica Google Maps.

La clave debe restringirse a Maps SDK for Android y al paquete `com.example.lab12_maps`, junto con la huella SHA-1 del certificado utilizado. Se obtiene con `gradlew.bat :app:signingReport`.

### Verificar la compilación

En Windows, con JDK 17 seleccionado:

```powershell
.\gradlew.bat :app:assembleDebug :app:lintDebug --console=plain
```

El flujo Validación Android comprueba los mismos comandos en un ejecutor estándar de GitHub Actions. No usa cachés ni publica artefactos adicionales.

### Estado de Google Cloud

Se creó Uso de Mapas (`uso-de-mapas-516701`) con la cuenta personal. Google solicitó verificar información de pago al habilitar Maps SDK for Android. La cuenta institucional de Paola no dispone del permiso `resourcemanager.projects.create` para crear el proyecto solicitado. No se activaron pruebas, suscripciones ni pagos. La habilitación del SDK y la clave API siguen pendientes.

## Pausa antes del punto 2

La pantalla actual es la base de configuración. El mapa y el marcador de Arequipa se añadirán al comenzar el punto 2, después de registrar las evidencias del avance. Los puntos posteriores se incorporarán en orden.
