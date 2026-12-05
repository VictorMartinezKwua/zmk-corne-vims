# Eyelash Corne · NERV v4

[English](README_EN.md)

Configuración ZMK del Eyelash Corne de 48 posiciones con controladoras nice!nano v2, encoder izquierdo, joystick derecho y dos OLED SSD1306. La matriz y los UF2 son específicos del Eyelash Corne.

## Teclado

- Las capas son **QWERTY**, **NUMBER**, **SYMBOL** y **Fn**. Espacio y Enter de los pulgares internos son teclas directas y se pueden mantener pulsadas, por ejemplo para desplazar el lienzo en Photoshop con Espacio.
- Mantén el pulgar de **NUMBER** o el de **SYMBOL** para abrir su capa. Desde QWERTY, pulsa ambos a la vez y mantenlos para abrir **Fn**.
- El encoder gira para subir o bajar el volumen en todas las capas. El joystick da flechas y Enter en QWERTY y controla el ratón en las demás.
- El antirrebote está configurado a **8 ms** tanto al pulsar como al soltar.

[Guía de las cuatro capas](studio-keymap.md) · [Diagrama de teclas](keymap-drawer/eyelash_corne.svg) · [Keymap ZMK](config/eyelash_corne.keymap) · [Configuración del firmware](config/eyelash_corne.conf)

## Pantallas

![Maqueta ampliada de las pantallas NERV v4](docs/examples/nerv-v4/maqueta-nerv.png)

Cada OLED muestra la salida al ordenador (USB o Bluetooth) y el porcentaje de batería de su propia mitad. La derecha recibe el estado de conexión de la izquierda y muestra `--` mientras espera ese estado.

- **Izquierda.** Las ondas y las barras responden al tecleo, con el logo NERV debajo de las ondas. Sobre la etiqueta de capa (`QWER`, `NUMB`, `SYMB` o `FN`) hay cinco indicadores de perfil Bluetooth. El cuadrado relleno marca el perfil conectado y el contorno marca el perfil seleccionado sin conexión.
- **Derecha.** Dos lanzas de Longinus giran entre sí en primer plano. Las luces y sombras se dibujan con tramas de píxeles en una animación de 32 fotogramas.

[Demo animada](docs/examples/nerv-v4/demo-nerv-longinus.gif) · [Izquierda a escala 1:1](docs/examples/nerv-v4/izquierda-32x128.png) · [Derecha a escala 1:1](docs/examples/nerv-v4/derecha-32x128.png)

Las vistas previas usan datos de ejemplo. El panel físico es de 128 × 32 y cada fotograma se dibuja en vertical a **32 × 128 px**, en blanco y negro de 1 bit. Las hojas editables están en [display/assets](display/assets). Con Pillow instalado, ejecuta `python3 scripts/generate_nerv_frames.py` desde la raíz para regenerar los fotogramas que compila ZMK.

## Firmware

La [guía del firmware NERV v4](docs/firmware-nerv-v4.md) enlaza la compilación instalada, identifica cada UF2 por SHA-256 y explica cómo volver a instalarla. La [matriz de compilación](build.yaml) define un UF2 por mitad y habilita ZMK Studio por USB en la izquierda. Este proyecto usa la [definición de hardware del fabricante](https://github.com/a741725193/zmk-new_corne).
