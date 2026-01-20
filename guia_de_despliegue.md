# Guía de Despliegue – Gestión de Bar

Esta guía describe los pasos necesarios para compilar, ejecutar y desplegar la aplicación **Gestión de Bar**, desarrollada con el framework **Flutter**, en las diferentes plataformas soportadas.

---

## 1. Requisitos Previos

Antes de proceder con el despliegue, es necesario disponer del siguiente software instalado en el sistema:

- Flutter SDK (versión estable 3.x o superior)
- Dart SDK (incluido con Flutter)
- Java Development Kit (JDK) versión 11 o superior (para Android)
- Android Studio (para despliegue en Android)
- Xcode (solo necesario en macOS para despliegue en iOS)
- Git (opcional, para clonar el repositorio)

---

## 2. Verificación del Entorno

Para comprobar que el entorno de desarrollo está correctamente configurado, ejecutar en una terminal:

    flutter doctor

Este comando mostrará un informe del estado del sistema.  
Todos los elementos necesarios deben aparecer marcados con un check (✔).  
En caso de advertencias, se deberán resolver antes de continuar.

---

## 3. Obtención del Proyecto

El proyecto puede obtenerse de dos formas:

### 3.1 Clonando el repositorio desde GitHub

    git clone https://github.com/USUARIO/NOMBRE_REPOSITORIO.git
    cd NOMBRE_REPOSITORIO

### 3.2 Descargando el proyecto manualmente

- Descargar el proyecto en formato ZIP desde GitHub
- Descomprimir el archivo
- Acceder a la carpeta del proyecto desde la terminal

---

## 4. Instalación de Dependencias

Una vez dentro del directorio del proyecto, ejecutar:

    flutter pub get

Este comando descargará todas las dependencias necesarias definidas en el archivo `pubspec.yaml`.

---

## 5. Ejecución en Modo Desarrollo

Para ejecutar la aplicación en modo desarrollo:

1. Conectar un dispositivo Android físico o iniciar un emulador desde Android Studio
2. Ejecutar el siguiente comando:

    flutter run

La aplicación se compilará y se ejecutará automáticamente en el dispositivo seleccionado.

---

## 6. Despliegue en Android (APK)

### 6.1 Compilación de la aplicación

    flutter build apk

### 6.2 Ubicación del APK generado

    build/app/outputs/flutter-apk/app-release.apk

Este archivo puede instalarse manualmente en cualquier dispositivo Android compatible.

---

## 7. Despliegue en Android App Bundle (AAB) (opcional)

Para publicar la aplicación en Google Play Store:

    flutter build appbundle

Archivo generado en:

    build/app/outputs/bundle/release/app-release.aab

---

## 8. Despliegue en Web (opcional)

### 8.1 Activar soporte web

    flutter config --enable-web

### 8.2 Ejecutar en navegador

    flutter run -d chrome

### 8.3 Generar versión web

    flutter build web

Archivos generados en:

    build/web

---

## 9. Consideraciones Finales

- La aplicación **Gestión de Bar** no requiere conexión a servidores externos.
- Los datos se gestionan en memoria durante la ejecución.
- Es compatible con dispositivos Android modernos y navegadores actuales.
- Para un entorno profesional, se recomienda firmar la aplicación con una clave de producción.

---

## 10. Contacto y Soporte

Para cualquier incidencia relacionada con el despliegue de la aplicación:

- Email: alexwirtzfp@gmail.com
