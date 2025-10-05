<html>
<body>
<!--StartFragment--><h1 data-start="278" data-end="336">🧩 Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<h2 data-start="338" data-end="375">📘 Contexto: ¿Qué es el algoritmo?</h2>
<p data-start="377" data-end="423"><strong data-start="377" data-end="388">Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<p data-start="425" data-end="568">Un <strong data-start="428" data-end="447">autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.</p>
<p data-start="570" data-end="838">En el videojuego <strong data-start="587" data-end="597">GALAGA</strong>, este algoritmo controla el comportamiento de los <strong data-start="648" data-end="680">enemigos (naves alienígenas)</strong>, gestionando sus transiciones entre los estados <strong data-start="729" data-end="742">Formación</strong>, <strong data-start="744" data-end="756">Atacando</strong>, <strong data-start="758" data-end="772">Regresando</strong> y <strong data-start="775" data-end="785">Muerto</strong>, evitando comportamientos aleatorios descontrolados.</p>
<hr data-start="840" data-end="843">
<h2 data-start="845" data-end="862">🧮 Complejidad</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción | Fórmula
-- | -- | --
⏱️ Tiempo | Evaluación constante de transiciones | O(1)
💾 Espacio | En función de estados y transiciones | O(n·m)

</div></div>
<hr data-start="2724" data-end="2727">
<h3 data-start="2729" data-end="2749">🧩 Justificación</h3>
<p data-start="2751" data-end="2919">El <strong data-start="2754" data-end="2761">AFD</strong> permite controlar estados y transiciones de forma <strong data-start="2812" data-end="2848">simple, eficiente y determinista</strong>, asegurando comportamientos coherentes y predecibles dentro del juego.</p>
<hr data-start="2921" data-end="2924">
<h2 data-start="2926" data-end="2944">💻 Pseudocódigo</h2>
<pre class="overflow-visible!" data-start="2946" data-end="3810"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>Estado = </span><span><span class="hljs-string">"FORMACION"</span></span><span>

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
<hr data-start="3812" data-end="3815">
<h2 data-start="3817" data-end="3841">🔄 Entradas y Salidas</h2>
<h3 data-start="3843" data-end="3862">🔹 <strong data-start="3850" data-end="3862">Entradas</strong></h3>
<ul data-start="3863" data-end="3977">
<li data-start="3863" data-end="3897">
<p data-start="3865" data-end="3897">Generación aleatoria de ataque</p>
</li>
<li data-start="3898" data-end="3919">
<p data-start="3900" data-end="3919">Fin del recorrido</p>
</li>
<li data-start="3920" data-end="3953">
<p data-start="3922" data-end="3953">Retorno a la posición inicial</p>
</li>
<li data-start="3954" data-end="3977">
<p data-start="3956" data-end="3977">Impacto del jugador</p>
</li>
</ul>
<h3 data-start="3979" data-end="3997">🔸 <strong data-start="3986" data-end="3997">Salidas</strong></h3>
<ul data-start="3998" data-end="4147">
<li data-start="3998" data-end="4030">
<p data-start="4000" data-end="4030">Cambio de estado del enemigo</p>
</li>
<li data-start="4031" data-end="4147">
<p data-start="4033" data-end="4147">Secuencia de transición:<br data-start="4057" data-end="4060">
<code data-start="4062" data-end="4109">Formación → Atacando → Regresando → Formación</code><br data-start="4109" data-end="4112">
o<br data-start="4115" data-end="4118">
<code data-start="4120" data-end="4147">Cualquier estado → Muerto</code></p>
</li>
</ul>
<hr data-start="4149" data-end="4152">
<h2 data-start="4154" data-end="4192">🧭 Diagrama de Estados (Mermaid.js)</h2>
<pre class="overflow-visible!" data-start="4194" data-end="4616"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>stateDiagram-v2
    [*] --&gt; FORMACION

    FORMACION --&gt; ATACANDO: probabilidad_aleatoria &gt; 0.95
    ATACANDO --&gt; REGRESANDO: recorrido_completado
    REGRESANDO --&gt; FORMACION: posicion_inicial_alcanzada

    %% Evento de muerte del enemigo
    FORMACION --&gt; MUERTO: impacto_jugador
    ATACANDO --&gt; MUERTO: impacto_jugador
    REGRESANDO --&gt; MUERTO: impacto_jugador

    MUERTO --&gt; [*]: eliminado_del_juego
</span></code></div></div></pre>
<hr data-start="4618" data-end="4621">
<h2 data-start="4623" data-end="4638">✅ Conclusión</h2>
<p data-start="4640" data-end="4959">El <strong data-start="4643" data-end="4681">Autómata Finito Determinista (AFD)</strong> estructura el comportamiento de los enemigos de manera <strong data-start="4737" data-end="4775">controlada, eficiente y predecible</strong>.<br data-start="4776" data-end="4779">
Gracias a su naturaleza <strong data-start="4803" data-end="4819">determinista</strong>, evita comportamientos aleatorios y mejora la coherencia del sistema, <strong data-start="4890" data-end="4958">fortaleciendo la jugabilidad y estabilidad del videojuego GALAGA</strong>.</p><!--EndFragment-->
</body>
</html>