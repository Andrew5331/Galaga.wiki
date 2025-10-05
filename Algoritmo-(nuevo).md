<html>
<body>
<!--StartFragment--><h1 data-start="384" data-end="439">Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<hr data-start="441" data-end="444">
<h2 data-start="446" data-end="480">Contexto: ¿Qué es el algoritmo?</h2>
<p data-start="482" data-end="528"><strong data-start="482" data-end="493">Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<p data-start="530" data-end="675">Un <strong data-start="533" data-end="552">autómata finito</strong> es un modelo matemático utilizado en computación para representar sistemas que cambian de estado según entradas o eventos.</p>
<p data-start="677" data-end="945">En el videojuego <strong data-start="694" data-end="704">GALAGA</strong>, este algoritmo controla el comportamiento de los <strong data-start="755" data-end="787">enemigos (naves alienígenas)</strong>, gestionando sus transiciones entre los estados <strong data-start="836" data-end="849">Formación</strong>, <strong data-start="851" data-end="863">Atacando</strong>, <strong data-start="865" data-end="879">Regresando</strong> y <strong data-start="882" data-end="892">Muerto</strong>, evitando comportamientos aleatorios descontrolados.</p>
<hr data-start="947" data-end="950">
<h2 data-start="952" data-end="966">Complejidad</h2>
<p data-start="968" data-end="1049"><strong data-start="968" data-end="979">Tiempo:</strong> <code data-start="980" data-end="986">O(1)</code> (evaluación constante de transiciones)<br data-start="1025" data-end="1028">
<strong data-start="1028" data-end="1040">Espacio:</strong> <code data-start="1041" data-end="1049">O(n·m)</code></p>
<p data-start="1051" data-end="1057">Donde:</p>
<ul data-start="1058" data-end="1125">
<li data-start="1058" data-end="1085">
<p data-start="1060" data-end="1085"><code data-start="1060" data-end="1063">n</code> = número de estados</p>
</li>
<li data-start="1086" data-end="1125">
<p data-start="1088" data-end="1125"><code data-start="1088" data-end="1091">m</code> = número de transiciones posibles</p>
</li>
</ul>
<hr data-start="1127" data-end="1130">
<h2 data-start="1132" data-end="1159">Clasificación y utilidad</h2>
<ul data-start="1161" data-end="1442">
<li data-start="1161" data-end="1236">
<p data-start="1163" data-end="1236"><strong data-start="1163" data-end="1185">Tipo de algoritmo:</strong> Máquina de estados finitos / Control por estados</p>
</li>
<li data-start="1237" data-end="1315">
<p data-start="1239" data-end="1315"><strong data-start="1239" data-end="1254">Naturaleza:</strong> Cualitativo (define reglas lógicas, no cálculos numéricos)</p>
</li>
<li data-start="1316" data-end="1360">
<p data-start="1318" data-end="1360"><strong data-start="1318" data-end="1338">Dominio teórico:</strong> Teoría de autómatas</p>
</li>
<li data-start="1361" data-end="1442">
<p data-start="1363" data-end="1442"><strong data-start="1363" data-end="1378">Aplicación:</strong> Computacional (IA en videojuegos, sistemas dinámicos, robótica)</p>
</li>
</ul>
<p data-start="1444" data-end="1600"><strong data-start="1444" data-end="1465">Utilidad general:</strong><br data-start="1465" data-end="1468">
El AFD sirve para modelar sistemas con comportamiento dinámico, donde las acciones dependen del estado actual y de eventos externos.</p>
<p data-start="1602" data-end="1615"><strong data-start="1602" data-end="1615">Ejemplos:</strong></p>
<ul data-start="1616" data-end="1733">
<li data-start="1616" data-end="1649">
<p data-start="1618" data-end="1649">IA de enemigos en videojuegos</p>
</li>
<li data-start="1650" data-end="1681">
<p data-start="1652" data-end="1681">Flujos de pantallas o menús</p>
</li>
<li data-start="1682" data-end="1703">
<p data-start="1684" data-end="1703">Control de robots</p>
</li>
<li data-start="1704" data-end="1733">
<p data-start="1706" data-end="1733">Sistemas de autenticación</p>
</li>
</ul>
<hr data-start="1735" data-end="1738">
<h2 data-start="1740" data-end="1768">Aplicación en el proyecto</h2>
<h3 data-start="1770" data-end="1806">Recordatorio del Proyecto GALAGA</h3>
<p data-start="1808" data-end="2087">El proyecto <strong data-start="1820" data-end="1830">GALAGA</strong> busca modelar un sistema interactivo con estructuras de datos que representen entidades del juego (enemigos, disparos, jugador).<br data-start="1959" data-end="1962">
En este corte se integra un <strong data-start="1990" data-end="2011">algoritmo central</strong> que define la lógica de comportamiento de los enemigos mediante un <strong data-start="2079" data-end="2086">AFD</strong>.</p>
<hr data-start="2089" data-end="2092">
<h2 data-start="2094" data-end="2119">Descripción de estados</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Estado | Descripción | Transición
-- | -- | --
Formación | Los enemigos se mueven lateralmente (izquierda a derecha). | Puede pasar a Atacando de forma aleatoria.
Atacando | El enemigo desciende, dispara y realiza un recorrido de ataque. | Pasa a Regresando al finalizar el recorrido.
Regresando | El enemigo asciende hacia su posición inicial. | Vuelve a Formación al llegar a su punto de inicio.
Muerto | El enemigo es impactado por el jugador. | Es eliminado del juego o removido de la lista activa.

</div></div>
<hr data-start="2701" data-end="2704">
<h2 data-start="2706" data-end="2722">Justificación</h2>
<p data-start="2724" data-end="2896">El <strong data-start="2727" data-end="2734">AFD</strong> permite controlar los estados y transiciones de forma <strong data-start="2789" data-end="2825">simple, eficiente y determinista</strong>, asegurando comportamientos coherentes y predecibles dentro del juego.</p>
<hr data-start="2898" data-end="2901">
<h2 data-start="2903" data-end="2918">Pseudocódigo</h2>
<pre class="overflow-visible!" data-start="2920" data-end="3784"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>Estado = </span><span><span class="hljs-string">"FORMACION"</span></span><span>

</span><span><span class="hljs-keyword">while</span></span><span> juego_activo:
    </span><span><span class="hljs-comment"># Estado: Formacion</span></span><span>
    </span><span><span class="hljs-keyword">if</span></span><span> Estado == </span><span><span class="hljs-string">"FORMACION"</span></span><span>:
        mover_enemigo_lateralmente()
        </span><span><span class="hljs-keyword">if</span></span><span> probabilidad_aleatoria() &gt; </span><span><span class="hljs-number">0.95</span></span><span>:
            Estado = </span><span><span class="hljs-string">"ATACANDO"</span></span><span>
        </span><span><span class="hljs-keyword">elif</span></span><span> impacto_jugador():
            Estado = </span><span><span class="hljs-string">"MUERTO"</span></span><span>

    </span><span><span class="hljs-comment"># Estado: Atacando</span></span><span>
    </span><span><span class="hljs-keyword">elif</span></span><span> Estado == </span><span><span class="hljs-string">"ATACANDO"</span></span><span>:
        descender_y_disparar()
        </span><span><span class="hljs-keyword">if</span></span><span> recorrido_completado():
            Estado = </span><span><span class="hljs-string">"REGRESANDO"</span></span><span>
        </span><span><span class="hljs-keyword">elif</span></span><span> impacto_jugador():
            Estado = </span><span><span class="hljs-string">"MUERTO"</span></span><span>

    </span><span><span class="hljs-comment"># Estado: Regresando</span></span><span>
    </span><span><span class="hljs-keyword">elif</span></span><span> Estado == </span><span><span class="hljs-string">"REGRESANDO"</span></span><span>:
        ascender_hacia_formacion()
        </span><span><span class="hljs-keyword">if</span></span><span> posicion_inicial_alcanzada():
            Estado = </span><span><span class="hljs-string">"FORMACION"</span></span><span>
        </span><span><span class="hljs-keyword">elif</span></span><span> impacto_jugador():
            Estado = </span><span><span class="hljs-string">"MUERTO"</span></span><span>

    </span><span><span class="hljs-comment"># Estado: Muerto</span></span><span>
    </span><span><span class="hljs-keyword">elif</span></span><span> Estado == </span><span><span class="hljs-string">"MUERTO"</span></span><span>:
        reproducir_animacion_explosion()
        eliminar_enemigo()
        </span><span><span class="hljs-keyword">break</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3786" data-end="3789">
<h2 data-start="3791" data-end="3812">Entradas y Salidas</h2>
<h3 data-start="3814" data-end="3826">Entradas</h3>
<ul data-start="3827" data-end="3941">
<li data-start="3827" data-end="3861">
<p data-start="3829" data-end="3861">Generación aleatoria de ataque</p>
</li>
<li data-start="3862" data-end="3883">
<p data-start="3864" data-end="3883">Fin del recorrido</p>
</li>
<li data-start="3884" data-end="3917">
<p data-start="3886" data-end="3917">Retorno a la posición inicial</p>
</li>
<li data-start="3918" data-end="3941">
<p data-start="3920" data-end="3941">Impacto del jugador</p>
</li>
</ul>
<h3 data-start="3943" data-end="3954">Salidas</h3>
<ul data-start="3955" data-end="4104">
<li data-start="3955" data-end="3987">
<p data-start="3957" data-end="3987">Cambio de estado del enemigo</p>
</li>
<li data-start="3988" data-end="4104">
<p data-start="3990" data-end="4104">Secuencia de transición:<br data-start="4014" data-end="4017">
<code data-start="4019" data-end="4066">Formación → Atacando → Regresando → Formación</code><br data-start="4066" data-end="4069">
o<br data-start="4072" data-end="4075">
<code data-start="4077" data-end="4104">Cualquier estado → Muerto</code></p>
</li>
</ul>
<hr data-start="4106" data-end="4109">
<h2 data-start="4111" data-end="4146">Diagrama de Estados (Mermaid.js)</h2>
<pre class="overflow-visible!" data-start="4148" data-end="4534"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>stateDiagram-v2
    [*] --&gt; FORMACION

    FORMACION --&gt; ATACANDO: probabilidad_aleatoria &gt; 0.95
    ATACANDO --&gt; REGRESANDO: recorrido_completado
    REGRESANDO --&gt; FORMACION: posicion_inicial_alcanzada

    FORMACION --&gt; MUERTO: impacto_jugador
    ATACANDO --&gt; MUERTO: impacto_jugador
    REGRESANDO --&gt; MUERTO: impacto_jugador

    MUERTO --&gt; [*]: eliminado_del_juego
</span></code></div></div></pre>
<hr data-start="4536" data-end="4539">
<h2 data-start="4541" data-end="4554">Conclusión</h2>
<p data-start="4556" data-end="4871">El <strong data-start="4559" data-end="4597">Autómata Finito Determinista (AFD)</strong> estructura el comportamiento de los enemigos de forma <strong data-start="4652" data-end="4690">controlada, eficiente y predecible</strong>.<br data-start="4691" data-end="4694">
Gracias a su naturaleza <strong data-start="4718" data-end="4734">determinista</strong>, evita comportamientos aleatorios y mejora la coherencia del sistema, fortaleciendo la <strong data-start="4822" data-end="4837">jugabilidad</strong> y <strong data-start="4840" data-end="4855">estabilidad</strong> del videojuego.</p><!--EndFragment-->
</body>
</html>