# Documentación de Smart Grammar Assistant

**Smart Grammar Assistant** es una extensión para navegadores basados en Chromium (como Google Chrome y Microsoft Edge) diseñada para mejorar la escritura directamente en cualquier página web. Utiliza modelos de Inteligencia Artificial para humanizar, parafrasear y corregir texto de forma automática.

## Características Principales

*   **Humanizar:** Reescribe textos para que suenen naturales, fluidos y con un tono más humano, conservando el significado original.
*   **Parafrasear:** Cambia la estructura y las palabras de un texto manteniendo su esencia. Cuenta con cinco tonos diferentes: Estándar, Formal, Académico, Sencillo y Creativo.
*   **Corregir:** Corrige errores ortográficos, gramaticales y de puntuación, mostrando una lista detallada de cambios (diff) para que el usuario decida cuáles aplicar.
*   **Modo Oscuro y Claro Automático:** La interfaz detecta el tema de la página anfitriona y adapta sus colores para mantener la coherencia visual.

## Stack Tecnológico

*   **Entorno:** Chrome Extensions (Manifest V3)
*   **Lenguaje:** TypeScript
*   **Bundler:** Vite
*   **Interfaz de Usuario:** Vanilla JS y CSS inyectado mediante Shadow DOM (para aislar los estilos de la web anfitriona).
*   **API:** Groq (utilizando el modelo qwen/qwen3.8-27b).

## Instalación para Desarrolladores

Para ejecutar este proyecto de forma local:

1. Clonar el repositorio.
2. Instalar las dependencias ejecutando `npm install`.
3. Compilar el proyecto con `npm run build`.
4. Abrir `chrome://extensions/` en el navegador, activar el **Modo de desarrollador** y seleccionar **Cargar descomprimida**.
5. Seleccionar la carpeta `dist/` generada durante la compilación.

## Configuración

Para que la extensión funcione, se requiere una API Key de Groq:
1. Acceder a [console.groq.com/keys](https://console.groq.com/keys) y crear una cuenta.
2. Generar una nueva API Key.
3. Hacer clic en el icono de la extensión en el navegador y guardar la clave en el menú emergente.

## Estado del Proyecto

El proyecto se encuentra en desarrollo activo. La arquitectura está dividida en módulos para separar la lógica de la interfaz, el Service Worker y las llamadas a la API. Las tareas pendientes y mejoras futuras se gestionan a través de Issues y Pull Requests en el repositorio.