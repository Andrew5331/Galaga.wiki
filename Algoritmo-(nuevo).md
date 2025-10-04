<html>
<body>
<!--StartFragment--><h1 data-start="723" data-end="781">⚙️ Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<h2 data-start="783" data-end="820">📘 Contexto: ¿Qué es el algoritmo?</h2>
<p data-start="822" data-end="868"><strong data-start="822" data-end="833">Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<hr data-start="870" data-end="873">
<h3 data-start="875" data-end="901">🧩 Explicación teórica</h3>
<p data-start="903" data-end="1046">Un <strong data-start="906" data-end="925">autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.</p>
<p data-start="1048" data-end="1312">En el videojuego <strong data-start="1065" data-end="1075">GALAGA</strong>, este algoritmo controla el <strong data-start="1104" data-end="1158">comportamiento de los enemigos (naves alienígenas)</strong>, gestionando sus <strong data-start="1176" data-end="1237">transiciones entre estados de formación, ataque y retorno</strong> de forma estructurada, evitando comportamientos aleatorios descontrolados.</p>
<hr data-start="1314" data-end="1317">
<h3 data-start="1319" data-end="1337">🧮 Complejidad</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción
-- | --
Tiempo | O(1): la evaluación de la transición entre estados es constante.
Espacio | O(n·m): n = número de estados, m = número de transiciones posibles.

</div></div>
<hr data-start="2682" data-end="2685">
<h2 data-start="2687" data-end="2737">🧪 Aplicación práctica – Proof of Concept (POC)</h2>
<h3 data-start="2739" data-end="2758">🧠 Pseudocódigo</h3>
<pre class="overflow-visible!" data-start="2760" data-end="3304"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>Estado = </span><span><span class="hljs-string">"FORMACION"</span></span><span>

</span><span><span class="hljs-keyword">while</span></span><span> juego_activo:
    </span><span><span class="hljs-comment"># Estado: Formación</span></span><span>
    </span><span><span class="hljs-keyword">if</span></span><span> Estado == </span><span><span class="hljs-string">"FORMACION"</span></span><span>:
        mover_enemigo_lateralmente()
        </span><span><span class="hljs-keyword">if</span></span><span> probabilidad(aleatoria) &gt; </span><span><span class="hljs-number">0.95</span></span><span>:
            Estado = </span><span><span class="hljs-string">"ATACANDO"</span></span><span>

    </span><span><span class="hljs-comment"># Estado: Atacando</span></span><span>
    </span><span><span class="hljs-keyword">elif</span></span><span> Estado == </span><span><span class="hljs-string">"ATACANDO"</span></span><span>:
        descender_y_disparar()
        </span><span><span class="hljs-keyword">if</span></span><span> recorrido_completado():
            Estado = </span><span><span class="hljs-string">"REGRESANDO"</span></span><span>

    </span><span><span class="hljs-comment"># Estado: Regresando</span></span><span>
    </span><span><span class="hljs-keyword">elif</span></span><span> Estado == </span><span><span class="hljs-string">"REGRESANDO"</span></span><span>:
        ascender_hacia_formacion()
        </span><span><span class="hljs-keyword">if</span></span><span> posicion_inicial_alcanzada():
            Estado = </span><span><span class="hljs-string">"FORMACION"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3306" data-end="3309">
<h2 data-start="3311" data-end="3349">🔄 Diagrama de estados (Mermaid.js)</h2>
<pre class="overflow-visible!" data-start="3351" data-end="3568"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>stateDiagram-v2
    [*] --&gt; FORMACION
    FORMACION --&gt; ATACANDO: probabilidad_aleatoria &gt; 0.95
    ATACANDO --&gt; REGRESANDO: recorrido_completado
    REGRESANDO --&gt; FORMACION: posicion_inicial_alcanzada</span></code></div></div></pre><!--EndFragment-->
</body>
</html>