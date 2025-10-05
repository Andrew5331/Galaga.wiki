<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Algoritmo Central: AFD</title>

  <!-- Mermaid.js CDN -->
  <script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: true });
  </script>

  <style>
    body {
      background-color: #0d1117;
      color: #e6edf3;
      font-family: "Segoe UI", sans-serif;
      line-height: 1.6;
      margin: 40px;
    }
    h1, h2 {
      color: #58a6ff;
    }
    hr {
      border: 1px solid #30363d;
      margin: 25px 0;
    }
    code, pre {
      background: #161b22;
      color: #79c0ff;
      padding: 10px;
      border-radius: 8px;
      display: block;
      overflow-x: auto;
    }
    .mermaid {
      background: #161b22;
      border-radius: 8px;
      padding: 15px;
    }
  </style>
</head>

<body>

<hr>
<h1>🧩 Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<hr>

<h2>⚙️ Contexto: ¿Qué es el algoritmo?</h2>
<p><strong>Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<p>
Un <strong>autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.<br>
En el videojuego <strong>GALAGA</strong>, este algoritmo <strong>controla el comportamiento de los enemigos (naves alienígenas)</strong>, gestionando sus transiciones entre los estados de 
<strong>Formación</strong>, <strong>Atacando</strong>, <strong>Regresando</strong> y <strong>Muerto</strong>, evitando comportamientos aleatorios descontrolados.
</p>

<hr>
<h2>🧮 Complejidad</h2>

<table>
<tr><th>Tipo</th><th>Descripción</th></tr>
<tr><td>Tiempo</td><td>O(1) — Evaluación constante de transiciones</td></tr>
<tr><td>Espacio</td><td>O(n·m) — donde n es el número de estados y m el número de transiciones posibles</td></tr>
</table>

<hr>
<h2>💡 Justificación</h2>
<p>
El AFD permite <strong>controlar estados y transiciones de forma simple, eficiente y determinista</strong>, asegurando comportamientos 
<strong>coherentes y predecibles</strong> dentro del juego.
</p>

<hr>
<h2>💻 Pseudocódigo</h2>
<pre><code>Estado = "FORMACION"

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
</code></pre>

<hr>
<h2>🔄 Entradas y Salidas</h2>
<p><strong>Entradas:</strong></p>
<ul>
  <li>Generación aleatoria de ataque</li>
  <li>Fin del recorrido</li>
  <li>Retorno a la posición inicial</li>
  <li>Impacto del jugador</li>
</ul>

<p><strong>Salidas:</strong></p>
<ul>
  <li>Cambio de estado del enemigo:</li>
  <ul>
    <li><code>Formación → Atacando → Regresando → Formación</code></li>
    <li><code>Cualquier estado → Muerto</code></li>
  </ul>
</ul>

<hr>
<h2>🧭 Diagrama de Estados (Mermaid.js)</h2>

<div class="mermaid">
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
</div>

<hr>
<h2>✅ Conclusión</h2>
<p>
El <strong>Autómata Finito Determinista (AFD)</strong> estructura el comportamiento de los enemigos de manera 
<strong>controlada, eficiente y predecible</strong>.<br>
Gracias a su naturaleza determinista, <strong>evita comportamientos aleatorios</strong> y mejora la 
<strong>coherencia del sistema</strong>, fortaleciendo la jugabilidad y estabilidad del videojuego.
</p>

<hr>
</body>
</html>

