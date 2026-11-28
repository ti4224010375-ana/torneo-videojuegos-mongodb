# Gestion de Torneos de Videojuegos con MongoDB Atlas

Practica 1 de Bases de Datos (UTCAM). Aplicacion de consola en Java que se conecta a una base de datos
no relacional en la nube (MongoDB Atlas).

## Caso de estudio
Sistema para organizar torneos de videojuegos (e-sports): equipos, jugadores, torneos, partidas y premios.

## Colecciones (base de datos `torneo_videojuegos`)
| Coleccion | Campos principales | Referencias |
|-----------|--------------------|-------------|
| equipos   | nombre (unico), ciudad, juegoPrincipal, activo, fechaRegistro | - |
| jugadores | nombre (gamertag, unico), nombreReal, edad, rol | equipoId -> equipos |
| torneos   | nombre (unico), juego, sede, fechaInicio, premioTotal, estado | - |
| partidas  | codigo (unico), puntosA, puntosB, fase, fecha | torneoId, equipoAId, equipoBId |
| premios   | nombre (unico), lugar, monto | torneoId, equipoId |

## Requisitos
- JDK 21
- Visual Studio Code con la extension "Extension Pack for Java"
- Cuenta de MongoDB Atlas (clúster M0), usuario de base de datos y acceso de red permitido

## Como ejecutarlo
1. Abre la carpeta del proyecto en VS Code (Archivo > Abrir carpeta).
2. Espera a que la extension de Java termine de cargar el proyecto Maven (descarga el driver de MongoDB).
3. Abre `src/main/java/torneo/Main.java` y pulsa **Run** sobre el metodo `main`.
4. Cuando lo pida, pega la cadena de conexion de Atlas (`mongodb+srv://usuario:contrasena@cluster...`).

Opcional: para no pegarla cada vez, define la variable de entorno `MONGODB_URI` con esa cadena.
La contrasena nunca se guarda en el codigo ni se sube a GitHub.

## Funciones
- CRUD completo de las 5 colecciones (insertar, listar, buscar, actualizar, eliminar).
- Creacion automatica de las colecciones con validacion `$jsonSchema` e indices unicos.
- Consultas avanzadas con Aggregation Framework: tabla de posiciones, jugadores por equipo,
  premios acumulados, partidas con `$lookup` y filtros por rol y edad.
- Carga de datos de ejemplo para las pruebas.
