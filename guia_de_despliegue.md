# Guía de Despliegue – Gestión de Bar

Esta guía describe los pasos necesarios para compilar, ejecutar y desplegar la aplicación **Gestión de Bar**, desarrollada con el framework **Flutter**, en las diferentes plataformas soportadas.

---

## 1. Requisitos Previos

Antes de proceder con el despliegue, es necesario disponer del siguiente software instalado en el sistema:

- **Flutter SDK** (versión estable 3.x o superior)
- **Dart SDK** (incluido con Flutter)
- **Java Development Kit (JDK)** versión 11 o superior (para Android)
- **Android Studio** (para despliegue en Android)
- **Xcode** (solo necesario en macOS para despliegue en iOS)
- **Git** (opcional, para clonar el repositorio)

---

## 2. Verificación del Entorno

Para comprobar que el entorno de desarrollo está correctamente configurado, ejecutar el siguiente comando en una terminal:

```bash
flutter doctor```


## 3. Obtención del Proyecto

El proyecto puede obtenerse de dos formas:

### 3.1 Clonando el repositorio desde GitHub

git clone https://github.com/USUARIO/NOMBRE_REPOSITORIO.git
cd NOMBRE_REPOSITORIO

### 3.2 Descargando el proyecto manualmente
  - Descargar el proyecto en formato ZIP desde GitHub
  - Descomprimir el archivo
  - Acceder a la carpeta del proyecto desde la terminal

## 4. Instalación de Dependencias

Una vez dentro del directorio del proyecto, ejecutar:
flutter pub get

## 5. Ejecución en Modo Desarrollo

Para ejecutar la aplicación en modo desarrollo:
flutter run

## 6. Despligue en Android (APK)

flutter build apk

## 7. Despliegue en Android App Bundle (AAB)

flutter build appbundle

## 8. Despliegue en Web

flutter run -d chrome
flutter build web







