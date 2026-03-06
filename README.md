# Offline Mobile App - Prosperidad Social

Esta es una aplicación móvil offline construida con **React, Ionic y Capacitor**.
Permite registrar beneficiarios y generar fichas de visita en formato Word (.docx) sin necesidad de internet.

## Características

- **Offline First**: Funciona sin conexión a internet.
- **Geolocalización**: Captura coordenadas GPS del dispositivo.
- **Generación de Documentos**: Crea archivos `.docx` directamente en el dispositivo.
- **Base de Datos Local**: Guarda registros en el almacenamiento interno.

## Requisitos

- Node.js (v16 o superior)
- Android Studio (para generar el APK)

## Instalación

1.  Instalar dependencias:
    ```bash
    npm install
    ```

2.  Ejecutar en el navegador (Desarrollo):
    ```bash
    npm run dev
    ```

## Generar APK (Android)

1.  Construir el proyecto web:
    ```bash
    npm run build
    ```

2.  Sincronizar con Capacitor:
    ```bash
    npx cap add android
    npx cap sync
    ```

3.  Abrir en Android Studio:
    ```bash
    npx cap open android
    ```
    Desde Android Studio, puedes conectar tu celular y darle "Run" para instalar la App, o ir a `Build > Build Bundle(s) / APK(s) > Build APK`.

## Estructura del Proyecto

- `src/pages`: Pantallas de la aplicación (Home, Beneficiarios, Ficha).
- `src/services`: Lógica de negocio (Generador Word, Almacenamiento).
- `src/data`: Datos estáticos (Divipol).
- `src/styles`: Estilos copiados del proyecto web original.
# App-Movil
