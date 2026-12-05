# Firmware instalado · NERV v4

Las dos mitades se flashearon con los UF2 de la [compilación #8 de GitHub Actions](https://github.com/VictorMartinezKwua/zmk-corne-vims/actions/runs/47552792833) en la rama `eyelash-volume-niceview`. El [commit compilado](https://github.com/VictorMartinezKwua/zmk-corne-vims/commit/bfff76fc375d0784e35ed81082426a407df3fe10) es `bfff76fc375d0784e35ed81082426a407df3fe10`.

| Mitad | UF2 | SHA-256 |
| --- | --- | --- |
| Izquierda (central, ZMK Studio por USB) | `eyelash_corne_left.uf2` | `55639438b4dfdb7aff2328f7b8097067828c411ccd40385244600930a996788a` |
| Derecha (periférica) | `eyelash_corne_right.uf2` | `27ae7b866ab3b08450428c0b8a42877a9da3d8eed89ba3f24b8f7393403b6680` |

## Volver a instalar

1. Descarga los artefactos de la compilación indicada y extrae los UF2. Comprueba el SHA-256 si quieres confirmar que son los mismos archivos.
2. Conecta solo la mitad que vas a actualizar por USB y pulsa dos veces su botón de reset para abrir la unidad del bootloader.
3. Copia a esa unidad el UF2 de la mitad conectada. Espera a que la unidad desaparezca y la mitad se reinicie antes de desconectarla.
4. Repite con la otra mitad. Prueba ambas y comprueba la capa y el indicador de conexión de la pantalla izquierda.

Para una actualización normal usa los dos UF2 de la tabla. El firmware de borrado de ajustes se reserva para un restablecimiento deliberado, que borra los emparejamientos y los ajustes persistentes.

El [keymap de la rama](../config/eyelash_corne.keymap) contiene las asignaciones compiladas. Los cambios guardados después desde ZMK Studio son ajustes del dispositivo. Revisa Studio por USB con la mitad izquierda si necesitas comprobar esas asignaciones.
