# Mapa de teclas actual

El [keymap de ZMK](config/eyelash_corne.keymap) contiene las 48 posiciones de cada capa. En las filas de abajo, lee de izquierda a derecha. La última fila son los tres pulgares de cada mano. `·` indica una tecla transparente que hereda la acción de la capa inferior. `None` indica una posición inactiva.

## QWERTY

```text
Tab | Q | W | E | R | T | ↑ | Y | U | I | O | P | Backspace
Ctrl izq. | A | S | D | F | G | ← | Enter | → | H | J | K | L | ; | '
Shift/Caps Lock (Tap Dance) | Z | X | C | V | B | Espacio | ↓ | N | M | , | . | / | Shift der.
GUI izq. | NUMBER | Espacio | Enter | SYMBOL | AltGr
```

Espacio y Enter de los pulgares son teclas directas. NUMBER y SYMBOL se activan al mantener sus pulgares respectivos. Para abrir Fn desde QWERTY, pulsa los dos pulgares de capa dentro de 40 ms y mantenlos. Al soltar cualquiera de los dos, se desactiva Fn. La tecla Shift/Caps Lock sigue usando Tap Dance.

El encoder izquierdo sube el volumen en sentido horario y lo baja en sentido antihorario en las cuatro capas. Al pulsarlo envía Espacio en QWERTY y SYMBOL, y silencia en NUMBER y Fn. El joystick derecho envía flechas y Enter en QWERTY, y mueve el cursor o hace clic izquierdo en las otras tres capas.

## NUMBER

```text
Esc | 1 | 2 | 3 | = | - | Ratón ↑ | Page Up | 7 | 8 | 9 | 0 | Backspace
· | · | · | · | · | · | Ratón ← | Clic izq. | Ratón → | Page Down | 4 | 5 | 6 | Home | ·
Shift izq. | RGB apagado | RGB encendido | · | · | · | Silenciar | Ratón ↓ | Print Screen | 1 | 2 | 3 | End | ·
· | · | · | Insert | Delete | ·
```

## SYMBOL

```text
· | ! | @ | # | $ | % | Ratón ↑ | ^ | & | * | ( | ) | Delete
· | Borrar perfil BT | Clic izq. | Clic medio | Clic der. | Botón 4 | Ratón ← | Clic izq. | Ratón → | - | = | [ | ] | \ | `
· | Salida USB | Salida Bluetooth | None | None | Botón 5 | · | Ratón ↓ | _ | + | { | } | Barra vertical | ~
· | · | Espacio | Enter | · | ·
```

Las leyendas de símbolos corresponden a los códigos de un teclado US. El carácter resultante depende de la distribución configurada en el ordenador. Para cambiar el tipo de salida, usa SYMBOL + Z (USB) o SYMBOL + X (Bluetooth).

## Fn

```text
Desbloquear Studio | F1 | F2 | F3 | F4 | F5 | Ratón ↑ | F6 | F7 | F8 | F9 | F10 | F11
Borrar todos los perfiles BT | · | Perfil BT 1 | Perfil BT 2 | Perfil BT 3 | Perfil BT 4 | Ratón ← | Clic izq. | Ratón → | Bootloader | Clic izq. | Clic medio | Clic der. | Print Screen | F12
· | Reiniciar | · | Bootloader | · | Botón 5 | Silenciar | Ratón ↓ | · | · | Bootloader | Reiniciar | Scroll Lock | Pause
· | · | · | · | · | ·
```

Fn + Tab desbloquea Studio. Los perfiles Bluetooth 1–4 corresponden a los índices 0–3 de ZMK y se seleccionan con Fn + S/D/F/G. Fn + Ctrl izquierdo borra todos los perfiles y SYMBOL + A borra el perfil seleccionado.
