<html>
<body>
<!--StartFragment--><h1 data-start="345" data-end="403">⚙️ Algoritmo Central: Autómata Finito Determinista (AFD)</h1>
<h2 data-start="405" data-end="442">📘 Contexto: ¿Qué es el algoritmo?</h2>
<p data-start="444" data-end="490"><strong data-start="444" data-end="455">Nombre:</strong> Autómata Finito Determinista (AFD)</p>
<h3 data-start="492" data-end="518">🧩 Explicación teórica</h3>
<p data-start="519" data-end="925">Un <strong data-start="522" data-end="541">autómata finito</strong> es un modelo matemático usado en computación para representar sistemas que cambian de estado según entradas o eventos.<br data-start="660" data-end="663">
En el videojuego <em data-start="680" data-end="688">GALAGA</em>, este algoritmo controla el <strong data-start="717" data-end="751">comportamiento de los enemigos</strong> (naves alienígenas), gestionando sus <strong data-start="789" data-end="819">transiciones entre estados</strong> de formación, ataque y retorno de forma estructurada, evitando comportamientos aleatorios descontrolados.</p>
<h3 data-start="927" data-end="945">🧮 Complejidad</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Tipo | Descripción
-- | --
Tiempo | O(1): la evaluación de la transición entre estados es constante.
Espacio | O(n·m): n = número de estados, m = número de transiciones posibles.

</div></div>
<hr data-start="3920" data-end="3923">
<h2 data-start="3925" data-end="3963">🔄 Diagrama de estados (Mermaid.js)</h2>
<pre class="overflow-visible!" data-start="3965" data-end="4182"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>stateDiagram-v2
    [*] --&gt; FORMACION
    FORMACION --&gt; ATACANDO: probabilidad_aleatoria &gt; 0.95
    ATACANDO --&gt; REGRESANDO: recorrido_completado
    REGRESANDO --&gt; FORMACION: posicion_inicial_alcanzada</span></code></div></div></pre><!--EndFragment-->
</body>
</html>