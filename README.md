# Buscaminas

Juego de Buscaminas por consola en Java organizado con estructura MVC, guardado de partida y pruebas unitarias con JUnit.

## Estructura del proyecto

- `src/modelo`: lógica del tablero, casillas, minas, victoria y excepciones.
- `src/vista`: clase `Main` y `VistaJuego` para mostrar menús, ayuda y el tablero en consola.
- `src/controlador`: `ControladorBuscaminas` para manejar el flujo del juego y `GestorPersistencia` para guardar y cargar partidas (`buscaminas.dat`).
- `test/test`: pruebas unitarias (`CasillaTest`, `TableroTest`, `ControladorBuscaminasTest`).

## Cómo jugar

En el menú principal se puede elegir:
1. Nueva partida
2. Cargar partida
3. Ayuda
4. Salir

Durante la partida:
- Escribir una coordenada como `A5` para descubrir una casilla.
- Escribir `M A5` para poner o quitar una bandera (`P`).
- Escribir `G` para guardar la partida y volver al menú.

## Pruebas

Se incluyen pruebas en JUnit 5 para revisar el comportamiento de `Casilla`, `Tablero` y el parseo de coordenadas en `ControladorBuscaminas`.
