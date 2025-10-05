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
<h2>🧠 Clasificación del algoritmo</h2>
<ul>
<li>
<p><strong>Tipo de algoritmo:</strong> Máquina de estados finitos / Control por estados</p>
</li>
<li>
<p><strong>Naturaleza:</strong> Cualitativo (describe reglas lógicas, no cálculos numéricos)</p>
</li>
<li>
<p><strong>Dominio teórico:</strong> Teoría de autómatas</p>
</li>
<li>
<p><strong>Aplicación:</strong> Computacional (IA en videojuegos, sistemas dinámicos, robots)</p>
</li>
</ul>
<hr>
<h2>🎮 Aplicación en el proyecto</h2>
<p><strong>Recordatorio del Proyecto GALAGA:</strong><br>
El proyecto busca modelar un sistema interactivo con estructuras de datos que representen entidades del juego (enemigos, disparos, jugador).<br>
El AFD define la lógica que regula el comportamiento de los enemigos, controlando sus <strong>transiciones de estado</strong> y <strong>reacciones ante eventos</strong> (por ejemplo, ataques, impactos o movimientos).</p>
<p><strong>Descripción de los estados:</strong></p>
<ul>
<li>
<p><strong>Formación:</strong> los enemigos se mueven lateralmente (izquierda a derecha).<br>
→ Transición: puede pasar a <strong>Atacando</strong> de forma aleatoria.</p>
</li>
<li>
<p><strong>Atacando:</strong> el enemigo desciende, dispara y realiza un recorrido de ataque.<br>
→ Transición: pasa a <strong>Regresando</strong> al finalizar el recorrido.</p>
</li>
<li>
<p><strong>Regresando:</strong> el enemigo asciende hacia su posición inicial.<br>
→ Transición: vuelve a <strong>Formación</strong> al llegar a su punto de inicio.</p>
</li>
<li>
<p><strong>Muerto:</strong> el enemigo es impactado por el jugador.<br>
→ Transición: eliminado del juego o removido de la lista activa.</p>
</li>
</ul>
<hr>
<h2>💡 Justificación</h2>
<p>El AFD permite <strong>controlar estados y transiciones de forma simple, eficiente y determinista</strong>, asegurando comportamientos <strong>coherentes y predecibles</strong> dentro del juego.<br>
De esta forma, los enemigos siguen patrones lógicos de movimiento y reacción, simulando una <strong>IA estructurada y controlada</strong>.</p>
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
<ul>
<li>
<p><strong>Entrada:</strong></p>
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
</li>
<li>
<p><strong>Salida:</strong></p>
<ul>
<li>
<p>Cambio de estado del enemigo<br>
“Formación” → “Atacando” → “Regresando” → “Formación”<br>
o “Cualquier estado” → “Muerto”</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🧩 Diagrama de Estados (Mermaid.js)</h2>
<pre><code class="language-mermaid">stateDiagram-v2
    [*] --&gt; FORMACION

    FORMACION --&gt; ATACANDO: probabilidad_aleatoria &gt; 0.95
    ATACANDO --&gt; REGRESANDO: recorrido_completado
    REGRESANDO --&gt; FORMACION: posicion_inicial_alcanzada

    %% Evento de muerte del enemigo
    FORMACION --&gt; MUERTO: impacto_jugador
    ATACANDO --&gt; MUERTO: impacto_jugador
    REGRESANDO --&gt; MUERTO: impacto_jugador

    MUERTO --&gt; [*]: eliminado_del_juego
</code></pre>
<hr>
<h2>✅ Conclusión</h2>
<p>El <strong>Autómata Finito Determinista (AFD)</strong> permite representar de forma estructurada el comportamiento de los enemigos en <em>GALAGA</em>, brindando una IA controlada, coherente y sin aleatoriedad caótica.<br>
Este enfoque mejora la jugabilidad, la previsibilidad de los ataques y la estabilidad general del sistema.</p>
<hr>
<h2>📂 Navegación Wiki</h2>
<ul>
<li>
<p>[[Problema]]</p>
</li>
<li>
<p>[[Solucion]]</p>
</li>
<li>
<p>[[Estructuras]]</p>
</li>
<li>
<p>[[Complejidad]]</p>
</li>
<li>
<p>[[Instrucciones]]</p>
</li>
<li>
<p>[[Algoritmo]]</p>
</li>
</ul>
<hr>
</body>
</html>
