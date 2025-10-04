<html>
<body>
<!--StartFragment--><h1 data-start="312" data-end="370">⚙️ Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<h2 data-start="372" data-end="409">📘 Contexto: ¿Qué es el algoritmo?</h2>
<p data-start="411" data-end="457"><strong data-start="411" data-end="422">Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<h3 data-start="459" data-end="485">🧩 Explicación teórica</h3>
<p data-start="486" data-end="835">Un <strong data-start="489" data-end="508">autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.<br data-start="627" data-end="630">
En videojuegos como <em data-start="650" data-end="658">Galaga</em>, permite controlar el <strong data-start="681" data-end="730">comportamiento de enemigos y sus transiciones</strong> (moverse, atacar, regresar, esperar, etc.), evitando acciones al azar y logrando patrones estructurados.</p>
<h3 data-start="837" data-end="855">🧮 Complejidad</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción
-- | --
Tiempo | O(1): la evaluación de la transición entre estados es constante.
Espacio | O(n·m): n = número de estados, m = número de transiciones posibles.

</div></div>
<p data-start="2199" data-end="2360"><strong data-start="2199" data-end="2217">Justificación:</strong><br data-start="2217" data-end="2220">
El AFD aporta <strong data-start="2234" data-end="2243">orden</strong>, <strong data-start="2245" data-end="2263">previsibilidad</strong> y <strong data-start="2266" data-end="2284">control lógico</strong> al sistema, evitando comportamientos aleatorios y mejorando la jugabilidad.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-start="2368" data-end="2418">🧪 Aplicación práctica – POC (Proof of Concept)</h2>
<h3 data-start="2420" data-end="2436">Pseudocódigo</h3>
<pre class="overflow-visible!" data-start="2438" data-end="2740"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>Estado = </span><span><span class="hljs-string">"ESPERANDO"</span></span><span>

</span><span><span class="hljs-keyword">while</span></span><span> juego_activo:
    </span><span><span class="hljs-keyword">if</span></span><span> Estado == </span><span><span class="hljs-string">"ESPERANDO"</span></span><span> </span><span><span class="hljs-keyword">and</span></span><span> jugador_en_rango:
        Estado = </span><span><span class="hljs-string">"ATACANDO"</span></span><span>

    </span><span><span class="hljs-keyword">if</span></span><span> Estado == </span><span><span class="hljs-string">"ATACANDO"</span></span><span> </span><span><span class="hljs-keyword">and</span></span><span> vida_enemigo &lt; </span><span><span class="hljs-number">30</span></span><span>:
        Estado = </span><span><span class="hljs-string">"HUYENDO"</span></span><span>

    </span><span><span class="hljs-keyword">if</span></span><span> Estado == </span><span><span class="hljs-string">"HUYENDO"</span></span><span> </span><span><span class="hljs-keyword">and</span></span><span> posicion_inicial_alcanzada:
        Estado = </span><span><span class="hljs-string">"ESPERANDO"</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2742" data-end="2764">Entradas y salidas</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción
-- | --
Entrada | Jugador se acerca + vida del enemigo baja
Salida | El enemigo cambia de estado (“esperando” → “atacando” → “huyendo”)

</div></div>
<hr data-start="3137" data-end="3140">
<h2 data-start="3142" data-end="3180">🔄 Diagrama de estados (Mermaid.js)</h2>
<pre class="overflow-visible!" data-start="3182" data-end="3424"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>stateDiagram-v2
    [*] --&gt; ESPERANDO
    ESPERANDO --&gt; ATACANDO: jugador_en_rango
    ATACANDO --&gt; HUYENDO: vida_enemigo &lt; 30%
    HUYENDO --&gt; ESPERANDO: posición_inicial_alcanzada
    ATACANDO --&gt; ESPERANDO: enemigo_destruido</span></code></div></div></pre><!--EndFragment-->
</body>
</html>