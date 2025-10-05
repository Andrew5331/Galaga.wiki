<html>
<body>
<hr>
<h1>🧩 Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<hr>
<h2>⚙️ Contexto: ¿Qué es el algoritmo?</h2>
<p><strong>Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<p>Un <strong>autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.<br>
En el videojuego <strong>GALAGA</strong>, este algoritmo <strong>controla el comportamiento de los enemigos (naves alienígenas)</strong>, gestionando sus transiciones entre los estados de <strong>Formación</strong>, <strong>Atacando</strong>, <strong>Regresando</strong> y <strong>Muerto</strong>, evitando comportamientos aleatorios descontrolados.</p>
<hr>
<h2>🧮 Complejidad</h2>

Tipo | Descripción
-- | --
Tiempo | O(1) — Evaluación constante de transiciones
Espacio | O(n·m) — donde n es el número de estados y m el número de transiciones posibles


<hr>
<h2>💡 Justificación</h2>
<p>El AFD permite <strong>controlar estados y transiciones de forma simple, eficiente y determinista</strong>, asegurando comportamientos <strong>coherentes y predecibles</strong> dentro del juego.</p>
<hr>
<h2>💻 Pseudocódigo</h2>
<pre><code class="language-python">Estado = "FORMACION"

while juego_activo:
    # Estado: Formacion
    if Estado == "FORMACION":
        mover_enemigo_lateralmente()
        if probabilidad_aleatoria() &gt; 0.95:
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
<li>
<p>Generación aleatoria de ataque</p>
</li>
<li>
<p>Fin del recorrido</p>
</li>
<li>
<p>Retorno a la posición inicial</p>
</li>
<li>
<p>Impacto del jugador</p>
</li>
</ul>
<p><strong>Salidas:</strong></p>
<ul>
<li>
<p>Cambio de estado del enemigo:</p>
<ul>
<li>
<p><code inline="">Formación → Atacando → Regresando → Formación</code></p>
</li>
<li>
<p><code inline="">Cualquier estado → Muerto</code></p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
  mermaid.initialize({ startOnLoad: true });
</script>

<!-- Diagrama de estados del AFD -->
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
</code></pre>
<hr>
<h1>
<h2>✅ Conclusión</h2>
<p>El <strong>Autómata Finito Determinista (AFD)</strong> estructura el comportamiento de los enemigos de manera <strong>controlada, eficiente y predecible</strong>.<br>
Gracias a su naturaleza determinista, <strong>evita comportamientos aleatorios</strong> y mejora la <strong>coherencia del sistema</strong>, fortaleciendo la jugabilidad y estabilidad del videojuego.</p>
<hr>
</body>
</html>
