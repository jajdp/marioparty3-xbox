# Cómo funciona

*(English: [HOW-IT-WORKS.md](HOW-IT-WORKS.md))*

## El camino, guion por guion

| Guion | Qué hace |
|---|---|
| `preparar.ps1` | Trae el código del juego y el de sus bibliotecas, cada uno en su commit, y les pone los parches: primero los que trae para ellas el propio juego y después los de `patches/`. Baja también lo que ya viene compilado para la consola, y Zig |
| `roms.ps1` | Reconoce tu ROM por su contenido y la deja con el nombre que busca el juego |
| `compilar.ps1` | Pasa a C el código de la ROM y compila (`construir.py`): primero el juego y sus bibliotecas, y después el programa de la consola, con la entrada de `src/main.cpp` |
| `empaquetar.ps1` | Junta el programa, las bibliotecas y los menús, con el nombre de tu certificado y la versión en el manifiesto; dibuja las imágenes que falten (`imagenes.ps1`), y empaqueta y firma. La ROM no va dentro |

Lo que comparten está en `comun.ps1`: dónde va cada cosa, cómo se encuentran Visual Studio y Python, y cómo deja cada paso su registro.

## Las piezas

Una **recompilación** pasa a C el código máquina de una ROM, función por función, y lo compila como cualquier otro programa. Los tableros, los
dibujos y la música se siguen leyendo de la ROM mientras se juega.

Por eso hace falta dos veces: en el PC, para compilar, y en la consola, para jugar.

| Pieza | Qué hace |
|---|---|
| **N64Recomp** | Pasa a C el código de la ROM |
| **N64ModernRuntime** | Hace lo que hacía el sistema de la N64: hilos, tiempos, sonido y partidas |
| **mario-party-engine** | Lo que comparten las recompilaciones de los *Mario Party*, como la forma en que el juego pasa de uno de sus pequeños programas a otro |
| **RT64**, con **plume** | Dibuja lo que la ROM manda dibujar, con Direct3D 12 |
| **RecompFrontend**, con **RmlUi** | Los menús, los ajustes y los mandos |
| **SDL2** y **libuwp** | La ventana, el mando y el sonido de la consola |

Lo demás es lo que un programa de Windows da por hecho y la consola no hace:

| El juego espera | En la consola | Qué se hace |
|---|---|---|
| Que el `main()` sea suyo | Es del sistema | El suyo cambia de nombre, y se le llama desde `src/main.cpp` |
| Leer y escribir al lado del programa | Esa carpeta es de solo lectura, y la otra que usaría no se ve desde fuera | La ROM, los ajustes y las partidas van a `LocalState`, que enseña el portal |
| Elegir la ROM con la ventana de archivos de Windows | No la hay | El selector de la consola, y la ROM elegida se copia a `LocalState` |
| Encender SDL2 de una vez | La de la consola viene sin la parte de vibración (*haptic*), y al pedírsela no enciende nada: el juego se cerraba con `SDL not built with haptic (force feedback) support` | Sus partes, una a una, y esa no |
| 4 GB de direcciones para la memoria de la N64 | Es casi toda la que tiene un juego | 512 MB, que sobran |
| Que a nadie le importe si espera | El sistema da por colgado al programa que no atiende sus avisos | Los atiende mientras espera |
| Que se vea lo que escribe | No hay dónde | Va a archivos: [Lo que deja en la consola](#lo-que-deja-en-la-consola) |

El juego entra como bibliotecas compiladas para un Windows corriente, con una macro, `_UWP`, que activa los cambios para la consola. Solo
`src/main.cpp` y el último paso, el enlazado, se hacen con lo que la consola admite, y ahí se nota si falta algo.

## Las correcciones, delante

Los autores del juego vuelven a escribir algunas funciones del original: para la pantalla ancha, por ejemplo. Son las **correcciones**. Se compilan
para el procesador de la N64, se pasan a C como el resto de la ROM y **se llaman igual que las funciones que sustituyen**. En el PC las cambia el
enlazador porque van delante. Aquí todo son bibliotecas, y de una biblioteca el enlazador solo toma lo que le falta: una función podría quedarse en
su versión vieja sin que nada lo dijera.

Por eso esa biblioteca va la primera y entera (`/wholearchive`), y al acabar `construir.py` mira en el mapa del enlazador que las 45 estén en su
versión nueva. Si falta una, se para.

## Los sombreadores

RT64 dibuja cada cosa nueva con un sombreador que sirve para todo, mientras compila uno a medida en otro hilo. En la consola hubo que cambiar tres
cosas:

- **El que sirve para todo no pasaba por el compilador de la consola.** Daniel Worley lo reescribió para su versión de RT64, y aquí se usa la suya.
- **Superficies en negro, ya desde la apertura.** Ese sombreador descarta las caras de los triángulos que no se ven, y en la consola el dato que lo
  dice, `SV_IsFrontFace`, llega al revés: descartaba justo las que se ven. Ahora no descarta ninguna.
- **Una escena podía parar el juego 200 segundos.** Una textura con varios tamaños (*mipmap*) que se repiten de distinta manera pide un sombreador
  con todos los casos, y ese tarda minutos en compilar. Se vio en otro juego con este mismo dibujante. En la consola se toma la manera del primer
  tamaño para todos, y basta con el normal, que tarda 0,3 s. Solo cambia cómo se repiten los tamaños más pequeños.

## El suavizado de bordes

Para suavizar los bordes, RT64 mira dos puntos de cada píxel, y elige él dónde: los dos hacia abajo y a la derecha del centro, a 2/16 y a 6/16 de
píxel, para que los dibujos planos de la N64 caigan en su sitio. La consola acepta que se elijan, pero, por lo que se midió, al repartir los
triángulos por la pantalla solo mira hasta donde llega su patrón de siempre, que son 4/16. Si de un trozo de la pantalla un triángulo solo tapaba el
segundo punto, ese punto se quedaba sin pintar: motas y rayitas en las juntas, y una línea fina de arriba abajo de la pantalla.

Los dos puntos van ahora a 0/16 y a 4/16, con la misma distancia entre ellos. Medido en una Xbox Series X, en la apertura del juego, con fotos de
los mismos instantes antes y después:

| **MS Anti-Aliasing**, en **Settings** → **Graphics** | Puntitos sueltos en cada foto, antes → ahora | Fotos con la línea, antes → ahora |
|---|---|---|
| **2X**, el que trae de fábrica | 824 → 91 (52 parejas) | 43 → 0 |
| **4X** | 177 → 169 (28 parejas) | ninguna |
| Ninguno | 148, frente a 142 con el 2X de ahora (30 parejas) | ninguna |

Sin suavizado hay tantos como ahora: los que quedan son del dibujo. Con **4X** el último punto solo se salía por 1/16. Está corregido igual, y lo que
se gana se nota con personajes en pantalla: 145 → 90.

## Cómo corre

Medido el 2026-12-30 en una Xbox Series X, a 1920×1080 y con el suavizado 2X que trae de fábrica:

| | En la apertura | En una partida |
|---|---|---|
| Imágenes por segundo, cada diez segundos | 34,1 en los diez primeros, mientras prepara los sombreadores; después, de 58,9 a 60,0 | de 57,9 a 60,0 |
| La imagen que más tardó | 683 ms al arrancar; pasados 20 segundos, 34 ms | 305 ms |
| Memoria, como mucho, de los 5 GB que da la consola | 1,7 GB | 1,7 GB |

En la partida jugaba la máquina con los cuatro personajes, en *Chilly Waters*, durante más de siete minutos seguidos, minijuegos incluidos.

## Lo que deja en la consola

En `LocalState`, que enseña el **File explorer** del portal:

| | |
|---|---|
| `marioparty3.n64.us.1.0.z64` | Tu ROM |
| `saves\` | Tus partidas |
| `general.json`, `graphics.json`, `sound.json` | Los ajustes |
| `mods\`, `mod_config\` y `mods.json` | Los mods, si pones alguno |
| `arranque.txt` | El arranque, paso a paso, y los cierres, con el sitio del código |
| `ritmo.txt` | Cada 10 segundos, a cuántas imágenes por segundo iba, cuánto tardó la más larga y cuánta memoria usaba |
| `salida.txt` y `errores.txt` | Lo que escribe el juego para quien lo programa |

De los tres últimos renglones está también lo de la vez anterior, que termina en `-anterior.txt`. Los sitios que salgan en `arranque.txt`
(`MarioParty3.exe+0x…`) se buscan en `compilado\MarioParty3.map`.

## Interruptores para hacer pruebas

Tres archivos de texto en `LocalState`. Sin ellos, todo está como debe:

- `argumentos.txt`, con una opción del juego en cada renglón. `--boot` entra directo en la ROM, sin la página de **Start Game**.
- `entorno.txt`, con variables, una por renglón, como `NOMBRE=valor`.
- `fps.txt`, vacío: el contador de imágenes por segundo sale desde el principio. Sin él, se pulsa la palanca derecha, o **F3**.

## Cómo se verificó

**La receta.** Se siguió la guía desde una carpeta vacía, con la PowerShell que trae Windows: tardó 13 minutos y 42 segundos, de los que algo más de
once se fueron en las descargas y los parches. El único paso que no se dio es el del certificado: se firmó con uno que ya había. El programa que salió
es el mismo que se había probado antes: en los mapas del enlazador, sus 35 489 símbolos de código tienen el mismo nombre y están en el mismo sitio.

**El paquete**, en una Xbox Series X:

| Prueba | Detalle |
|---|---|
| Instalarlo | Con el paquete que salió de la guía, en una consola sin el juego: hasta que no se abre una vez no hay carpeta para la ROM, y subirla falla; abierto una vez, dice **Load ROM**; con la ROM en su sitio y abierto de nuevo, **Start Game** |
| Con la semilla antes | Entró, y el paquete encima de ella |
| Encima de otra versión | La ROM y los ajustes se quedaron |
| Una partida | Los cuatro personajes en **COM**, turnos 4 a 7 de *Chilly Waters*, con sus minijuegos. El juego estuvo abierto casi 35 minutos seguidos sin cerrarse, y `errores.txt` quedó vacío |
| Guardar | Con **Save After Every Turn**, el archivo de la partida cambia en cada turno. Se cerró el juego a mitad del turno 7 y se volvió a abrir: la partida siguió desde el principio de ese turno, con las mismas monedas |
| Salir con el botón Xbox | Al volver al medio minuto, y a los diez, siguió donde estaba. Al abrir otro juego, la consola lo cerró |
| La primera página y los ajustes | **Exit** cierra el juego, y en **Controls** y **Graphics** está lo que la guía dice de ellos |
| Quitarlo | De la lista de la consola solo se fue este juego |

El juego se manejó con teclas mandadas desde un PC, por el portal.

**Con un mando** se ha jugado a este port con paquetes anteriores a este: en una Series X, el 2026-11-01, y en una Series S, en diciembre de 2026, los dos
a 60 FPS. Lo que cambia desde entonces es el suavizado, el arreglo de la memoria y cómo se hace el paquete. El juego es la misma v0.2.13 que en la Series S.

**Sin probar en la consola con este paquete:** un mando de verdad, el sonido oído por una persona, varios jugadores, el modo Story, elegir la ROM a mano
y los mods. Y nadie ha jugado una partida entera de principio a fin.
