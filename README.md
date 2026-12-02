# Buscaminas

Este proyecto implementa el juego clásico de Buscaminas en consola utilizando Java bajo el patrón Modelo-Vista-Controlador, con persistencia de partidas en archivo y pruebas unitarias desarrolladas con JUnit 5.

# Instalación

## Requisitos previos

- **Sistema operativo:** Windows 10 / 11.
- **Java Development Kit (JDK):** versión 8 o superior (recomendado JDK 17 o JDK 21).
- **Git para Windows:** para clonar el repositorio desde consola.
- **Eclipse IDE for Java Developers.**

Puedes comprobar que tienes Java y Git instalados abriendo **PowerShell** o **Símbolo del sistema (CMD)** y ejecutando:

```powershell
java -version
git --version
```

---

## Cómo clonar el repositorio

1. Abre **PowerShell** o **Git Bash** en la carpeta donde quieras guardar el proyecto (por ejemplo, `Documentos` o tu `eclipse-workspace`).
2. Ejecuta el siguiente comando:

```powershell
git clone https://github.com/angelesbastidas17-pixel/Examen_Final.git
```

*(También puedes descargarlo sin Git haciendo clic en **Code → Download ZIP** en GitHub y descomprimiendo la carpeta.)*

---

## Cómo abrir y ejecutar el proyecto en Eclipse IDE (Windows)

El repositorio ya incluye los archivos de proyecto de Eclipse (`.project` y `.classpath`), por lo que puedes importarlo directamente:

1. Abre **Eclipse IDE**.
2. En la barra superior, ve a **File → Import…**.
3. Despliega la carpeta **General**, selecciona **Existing Projects into Workspace** y haz clic en **Next**.
4. En **Select root directory**, haz clic en **Browse…** y selecciona la carpeta `Examen_Final` que clonaste.
5. Verifica que el proyecto `Examen_Final` aparezca marcado en la lista de *Projects* y haz clic en **Finish**.
6. En el panel **Package Explorer**, abre `Examen_Final → src → vista → Main.java`.
7. Haz clic derecho sobre `Main.java` y selecciona **Run As → Java Application**.

> **Nota:** si Eclipse muestra un error relacionado con el JRE, haz clic derecho sobre el proyecto `Examen_Final` → **Build Path → Configure Build Path… → Libraries**, selecciona **JRE System Library** → **Edit…** y elige el JDK instalado en tu equipo.


## Arquitectura del sistema

En la capa del modelo se concentra el estado interno del juego y las reglas principales del tablero. La clase Tablero administra la cuadrícula y coordina sus componentes, mientras que Casilla representa cada celda individual indicando si contiene una mina, si ya fue descubierta, si tiene marca o cuántas minas hay a su alrededor. Para mantener las responsabilidades separadas y cumplir con principios de diseño limpio y bajo acoplamiento, la creación y el comportamiento del tablero se apoyan en GeneradorDeTablero, ColocadorDeMinas, CalculadorDeMinasVecinas, GestorDescubrimiento, que se encarga de revelar casillas y realizar el descubrimiento en cascada cuando una celda sin mina tiene cero minas vecinas, y ValidadorDeVictoria, que verifica si todas las casillas seguras ya fueron descubiertas. El acceso al tablero se define mediante las interfaces TableroConsultable y TableroJugable, lo cual permite restringir operaciones según el contexto y facilita las pruebas, mientras que las situaciones de error o estados inválidos se manejan con BuscaminasException, JuegoException y CasillaDescubierta en lugar de depender de códigos de retorno ambiguos.

En la capa de la vista se gestiona toda la interacción visual por consola. La clase Main crea las instancias de VistaJuego, GestorPersistencia, Scanner y ControladorBuscaminas para iniciar la ejecución del menú principal, manteniendo el punto de entrada limpio y delegando la lógica a los componentes correspondientes. Por su parte, VistaJuego dibuja el banner, el menú principal, la pantalla de ayuda, los mensajes del sistema y el tablero en consola utilizando el punto para las casillas ocultas, la letra P para las banderas, el asterisco para las minas, un espacio en blanco cuando una casilla descubierta no tiene minas vecinas y los números del 1 al 8 para mostrar la cantidad de minas adyacentes, lo que hace que el estado del juego sea claro y legible en texto plano.

En la capa del controlador se maneja el flujo de la aplicación y la comunicación entre la vista y el modelo. ControladorBuscaminas controla el ciclo del menú principal y el desarrollo de cada partida, lee las entradas del usuario, valida y traduce coordenadas como A5 o J10 a posiciones de fila y columna, aplica las jugadas y muestra el desenlace de victoria o derrota, evitando que la vista o el modelo manipulen directamente la entrada por consola. A su vez, GestorPersistencia se encarga de guardar y cargar el objeto Tablero serializado en el archivo buscaminas.dat, controlando fallos como la ausencia del archivo, archivos no válidos o incompatibilidad de clases al deserializar para que el programa responda de forma controlada ante errores de disco o versión.

## Uso y controles

Al ejecutar el programa se muestra el menú principal con cuatro opciones. Seleccionando la opción 1 se inicia una nueva partida con un tablero de 10x10 y 10 minas, ofreciendo una dificultad inicial equilibrada para partidas rápidas en consola. Con la opción 2 se intenta cargar una partida guardada previamente desde buscaminas.dat mediante GestorPersistencia para continuar jugándola, permitiendo interrumpir y retomar el progreso sin perder el estado del tablero. La opción 3 despliega las instrucciones de ayuda y espera a que el usuario presione Enter para volver al menú, facilitando la consulta de comandos sin saturar la pantalla, mientras que la opción 4 finaliza la aplicación mostrando un mensaje de despedida.

Durante una partida activa, el jugador puede escribir una coordenada como A5 para descubrir la casilla correspondiente. Si la casilla contiene una mina, la partida termina con derrota; si tiene cero minas vecinas, se activa el descubrimiento en cascada de las celdas adyacentes para evitar revelar manualmente zonas vacías una por una; y si se logran descubrir todas las casillas sin mina, se gana el juego. Para colocar o quitar una bandera se escribe la letra M seguida de la coordenada, por ejemplo M A5, lo cual protege la casilla para que no se descubra por accidente mientras esté marcada. Si se desea guardar el progreso y salir al menú, se escribe la letra G. El lector de coordenadas admite letras en mayúscula o minúscula y limpia espacios adicionales, permitiendo entradas como a1 o B5 con espacios alrededor para mejorar la tolerancia frente a errores de escritura del usuario.

## Pruebas unitarias

El proyecto cuenta con pruebas unitarias en JUnit 5 distribuidas en tres clases principales con el fin de verificar tanto el funcionamiento normal como los comportamientos frente a entradas o estados límite. CasillaTest comprueba el estado inicial de una casilla nueva, la colocación de minas, el descubrimiento, el cambio de marca y el incremento de minas vecinas hasta 8, incluyendo casos límite para impedir descubrir una casilla marcada o marcar una casilla ya descubierta y así garantizar la coherencia de las transiciones de estado. TableroTest verifica que el tablero tenga tamaño 10, todas las casillas inicializadas y 10 minas colocadas, probando además el descubrimiento de casillas con y sin mina, el uso de múltiples marcas, la cascada, la detección de victoria y la serialización a archivo, junto con casos límite para índices fuera de rango y protección de casillas marcadas que aseguran la integridad del tablero. Finalmente, ControladorBuscaminasTest valida la creación del controlador y prueba el método parsearCoordenadas mediante reflexión con distintos formatos de entrada como A1, B5, C3, E7, J10, textos con espacios y coordenadas en minúsculas, asegurando que la interpretación de comandos sea confiable incluso en métodos privados.
