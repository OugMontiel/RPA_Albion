# Visual Game RPA

Sistema de automatización visual tipo RPA para videojuegos desarrollado en Python.

El proyecto interactúa con videojuegos únicamente mediante:

* captura de pantalla,
* reconocimiento visual,
* OCR,
* y simulación de teclado/mouse.

NO utiliza:

* lectura de memoria,
* inyección de código,
* modificación de archivos,
* ni interacción interna con procesos del juego.

# Objetivo

Crear una plataforma modular capaz de:

* detectar elementos visuales en pantalla,
* leer texto mediante OCR,
* tomar decisiones simples,
* y ejecutar acciones automáticas.

La idea es construir un operador visual automatizado similar a un RPA tradicional, pero enfocado en videojuegos.

# Características

## Captura de pantalla

* Captura completa o por regiones.
* Procesamiento en tiempo real.
* Soporte para múltiples zonas.

## Reconocimiento visual

* Detección de imágenes e íconos.
* Comparación visual mediante OpenCV.
* Búsqueda por similitud.

## OCR

* Lectura de texto en pantalla.
* Detección de palabras clave.
* Extracción de información visual.

## Automatización

* Movimiento de mouse.
* Clicks automáticos.
* Presión de teclas.
* Escritura automática.

## Sistema de reglas

* Acciones basadas en condiciones.
* Cooldowns.
* Reintentos.
* Priorización de tareas.


# Arquitectura

```text
visual-game-rpa/
│
├── app/
│   ├── core/
│   ├── capture/
│   ├── vision/
│   ├── ocr/
│   ├── inputs/
│   ├── rules/
│   ├── config/
│   └── utils/
│
├── assets/
│   ├── templates/
│   └── screenshots/
│
├── configs/
│
├── logs/
│
├── tests/
│
├── main.py
├── requirements.txt
└── README.md
```


# Tecnologías

## Lenguaje

* Python 3.12+

## Librerías principales

* OpenCV
* MSS
* PyAutoGUI
* pytesseract
* Pillow
* Numpy
* pynput


# Instalación

## 1. Clonar repositorio

```bash
git clone https://github.com/your-user/visual-game-rpa.git
cd visual-game-rpa
```

## 2. Crear entorno virtual

### Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```


## 3. Instalar dependencias

```bash
pip install -r requirements.txt
```


## 4. Instalar Tesseract OCR

### Ubuntu

```bash
sudo apt install tesseract-ocr
```

### Windows

Descargar desde:
[https://github.com/tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract)


# MVP Inicial

La primera versión tendrá:

* Captura de pantalla.
* Detección de imágenes.
* OCR básico.
* Click automático.
* Escritura automática.
* Sistema simple de reglas.


# Ejemplo de flujo

```text
1. Capturar pantalla
2. Buscar imagen objetivo
3. Leer texto
4. Evaluar reglas
5. Ejecutar acción
```


# Roadmap

## v0.1

* Captura básica.
* OCR básico.
* Detección visual.
* Click automático.

## v0.2

* Sistema de reglas.
* Configuración JSON/YAML.
* Logs.

## v0.3

* UI básica.
* Editor visual de regiones.

## v1.0

* Motor completo de automatización visual.
* Multi perfil.
* Sistema de eventos.
* Optimización de rendimiento.


# Principios del Proyecto

* Modularidad.
* Escalabilidad.
* Automatización visual pura.
* Bajo acoplamiento.
* Fácil extensión.
* Configuración flexible.


# Estado

🚧 En desarrollo.


# Licencia

MIT License
