# Propuesta de Proyecto: Mini Souls 2D

**Área:** Laboratorio y Programación
**Año:** 5to año
**Escuela:** Escuela Técnica Nº 35 D.E. 18 Ing. Eduardo Latzina (Automotores Computación)
**Fecha:** 29/6/2026
**Integrantes:** Santiago Llarull

---

## 1. INTRODUCCIÓN

El presente proyecto propone un videojuego de combate táctico en 2D para PC, utilizando una perspectiva *top-down* (vista superior). El jugador controlará a un personaje dentro de una arena cerrada, con el objetivo principal de enfrentar y derrotar a un enemigo tipo Jefe (Boss).

La jugabilidad se centrará en la administración estratégica de recursos limitados, principalmente la vida y la estamina, obligando al jugador a decidir con precisión cuándo atacar, bloquear o esquivar. La experiencia está fuertemente inspirada en la filosofía de los juegos *soulslike*: cada error es penalizado de forma estricta, por lo que la victoria no depende de atacar sin parar, sino de la toma de decisiones bajo presión y el aprendizaje progresivo de los patrones del enemigo.

### 1.1 Objetivo
El objetivo del trabajo final es desarrollar un videojuego de acción y combate en 2D para PC, utilizando una perspectiva *top-down* (vista cenital o desde arriba, que permite visualizar el escenario completo y controlar al personaje en un plano bidimensional con movimiento en cuatro direcciones). El juego estará inspirado en la filosofía de diseño de títulos de alta dificultad como *Dark Souls*, caracterizados por un sistema de combate táctico y pausado donde cada acción del jugador conlleva un riesgo y el error es fuertemente penalizado. 

El enfoque principal radicará en la implementación de mecánicas de combate cuerpo a cuerpo, bloqueo con escudo y evasión mediante giros (rodar), todas supeditadas a la gestión estratégica de una barra de estamina (energía limitada que se consume con cada movimiento del personaje y se regenera con el tiempo). Este videojuego será programado en el lenguaje C# (versión 14) utilizando el framework MonoGame en su versión 3.8.4.1, dentro del entorno de desarrollo Visual Studio en su versión 18.7.2.

### 1.2 Alcance

#### 1.2.1 Alcance mínimo
* Implementar un personaje jugable con mecánicas completas de movimiento bidimensional, ataque cuerpo a cuerpo, bloqueo con escudo y evasión (rodar).
* Desarrollar un sistema de gestión de Estamina (energía) que se consuma con cada acción y se regenere progresivamente.
* Diseñar un entorno jugable cerrado dividido en dos zonas: una habitación introductoria (tutorial de controles) y una arena de combate.
* Implementar un enemigo tipo Jefe (Boss) con una Inteligencia Artificial básica y patrones de ataque definidos.
* Implementar un sistema de detección de colisiones rectangulares (Hitboxes/AABB) para calcular el daño.
* Diseñar una interfaz de usuario (HUD) superpuesta que muestre las barras de vida y estamina del jugador en tiempo real.
* Incluir gráficos 2D funcionales y un menú principal básico (Inicio, Salir).
* Definir condiciones de victoria y derrota: La victoria se alcanzará cuando el jugador logre reducir a cero los puntos de vida del enemigo principal (Jefe). La derrota se activará si los puntos de vida del jugador llegan a cero, lo que obligará a reiniciar el nivel desde el principio.
* Implementar una base de datos SQL local para registrar estadísticas de combate, intentos, victorias, derrotas, tiempo de partida y rendimiento del jugador.

#### 1.2.2 Alcance deseado
* Implementar una segunda clase de personaje jugable que le permita lanzar ataques a distancia.
* Añadir un enemigo menor adicional antes de la arena del jefe.
* Incorporar efectos de sonido para los ataques, bloqueos y daño recibido, además de música de ambiente.
* Implementar la mecánica de "cuadros de invulnerabilidad" (*i-frames*) durante la animación de rodar.
* Agregar pociones de curación (Estus/Vida).
* Recrear el tutorial o primera mazmorra del *Dark Souls* original.

### 1.3 Base de Datos
Para cumplir con los requerimientos técnicos y curriculares del proyecto, el videojuego integrará un sistema de persistencia local mediante el motor de base de datos relacional **SQLite**. Al tratarse de un desarrollo para PC que no requiere arquitectura servidor-cliente, SQLite proporciona una solución ligera, embebida y eficiente que se almacena en un único archivo junto al ejecutable del juego. La conexión entre el código fuente en C# (MonoGame) y el motor de base de datos se realizará de forma nativa mediante la librería correspondiente para el entorno de .NET (como `System.Data.SQLite`), utilizando la tecnología ADO.NET para gestionar la apertura de conexiones, la ejecución de comandos y la lectura de los datos encapsulados.

En cuanto a la estructura tentativa del modelo de datos, el sistema contará con dos tablas principales:
* **Historial_Partidas:** Registrará el resultado y métricas de cada intento. Campos: `id_partida` (INTEGER, PK, Auto), `fecha_partida`, `resultado`, `tiempo_combate`, `daño_causado`, `daño_recibido`, `cantidad_ataques`, `cantidad_bloqueos` y `cantidad_evasiones`.
* **Estadisticas_Globales:** Almacenará récords y progreso acumulado. Campos: `id_usuario` (INTEGER, PK), `total_intentos`, `total_victorias`, `total_derrotas` y `mejor_tiempo_victoria`.

El flujo del juego interactuará con la base de datos mediante sentencias SQL en tres momentos clave:
1. Al finalizar una partida (inserción de métricas: `INSERT INTO Historial_Partidas...`).
2. Tras registrar el historial, evaluando tiempos y actualizando récords (`UPDATE Estadisticas_Globales...`).
3. Para recuperar datos históricos en el menú principal (`SELECT COUNT(*), AVG(tiempo_combate)...`).

### 1.4 Temas a investigar

* **Bibliotecas y Frameworks Específicos:**
  * **MonoGame:** Arquitectura central (Game Loop: Update y Draw), renderización de texturas 2D, manejo de eventos de entrada y lógica matemática para detección de colisiones (AABB).
* **Herramientas de Desarrollo y Despliegue:**
  * **Software Tiled:** Creación, estructuración y exportación de mapas top-down en 2D.
  * **Entornos de Desarrollo:** Manejo de Visual Studio, depuración (debugging) y optimización en C#.
* **Assets para el Proyecto:**
  * **Gráficos y Sprites:** Bancos de recursos, sprites y spritesheets 2D.
  * **Animaciones y Máquinas de Estados:** Gestión de animaciones (movimiento, ataque, bloqueo, rodar) vinculadas a estados lógicos mediante herencia y polimorfismo.
* **Música y Efectos Sonoros:**
  * **Bancos de Sonido:** Efectos sonoros y pistas libres de derechos.
  * **Integración:** Control dinámico de reproducción mediante clases nativas de audio de MonoGame.
* **Diseño de la Interfaz de Usuario (UI):**
  * **HUD:** Posicionamiento de elementos superpuestos y barras de estado dinámicas.
* **Gestión de Base de Datos:**
  * **Motor SQLite & ADO.NET:** Conexión segura, diseño relacional de datos y sintaxis de sentencias SQL fundamentales.

---

## 2. DESCRIPCIÓN DE LA PROPUESTA

### 2.1 Jugabilidad general
El núcleo del videojuego se basará en un sistema de combate de reacción y gestión estricta de recursos. A diferencia de los juegos de acción convencionales, el jugador no podrá atacar de forma ininterrumpida; cada acción ofensiva o defensiva consumirá una porción de la barra de estamina. Si esta energía se agota, el personaje quedará en un estado de fatiga y vulnerabilidad temporal hasta que se regenere. El desafío principal consistirá en analizar los patrones de movimiento del enemigo, administrar la estamina con estrategia y ejecutar ataques o evasiones en el momento exacto.

### 2.2 Controles
El juego se controlará de forma exclusiva mediante el uso combinado de teclado y mouse para maximizar la precisión:
* **Teclado:** Teclas `W`, `A`, `S` y `D` para el movimiento multidireccional. La `Barra Espaciadora` se asignará para ejecutar la acción de evasión rápida (rodar).
* **Mouse:** La posición del cursor determinará la dirección a la que mira el personaje. `Clic Izquierdo` para atacar, y mantener presionado el `Clic Derecho` para alzar el escudo y bloquear.

### 2.3 Diseño de niveles y estructura
El entorno se limitará a un diseño cerrado y estructurado en dos áreas funcionales. La partida comenzará en una habitación inicial segura (zona de tutorial), donde textos integrados en el escenario indicarán los controles básicos. Al avanzar a la segunda zona, el jugador ingresará a la arena de combate principal, donde quedará encerrado y se enfrentará al enemigo principal del nivel.

### 2.4 Tácticas de trabajo
1. Creación del proyecto base en C# y configuración del framework MonoGame en Visual Studio.
2. Implementación del movimiento bidimensional del jugador y eventos de entrada.
3. Desarrollo del sistema de colisiones rectangulares (AABB) y cajas de daño (hitboxes).
4. Programación de la lógica central de combate (gestión de Vida y Stamina).
5. Implementación de la Inteligencia Artificial del jefe (Máquina de estados finitos).
6. Diseño y programación de la interfaz gráfica de usuario (HUD).
7. Implementación de base de datos SQLite para registrar estadísticas.
8. Integración de sprites, animaciones por fotogramas y diseño del mapa.
9. Fase final de balanceo, pruebas de rendimiento y depuración de errores.

Todo el código fuente será versionado utilizando **Git** y **GitHub**. La planificación de tareas se gestionará mediante la metodología Kanban (usando **Trello**).

### 2.5 Gráficos o bocetos
Las siguientes imágenes actúan como bocetos conceptuales (*mockups*) con fines puramente académicos para ilustrar la perspectiva *top-down* y la disposición de la interfaz visual HUD en pantalla. Los recursos gráficos finales se basarán en assets 2D de código abierto o diseños minimalistas.

![Boceto conceptual 1 - Referencia hecha con IA]
<img width="639" height="639" alt="image" src="https://github.com/user-attachments/assets/aa80d513-a960-4a8d-bef3-00763b73758d" />



![Boceto conceptual 2 - Referencia de jefe y arena]
<img width="637" height="346" alt="image" src="https://github.com/user-attachments/assets/65524d94-89ab-4aa7-a7b6-408bdb7e6189" />


---

## 3. APORTES

El presente proyecto aporta una propuesta innovadora frente a los desarrollos de software de gestión tradicionales, logrando integrar los requisitos curriculares de quinto año dentro de un entorno interactivo de tiempo real. Las contribuciones académicas, técnicas y metodológicas más destacadas son:

* **Transición de Lenguaje y Aprendizaje Autónomo:** Demuestra la capacidad de extrapolar los fundamentos de la Programación Orientada a Objetos (POO) aprendidos en Java hacia el ecosistema de C#. El uso de MonoGame obliga a programar directamente el ciclo de vida de la aplicación (*Game Loop*) y la renderización gráfica.
* **POO Aplicada a Entornos Dinámicos:** Aporta un caso práctico de arquitectura modular y escalable. La creación de entidades requerirá una aplicación intensiva de herencia, encapsulamiento y polimorfismo, redefiniendo comportamientos lógicos y visuales a 60 cuadros por segundo.
* **Integración Práctica de Bases de Datos:** Trasciende el uso básico de bases de datos al implementar SQLite y ADO.NET para gestionar estados complejos, demostrando el dominio en la ejecución de sentencias SQL nativas.
* **Lógica Matemática y Máquinas de Estados:** Aporta soluciones formales de ingeniería de software a problemas lógicos, utilizando algoritmos propios para colisiones (AABB) y Máquinas de Estados Finitos (FSM) para la Inteligencia Artificial.