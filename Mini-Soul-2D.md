Página 2 de 11
# 1 INTRODUCCIÓN 
El presente proyecto propone un videojuego de combate táctico en 2D para PC, utilizando una perspectiva top-down (vista superior). El jugador controlará a un personaje dentro de una arena cerrada, con el objetivo principal de enfrentar y derrotar a un enemigo tipo Jefe (Boss). 
La jugabilidad se centrará en la administración estratégica de recursos limitados, principalmente la vida y la estamina, obligando al jugador a decidir con precisión cuándo atacar, bloquear o esquivar. La experiencia está fuertemente inspirada en la filosofía de los juegos soulslike: cada error es penalizado de forma estricta, por lo que la victoria no depende de atacar sin parar, sino de la toma de decisiones bajo presión y el aprendizaje progresivo de los patrones del enemigo. 
## 1.1. Objetivo 
El objetivo del trabajo final es desarrollar un videojuego de acción y combate en 2D para PC, utilizando una perspectiva top-down (vista cenital o desde arriba, que permite visualizar el escenario completo y controlar al personaje en un plano bidimensional con movimiento en cuatro direcciones). El juego estará inspirado en la filosofía de diseño de títulos de alta dificultad como Dark Souls, caracterizados por un sistema de combate táctico y pausado donde cada acción del jugador conlleva un riesgo y el error es fuertemente penalizado. El enfoque principal radicará en la implementación de mecánicas de combate cuerpo a cuerpo, bloqueo con escudo y evasión mediante giros (rodar), todas supeditadas a la gestión estratégica de una barra de estamina (energía limitada que se consume con cada movimiento del personaje y se regenera con el tiempo). Este videojuego será programado en el lenguaje C# (versión 14) utilizando el framework MonoGame en su versión 3.8.4.1, dentro del entorno de desarrollo Visual Studio en su versión 18.7.2. 
## 1.2. Alcance 
### 1.2.1 Alcance mínimo 
● Implementar un personaje jugable con mecánicas completas de movimiento bidimensional, ataque cuerpo a cuerpo, bloqueo con escudo y evasión (rodar). 
● Desarrollar un sistema de gestión de Estamina (energía) que se consuma con cada acción y se regenere progresivamente. 
● Diseñar un entorno jugable cerrado dividido en dos zonas: una habitación introductoria (tutorial de controles) y una arena de combate. 
● Implementar un enemigo tipo Jefe (Boss) con una Inteligencia Artificial básica y patrones de ataque definidos. 
Página 3 de 11


● Implementar un sistema de detección de colisiones rectangulares (Hitboxes/AABB) para calcular el daño. 
● Diseñar una interfaz de usuario (HUD) superpuesta que muestre las barras de vida y estamina del jugador en tiempo real. 
● Incluir gráficos 2D funcionales y un menú principal básico (Inicio, Salir). 
● Definir condiciones de victoria y derrota: La victoria se alcanzará cuando el jugador logre reducir a cero los puntos de vida del enemigo principal (Jefe). La derrota se activará si los puntos de vida del jugador llegan a cero, lo que obligará a reiniciar el nivel desde el principio. 
● Implementar una base de datos SQL local para registrar estadísticas de combate, intentos, victorias, derrotas, tiempo de partida y rendimiento del jugador. 
### 1.2.2 Alcance deseado 
● Implementar una segunda clase de personaje jugable que le permita lanzar ataques a distancia. ● Añadir un enemigo menor adicional antes de la arena del jefe. 
● Incorporar efectos de sonido para los ataques, bloqueos y daño recibido, además de música de ambiente. 
Página 4 de 11




Implementar la mecánica de "cuadros de invulnerabilidad" (i-frames) durante la animación de rodar ● agregar pociones de Estus(vida) 
● recrear el tutorial o primera mazmorra del dark souls original 
## 1.3 BASE DE DATOS 
Para cumplir con los requerimientos técnicos y curriculares del proyecto, el videojuego integrará un sistema de persistencia local mediante el motor de base de datos relacional SQLite. Al tratarse de un desarrollo para PC que no requiere arquitectura servidor-cliente, SQLite proporciona una solución ligera, embebida y eficiente que se almacena en un único archivo junto al ejecutable del juego. La conexión entre el código fuente en C# (MonoGame) y el motor de base de datos se realizará de forma nativa mediante la librería correspondiente para el entorno de .NET (como System.Data.SQLite), utilizando la tecnología ADO.NET para gestionar la apertura de conexiones, la ejecución de comandos y la lectura de los datos encapsulados. 
En cuanto a la estructura tentativa del modelo de datos, el sistema contará con dos tablas principales para separar el historial detallado de cada partida de las estadísticas globales del jugador. La primera tabla, denominada HistorialPartidas, registrará de forma individual el resultado y las métricas de rendimiento de cada intento del jugador en la arena mediante los campos id_partida (tipo INTEGER, Primary Key y Autoincrement), fecha_partida, resultado, tiempo_combate, daño_causado, daño_recibido, cantidad_ataques, cantidad_bloqueos y cantidad_evasiones. Por otro lado, la tabla EstadisticasGlobales almacenará de forma centralizada los récords y el progreso acumulado del usuario a lo largo de todas sus sesiones, utilizando los campos id_usuario (tipo INTEGER, Primary Key), total_intentos, total_victorias, total_derrotas y mejor_tiempo_victoria. 
El flujo del juego interactuará con la base de datos mediante sentencias SQL nativas en tres momentos clave de la ejecución. Al finalizar una partida por victoria o derrota, se realizará una inserción de las métricas recolectadas ejecutando una consulta de tipo: INSERT INTO HistorialPartidas (fecha_partida, resultado, tiempo_combate, daño_causado, daño_recibido, cantidad_ataques, cantidad_bloqueos, cantidad_evasiones) VALUES (datetime('now'), 'Victoria', 145, 500, 80, 24, 7, 12);. Tras registrar este historial, el juego actualizará los récords globales evaluando los tiempos con una consulta de actualización como: UPDATE EstadisticasGlobales SET total_intentos = total_intentos + 1, total_victorias = total_victorias + 1, mejor_tiempo_victoria = MIN(mejor_tiempo_victoria, 145) WHERE id_usuario = 1;. Finalmente, para recuperar los datos históricos y mostrarlos en la pantalla del menú principal, se utilizarán consultas de lectura con funciones de agregación, ejecutando sentencias como: SELECT COUNT(*) as Total, AVG(tiempo_combate) as TiempoPromedio, MAX(daño_causado) as MaxDaño FROM HistorialPartidas;. 
## 1.4 TEMAS A INVESTIGAR 
Bibliotecas y Frameworks Específicos para Desarrollo de Juegos 
MonoGame: Investigar cómo utilizar el framework MonoGame para desarrollar el juego. Esto incluye entender su arquitectura central (Game Loop: Update y Draw), las herramientas que proporciona para la renderización de texturas 2D, el manejo de eventos de entrada (teclado/ratón) y la lógica matemática para la detección de colisiones rectangulares (AABB). 
Página 5 de 11

Herramientas de Desarrollo y Plataformas de Despliegue 
Software Tiled: Explorar el uso del software externo Tiled para la creación y estructuración de mapas top-down en 2D. Esto abarca la investigación de métodos para exportar estos mapas e integrarlos programáticamente dentro del entorno de MonoGame. 
Entornos de Desarrollo: Profundizar en el manejo del IDE Visual Studio, identificando y aprendiendo a utilizar sus herramientas de depuración (debugging) y diagnóstico, fundamentales para el seguimiento de variables y optimización del código en C#. 
Assets para su Utilización en el Proyecto 
Gráficos y Sprites: Investigar bancos de recursos y técnicas para seleccionar o adaptar sprites y spritesheets 2D que encajen con la perspectiva cenital y la temática de combate del juego. 
Animaciones y Máquinas de Estados: Aprender a aislar fotogramas y programar la gestión de animaciones de los personajes (movimiento, ataque, bloqueo con escudo, rodar). Se investigará cómo vincular estas animaciones a los distintos estados lógicos de las entidades utilizando herencia y polimorfismo. 
Música y Efectos Sonoros 
Bancos de Sonido: Identificar plataformas donde se puedan obtener efectos sonoros de combate (impactos, pasos, evasiones) y pistas musicales de ambiente, asegurando que cuenten con las licencias libres de derechos adecuadas. 
Integración de Sonido en MonoGame: Investigar cómo importar, instanciar y controlar de forma dinámica la reproducción de música y efectos sonoros dentro del proyecto, utilizando las clases nativas de audio del framework. 
Diseño de la Interfaz de Usuario (UI) 
HUD (Heads-Up Display): Investigar cómo dibujar y posicionar elementos de interfaz superpuestos a la cámara del juego. Específicamente, se aprenderá a programar barras de estado dinámicas (Puntos de Vida y Estamina) que reaccionen y se actualicen visualmente en tiempo real según la interacción del jugador con el entorno. 

Página 6 de 11
Motor SQLite: Investigar las características de SQLite como motor de base de datos relacional embebido, comprendiendo cómo gestionar su almacenamiento en archivos locales sin necesidad de configurar un servidor externo. 

Conexión con C# (ADO.NET): Estudiar la implementación de librerías nativas de .NET (como System.Data.SQLite) y la tecnología ADO.NET para lograr establecer conexiones seguras, manejar estados y ejecutar comandos directamente desde el código del juego. 
Lenguaje SQL y Diseño de Tablas: Profundizar en el diseño de modelos relacionales de datos y en la sintaxis de las sentencias SQL fundamentales (INSERT, UPDATE, SELECT). Esto permitirá registrar estadísticas en tiempo real durante el combate, actualizar récords globales y recuperar el historial de partidas para mostrarlo en pantalla. 
# 2  DESCRIPCIÓN DE LA PROPUESTA. 
## 2.1 Jugabilidad general
El núcleo del videojuego se basará en un sistema de combate de reacción y gestión estricta de recursos. A diferencia de los juegos de acción convencionales, el jugador no podrá atacar de forma ininterrumpida; cada acción ofensiva o defensiva consumirá una porción de la barra de estamina. Si esta energía se agota, el personaje quedará en un estado de fatiga y vulnerabilidad temporal hasta que se regenere. El desafío principal consistirá en analizar los patrones de movimiento del enemigo, administrar la estamina con estrategia y ejecutar ataques o evasiones en el momento exacto. 
## 2.2 Controles
El juego se controlará de forma exclusiva mediante el uso combinado de teclado y mouse para maximizar la precisión durante el combate: 
● Teclado: Se utilizarán las teclas W, A, S y D para el movimiento multidireccional del personaje en el plano bidimensional. La barra espaciadora se asignará de manera dedicada para ejecutar la acción de evasión rápida (rodar). 
● Mouse: La posición del cursor en la pantalla determinará dinámicamente la dirección hacia la cual mira el personaje. El clic izquierdo se utilizará para ejecutar el ataque cuerpo a cuerpo, mientras que el clic derecho deberá mantenerse presionado para alzar el escudo y bloquear el daño entrante. 
## 2.3 Diseño de niveles y estructura
Para asegurar la viabilidad del proyecto y enfocar los esfuerzos técnicos en las mecánicas de la programación orientada a objetos, el entorno se limitará a un diseño cerrado y estructurado en dos áreas funcionales. La partida comenzará en una habitación inicial segura (zona de tutorial), donde textos integrados orgánicamente en el escenario indicarán los controles básicos y permitirán al jugador familiarizarse con el consumo de estamina. Al avanzar a la segunda zona, el jugador ingresará a la arena de combate principal, donde quedará encerrado y se enfrentará al enemigo principal del nivel. 
## 2.4 Tácticas de trabajo 
Para garantizar el cumplimiento del alcance mínimo propuesto, el desarrollo del software se organizará metódicamente en las siguientes etapas secuenciales: 
Página 7 de 11
1. Creación del proyecto base en C# y configuración del framework MonoGame en Visual Studio. 


2. Implementación del movimiento bidimensional del jugador y su correcta vinculación con los eventos de entrada (teclado/mouse). 
3. Desarrollo de la lógica matemática para el sistema de colisiones rectangulares (AABB) y programación de las cajas de daño (hitboxes). 
4. Programación de la lógica central de combate, aplicando la gestión dinámica de variables de Vida y Stamina. 
5. Implementación de la Inteligencia Artificial del jefe mediante una máquina de estados finitos que alterne entre comportamientos (por ejemplo: Perseguir, Atacar, Recuperación). 6. Diseño y programación de la interfaz gráfica de usuario (HUD) para renderizar las barras de estado superpuestas a la cámara. 





7. Implementación de base de datos SQLite para registrar estadísticas de combate, intentos, victorias, derrotas y mejor tiempo. 
8. Integración de sprites, animaciones por fotogramas y diseño del mapa. 9. Fase final de balanceo de la dificultad técnica, pruebas de rendimiento (testing) y depuración de errores (debugging). 
Todo el código fuente del proyecto será respaldado y versionado continuamente utilizando el sistema Git junto a un repositorio remoto en GitHub. Asimismo, la planificación, asignación y seguimiento de las tareas del proyecto se gestionarán a través de un tablero virtual bajo la metodología Kanban (utilizando la herramienta Trello). 
## 2.5 Gráficos o bocetos
La imagen adjunta actúa como un boceto conceptual (mockup) con fines puramente académicos para ilustrar la perspectiva top-down y la disposición de la interfaz visual HUD en pantalla. Los recursos gráficos finales del proyecto se basarán en assets 2D de código abierto o diseños propios de estilo minimalista. Esto permitirá priorizar la claridad visual de las cajas de colisión y el combate por sobre la complejidad artística, enfocando el esfuerzo en la lógica de programación subyacente. 
Página 8 de 11
referencia hecha con IA (boceto conceptual)
Página 9 de 11
referencia hecha con IA (boceto conceptual)
# 3 APORTES 
El presente proyecto aporta una propuesta innovadora frente a los desarrollos de software de gestión tradicionales, logrando integrar los requisitos curriculares de quinto año dentro de un entorno interactivo de tiempo real. Las contribuciones académicas, técnicas y metodológicas más destacadas de este trabajo son: 
Transición de Lenguaje y Aprendizaje Autónomo: El proyecto demuestra la capacidad de extrapolar los fundamentos de la Programación Orientada a Objetos (POO) aprendidos en Java hacia el ecosistema de C#. Además, el uso de un framework de bajo nivel como MonoGame obliga a programar directamente el ciclo de vida de la aplicación (Game Loop) y la renderización gráfica, sin depender de motores visuales que automaticen el trabajo. 
POO Aplicada a Entornos Dinámicos: Aporta un caso práctico de arquitectura modular y escalable. La creación de las distintas entidades del juego (jugador, jefe final, ataques) requerirá una aplicación intensiva de herencia, encapsulamiento y polimorfismo, permitiendo redefinir comportamientos lógicos y visuales de forma eficiente a 60 cuadros por segundo. 
Integración Práctica de Bases de Datos: Cumpliendo con las exigencias de la materia, el proyecto trasciende el uso básico de bases de datos al implementar SQLite y el conector ADO.NET para gestionar estados complejos de una partida. Esto demostrará el dominio en la ejecución de sentencias SQL nativas para registrar el progreso local, estadísticas de combate y rendimiento del usuario. 
Lógica Matemática y Máquinas de Estados: Aporta soluciones formales de ingeniería de software a problemas lógicos. Por un lado, se implementará un algoritmo matemático propio para la detección precisa de colisiones bidimensionales (AABB). Por otro lado, la Inteligencia 
Página 10 de 11
Artificial del enemigo se estructurará mediante Máquinas de Estados Finitos (FSM), garantizando un código limpio y libre del uso excesivo de condicionales anidados. 
APROBACIÓN 
Firma: 
Aclaración: 
Fecha: 
Página 11 de 11
