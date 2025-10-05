Algoritmo Central: Autómata Finito Determinista (AFD)
Contexto: ¿Qué es el algoritmo?

Nombre: Autómata Finito Determinista (AFD)

Un autómata finito es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.
En el videojuego GALAGA, este algoritmo controla el comportamiento de los enemigos (naves alienígenas), gestionando sus transiciones entre estados de Formacion, Atacando, Regresando y Muerto, evitando comportamientos aleatorios descontrolados.

Complejidad

Tiempo -> O(1) (evaluación constante de transiciones)

Espacio -> O(n·m)
n = número de estados
m = número de transiciones posibles

Clasificación y utilidad

Tipo de algoritmo: Máquina de estados finitos / Control por estados

Naturaleza: Cualitativo (define reglas lógicas, no cálculos numéricos)

Dominio teórico: Teoría de autómatas

Aplicación: Computacional (IA en videojuegos, sistemas dinámicos, robots)

Utilidad general:
El AFD sirve para modelar sistemas con comportamiento dinámico, donde las acciones dependen del estado actual y de eventos externos. Ejemplos: IA de enemigos, flujos de pantallas, control de robots o sistemas de autenticación.

Aplicación en el proyecto

Recordatorio del Proyecto 1:
El proyecto GALAGA busca modelar un sistema interactivo con estructuras de datos para representar entidades del juego (enemigos, disparos, jugador). En este corte se integra un algoritmo central que define la lógica de comportamiento de los enemigos mediante un AFD.

Descripción de estados:

Formacion -> los enemigos se mueven lateralmente (izquierda a derecha).
Transición: puede pasar a Atacando de forma aleatoria.

Atacando -> el enemigo desciende, dispara y realiza un recorrido de ataque.
Transición: pasa a Regresando al finalizar el recorrido.

Regresando -> el enemigo asciende hacia su posición inicial.
Transición: vuelve a Formacion al llegar a su punto de inicio.

Muerto -> el enemigo es impactado por el jugador.
Transición: eliminado del juego o removido de la lista activa.

Justificación:
El AFD permite controlar estados y transiciones de forma simple, eficiente y determinista, asegurando comportamientos coherentes y predecibles dentro del juego.

Pseudocódigo
Estado = "FORMACION"

while juego_activo:
    # Estado: Formacion
    if Estado == "FORMACION":
        mover_enemigo_lateralmente()
        if probabilidad_aleatoria() > 0.95:
            Estado = "ATACANDO"
        elif impacto_jugador():
            Estado = "MUERTO"

    # Estado: Atacando
    elif Estado == "ATACANDO":
        descender_y_disparar()
        if recorrido_completado():
            Estado = "REGRESANDO"
        elif impacto_jugador():
            Estado = "MUERTO"

    # Estado: Regresando
    elif Estado == "REGRESANDO":
        ascender_hacia_formacion()
        if posicion_inicial_alcanzada():
            Estado = "FORMACION"
        elif impacto_jugador():
            Estado = "MUERTO"

    # Estado: Muerto
    elif Estado == "MUERTO":
        reproducir_animacion_explosion()
        eliminar_enemigo()
        break

Caso de prueba

Entrada:

probabilidad_aleatoria = 0.97

recorrido_completado = True

impacto_jugador = True

posicion_inicial_alcanzada = True

Salida esperada:

Cambio de estado del enemigo
“Formacion” -> “Atacando” -> “Regresando” -> “Formacion”
o “Cualquier estado” -> “Muerto” (por impacto del jugador)

Complejidad del pseudocódigo

Tiempo -> O(1): evaluación constante de condiciones en cada iteración.

Espacio -> O(n): depende del número de enemigos activos (un estado por enemigo).

Diagrama de Estados (Mermaid.js)
stateDiagram-v2
    [*] --> FORMACION

    FORMACION --> ATACANDO: probabilidad_aleatoria > 0.95
    ATACANDO --> REGRESANDO: recorrido_completado
    REGRESANDO --> FORMACION: posicion_inicial_alcanzada

    %% Evento de muerte del enemigo
    FORMACION --> MUERTO: impacto_jugador
    ATACANDO --> MUERTO: impacto_jugador
    REGRESANDO --> MUERTO: impacto_jugador

    MUERTO --> [*]: eliminado_del_juego