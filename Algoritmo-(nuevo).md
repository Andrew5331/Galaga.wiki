Perfecto 🔧 Entiendo el problema:
el **diagrama Mermaid.js no se renderiza** en GitHub cuando lo incrustas dentro de etiquetas HTML puras (`<html>...</html>`), porque **GitHub solo interpreta Mermaid dentro del formato Markdown**, **no dentro de bloques `<code>` ni HTML**.

Aquí tienes **la corrección exacta** para que el diagrama **sí se vea correctamente en GitHub** (ya que GitHub soporta Mermaid directamente desde 2022, pero solo en Markdown, no en HTML).

---

### ✅ Versión corregida y funcional para GitHub Wiki

Copia **todo este código** directamente:

````markdown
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
| **Tiempo** | O(1) — Evaluación constante de transiciones |
| **Espacio** | O(n·m) — donde n es el número de estados y m el número de transiciones posibles |

---

## 🧠 Clasificación del algoritmo

- **Tipo de algoritmo:** Máquina de estados finitos / Control por estados  
- **Naturaleza:** Cualitativo (describe reglas lógicas, no cálculos numéricos)  
- **Dominio teórico:** Teoría de autómatas  
- **Aplicación:** Computacional (IA en videojuegos, sistemas dinámicos, robots)

---

## 🎮 Aplicación en el proyecto

**Recordatorio del Proyecto GALAGA:**  
El proyecto busca modelar un sistema interactivo con estructuras de datos que representen entidades del juego (enemigos, disparos, jugador).  
El AFD define la lógica que regula el comportamiento de los enemigos, controlando sus **transiciones de estado** y **reacciones ante eventos** (por ejemplo, ataques, impactos o movimientos).

**Descripción de los estados:**

- **Formación:** los enemigos se mueven lateralmente (izquierda a derecha).  
  → Transición: puede pasar a **Atacando** de forma aleatoria.  

- **Atacando:** el enemigo desciende, dispara y realiza un recorrido de ataque.  
  → Transición: pasa a **Regresando** al finalizar el recorrido.  

- **Regresando:** el enemigo asciende hacia su posición inicial.  
  → Transición: vuelve a **Formación** al llegar a su punto de inicio.  

- **Muerto:** el enemigo es impactado por el jugador.  
  → Transición: eliminado del juego o removido de la lista activa.

---

## 💡 Justificación

El AFD permite **controlar estados y transiciones de forma simple, eficiente y determinista**, asegurando comportamientos **coherentes y predecibles** dentro del juego.  
De esta forma, los enemigos siguen patrones lógicos de movimiento y reacción, simulando una **IA estructurada y controlada**.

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
````

---

## 🔄 Entradas y Salidas

**Entrada:**

* Generación aleatoria de ataque
* Fin del recorrido
* Retorno a la posición inicial
* Impacto del jugador

**Salida:**

* Cambio de estado del enemigo
  “Formación” → “Atacando” → “Regresando” → “Formación”
  o “Cualquier estado” → “Muerto”

---

## 🧩 Diagrama de Estados (Mermaid.js)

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
```

---

## ✅ Conclusión

El **Autómata Finito Determinista (AFD)** permite representar de forma estructurada el comportamiento de los enemigos en *GALAGA*, brindando una IA controlada, coherente y sin aleatoriedad caótica.
Este enfoque mejora la jugabilidad, la previsibilidad de los ataques y la estabilidad general del sistema.

---

```

---


