# Proyecto RPA Visual para Videojuegos con Python

## Objetivo del Proyecto

Desarrollar una herramienta de automatización visual tipo RPA (Robotic Process Automation) para videojuegos utilizando Python.

El sistema debe interactuar con el juego únicamente mediante:

* captura de pantalla,
* reconocimiento visual,
* OCR,
* y simulación de teclado/mouse.

El proyecto NO debe:

* modificar memoria,
* inyectar código,
* interceptar paquetes,
* alterar archivos internos del juego,
* ni interactuar directamente con procesos protegidos.

La herramienta funcionará como un operador visual automatizado que observa la pantalla y ejecuta acciones según reglas definidas.

# Funcionalidades Principales

## 1. Captura de Pantalla

El sistema debe:

* capturar pantalla completa o regiones específicas,
* trabajar en tiempo real,
* permitir múltiples zonas de monitoreo.

Tecnologías sugeridas:

* MSS
* Pillow
* OpenCV

## 2. Reconocimiento Visual

El sistema debe:

* detectar imágenes, íconos o elementos UI,
* comparar plantillas visuales,
* identificar estados del juego mediante análisis visual.

Características:

* tolerancia básica a cambios de escala,
* reconocimiento por similitud,
* soporte para regiones específicas.

Tecnologías sugeridas:

* OpenCV
* Numpy

## 3. OCR (Reconocimiento de Texto)

El sistema debe:

* leer texto visible en pantalla,
* detectar palabras clave,
* extraer información relevante para toma de decisiones.

Ejemplos:

* nombres,
* estados,
* mensajes,
* notificaciones,
* coordenadas,
* precios,
* alertas.

Tecnologías sugeridas:

* Tesseract OCR
* pytesseract

## 4. Automatización de Inputs

El sistema debe poder:

* mover el mouse,
* hacer clic izquierdo/derecho,
* presionar teclas,
* escribir texto automáticamente,
* ejecutar secuencias de acciones.

Tecnologías sugeridas:

* PyAutoGUI
* pynput

## 5. Motor de Reglas

La lógica debe funcionar mediante reglas configurables.

Ejemplos:

* Si aparece cierta imagen → hacer clic.
* Si aparece determinado texto → escribir respuesta.
* Si cambia una región de pantalla → ejecutar acción.
* Si no se detecta un elemento → reintentar.

El motor debe permitir:

* prioridades,
* condiciones,
* tiempos de espera,
* reintentos,
* cooldowns.

# Arquitectura del Proyecto

## Módulos esperados

### Core

* gestión principal,
* ciclo de ejecución,
* scheduler.

### Screen Capture

* captura de pantalla,
* manejo de regiones.

### Vision Engine

* detección de imágenes,
* comparación visual.

### OCR Engine

* lectura de texto,
* normalización de resultados.

### Input Controller

* mouse,
* teclado,
* secuencias de acciones.

### Rules Engine

* evaluación de condiciones,
* ejecución de acciones.

### Config System

* configuración mediante JSON/YAML.

### Logging System

* logs,
* eventos,
* debugging.

# Requisitos Técnicos

## Código

* modular,
* desacoplado,
* escalable,
* fácil de extender.

## Rendimiento

* bajo consumo de CPU,
* procesamiento eficiente de capturas,
* soporte para polling configurable.

## Configuración

Toda la lógica debe poder configurarse sin modificar el código principal.

Ejemplo:

* regiones,
* imágenes,
* reglas,
* teclas,
* delays.

# Tecnologías Sugeridas

## Lenguaje

* Python 3.12+

## Librerías

* OpenCV
* MSS
* PyAutoGUI
* pytesseract
* Numpy
* Pillow
* pynput

# MVP Inicial

## Primera versión funcional

El MVP debe:

1. Capturar una región específica.
2. Detectar una imagen objetivo.
3. Leer texto básico mediante OCR.
4. Ejecutar clics automáticos.
5. Escribir texto específico.
6. Ejecutar reglas simples.

# Posibles Mejoras Futuras

## Interfaz Gráfica

* editor visual de regiones,
* configuración de reglas,
* monitoreo en tiempo real.

## Sistema de Macros

* grabación y reproducción.

## Machine Learning

* detección avanzada de patrones visuales.

## Multi Perfil

* configuraciones por juego.

## Sistema de Eventos

* triggers avanzados,
* automatización condicional compleja.

# Filosofía del Proyecto

El sistema debe comportarse como un operador visual automatizado:

* observa la pantalla,
* interpreta información visible,
* y ejecuta acciones mediante inputs simulados,
  sin acceder internamente al videojuego.
