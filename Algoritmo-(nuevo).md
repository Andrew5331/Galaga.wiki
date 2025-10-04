# Algoritmo Central: Autómata Finito Determinista (AFD)

## Contexto: ¿Qué es el algoritmo?

**Nombre:** Autómata Finito Determinista (AFD)

Un autómata finito es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.  
En el videojuego **GALAGA**, este algoritmo controla el comportamiento de los enemigos (naves alienígenas), gestionando sus transiciones entre estados de **formación**, **ataque** y **retorno**, evitando comportamientos aleatorios descontrolados.

---

## 🧮Complejidad

- Tiempo → **O(1)** (evaluación constante de transiciones)
- Espacio → **O(n·m)**  
  n = número de estados  
  m = número de transiciones posibles

---

## 🧠 Clasificación del algoritmo

- En teoría de autómatas → **Autómata Finito Determinista (AFD)**
- En algoritmos → **Control por estados / Máquina de estados finitos**
- Según naturaleza → **Cualitativo** (describe reglas lógicas, no cálculos numéricos)
- Según aplicación → **Computacional** (implementado en videojuegos o sistemas)

---

## 🎮 Aplicación en el proyecto

El AFD controla la lógica de **movimiento y ataque de los enemigos**.  
Cada enemigo pasa por tres estados principales:

- **Formación** → los enemigos se mueven lateralmente (izquierda a derecha).  
  Transición: puede pasar a **Atacando** de forma aleatoria.

- **Atacando** → el enemigo desciende, dispara y realiza un recorrido de ataque.  
  Transición: pasa a **Regresando** cuando termina el recorrido.

- **Regresando** → el enemigo asciende de nuevo hacia su posición original.  
  Transición: vuelve a **Formación** al alcanzar su punto inicial.

**Justificación:**  
El AFD ordena los patrones de ataque, generando comportamientos coordinados y dinámicos, simulando una IA estructurada.

---

## 🧪 Pseudocódigo

```python
Estado = "FORMACION"

while juego_activo:
    # Estado: Formación
    if Estado == "FORMACION":
        mover_enemigo_lateralmente()
        if probabilidad(aleatoria) > 0.95:
            Estado = "ATACANDO"

    # Estado: Atacando
    elif Estado == "ATACANDO":
        descender_y_disparar()
        if recorrido_completado():
            Estado = "REGRESANDO"

    # Estado: Regresando
    elif Estado == "REGRESANDO":
        ascender_hacia_formacion()
        if posicion_inicial_alcanzada():
            Estado = "FORMACION"
```

---

## 🔄 Entradas y Salidas

- **Entrada:**  
  - Generación aleatoria de ataque  
  - Fin del recorrido  
  - Retorno a la posición inicial  

- **Salida:**  
  - Cambio de estado del enemigo  
    “Formación” → “Atacando” → “Regresando” → “Formación”

---

## 🔄 Diagrama de Estados (Mermaid.js)

```mermaid
stateDiagram-v2
    [*] --> FORMACION
    FORMACION --> ATACANDO: probabilidad_aleatoria > 0.95
    ATACANDO --> REGRESANDO: recorrido_completado
    REGRESANDO --> FORMACION: posicion_inicial_alcanzada
```

---