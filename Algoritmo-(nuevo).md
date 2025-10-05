# 🧩 Algoritmo Central: Autómata Finito Determinista (AFD)

---

## ⚙️ Contexto: ¿Qué es el algoritmo?

**Nombre:** Autómata Finito Determinista (AFD)

Un **autómata finito** es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.  
En el videojuego **GALAGA**, este algoritmo **controla el comportamiento de los enemigos (naves alienígenas)**, gestionando sus transiciones entre los estados de **Formación**, **Atacando**, **Regresando** y **Muerto**, evitando comportamientos aleatorios descontrolados.

---

## 🧮 Complejidad

| Tipo | Descripción |
|------|--------------|
| Tiempo | O(1) — Evaluación constante de transiciones |
| Espacio | O(n·m) — donde n es el número de estados y m el número de transiciones posibles |

---

## 💡 Justificación

El AFD permite **controlar estados y transiciones de forma simple, eficiente y determinista**, asegurando comportamientos **coherentes y predecibles** dentro del juego.

---

## 💻 Pseudocódigo

```python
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
---
---
## 🧭 Diagrama de Estados (Mermaid.js)

```mermaid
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
