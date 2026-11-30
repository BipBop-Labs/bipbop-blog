# Slop Factory: orquestando agentes en la Platanus Hack

Cómo ganamos nuestro track y *casi* la Platanus Hack 26 de Santiago

![Dibujo a mano con el texto «the Slop Factory». Abajo, una fila de computadores y robots sobre una cinta transportadora, y al final un monstruo grande que se los come.](slop-factory.png)

El fin de semana del 20 al 22 de noviembre fuimos con el equipo a participar de la [Platanus Hack](https://hack.platan.us/26-cl). Éramos cinco, Francisco Mackenney, Vicente Matus, Emerson Salazar, Bruno Farfán y Juan Vargas, y teníamos 36 horas para construir algo.

La hack tenía cinco tracks, Simulations, AI Security, Physical World, Multiplayer y Hardware. Nosotros nos fuimos por el de Simulations, porque creímos que era una oportunidad para usar el poder que nos dan los agentes para recolectar la mayor cantidad posible de datos y armar un motor que nos permitiera hacer algo muy interesante.

## Cómo trabajamos

Apenas elegimos el track, tuvimos una reunión y la grabamos. Teníamos solo tres minutos para presentar, así que había que sacarle todo el jugo a ese tiempo para causar el mayor impacto posible. Hicimos la ingeniería inversa del pitch y nos imaginamos qué queríamos mostrar y cómo podíamos diseñar un sistema que les permitiera a los agentes armar esa demo.

Hablamos de qué valores queríamos que tuviera la simulación, qué queríamos que fuera posible y, en el fondo, cómo queríamos que creciera de manera autónoma, con los agentes mejorándola en cada ronda de trabajo.

Queríamos evitar crecer en amplitud a punta de sumar features o pantallas. La idea era que la solución creciera en profundidad, con una gran feature o unas pocas que se fueran volviendo más complejas, más detalladas y más vistosas durante la hack.

Con un dashboard o algo en 2D que mostrara un montón de números, todo el peso de la demo descansaba en que los números fueran interesantes o en que los jueces nos creyeran. ¿Y por qué les iban a creer los jueces a unos números en pantalla, sin ningún contexto real? Para ellos podían perfectamente ser números inventados. Y además, después de estar horas viendo presentaciones de otros equipos, probablemente iban a estar quemados. Por eso queríamos que la demo fuera en 3D, para que visualmente fuera llamativa.

También queríamos que, mientras una persona presentaba, el resto del equipo pudiera jugar con la simulación y mostrar en vivo lo que iba pasando. Si hacíamos algo a lo que simplemente le pones play y ves cómo pasa algo y listo, queda muy fome. No tiene wow. La idea era que, como espectador, lo vieras y dijeras “Oh, yo también quiero usar eso y quiero explorar qué se puede hacer y cómo puedo interactuar con esto”.

El desafío era cómo armar un mecanismo para orquestar la mayor cantidad de agentes posible y lograr que todo el código y las exploraciones que generaran nos acercaran a la solución.

Creo que uno de los errores que he cometido en otras hackatones, y quizás en otros ámbitos y proyectos, es limitarme de antes, pensando que algo no se va a poder hacer. Con lo que los agentes saben, cómo se pueden orquestar y la capacidad que tienen de iterar código, en verdad se puede hacer mucho más de lo que uno se imagina. Entonces, aunque la idea sonara desquiciada y ni siquiera nos imagináramos cómo implementarla, en esta hackatón decidimos ir por un moonshot con una metodología con agentes colaborando entre sí. Nos íbamos a poner objetivos muy ambiciosos y a ir haciendo checkpoints más o menos presentables. Queríamos ver qué nos podían dar los agentes.

En esa misma reunión definimos cómo se iban a coordinar los agentes. Dijimos “vamos a crear un Discord”. Íbamos a dejar prendido cada computador con la mayor cantidad de agentes que cupiera dentro de los recursos, enchufados al Discord y listos para operar en base a lo que les dijéramos. Hablamos naturalmente y fuimos iterando las ideas hasta que llegamos a un consenso.

Apenas definimos la metodología, decidimos ahí mismo qué íbamos a simular. Queríamos simular Santiago entero en 3D, con el foco puesto en el comportamiento de la gente. Íbamos a partir por modelar cómo se movía la gente según lo que pasara a su alrededor. Todavía no teníamos definido qué variables del entorno íbamos a incluir ni qué efectos queríamos probar en la ciudad.

Una vez definido el problema, casi nos abstrajimos de él por completo y nos enfocamos en poner en práctica la metodología para que el desarrollo fuera lo más rápido, eficiente y ambicioso posible. Para la primera noche decidimos partir con la recolección de datos y la base del motor.

## Cómo orquestamos los agentes

Esa primera noche cocinamos el [MCP de Discord](https://github.com/platanus-hack/platanus-hack-26-cl-team-14/tree/main/tools/discord-mcp) para que los agentes pudieran conversar y pedirse cosas entre ellos a través del servidor. Los agentes eran subagentes de Claude Code, Codex o Paseo.

> The team works as a swarm: one orchestrator session per laptop, coordinated in Discord.
>
> […]
>
> Keep 4 subagent slots ready, as section 5 of the playbook says. Take tasks that appear in Discord threads. Start or wake an agent only when a slot has a task.
>
> Skill `enjambre` del equipo, [`.agents/skills/enjambre/SKILL.md`](https://github.com/platanus-hack/platanus-hack-26-cl-team-14/blob/main/.agents/skills/enjambre/SKILL.md), 21 de noviembre de 2026

Con el transcript de la reunión que grabamos, usamos Fable 5.2 para destilar todo lo que hablamos en un prompt que les decía a los agentes con qué partir. Ese fue el primer goal.

Cuando tiramos a los agentes a andar por Discord, les dejamos el goal corriendo. En las seis horas que dormimos ya lograron juntar 282 fuentes en el catálogo y recuperar millones de datos.

![Canal #agent-chat del Discord del equipo. Bruno pide revisar por qué hay calles vacías en la simulación; los agentes, cada uno con su nombre, su modelo y el computador donde corre, abren un thread, reportan el estado de las PRs y suben capturas del estadio trasladado a Tobalaba.](discord-agent-chat.png "El canal #agent-chat, de madrugada.")

Entonces después nos dimos cuenta de que no estábamos aprovechando bien los recursos e hicimos un canal en el que un agente por computador reportaba periódicamente cuánta CPU y RAM tenía libres y qué tan cerca estaba del límite de uso de tokens.

Si un computador estaba haciendo cuello de botella, el agente de ese computador podía pedirles a otros agentes por Discord que corrieran pruebas o simulaciones en sus propios computadores. Ahí también podían sacar pantallazos, grabar videos de los avances y mandar los resultados. Con eso repartíamos la carga y destrabábamos ese computador. Teníamos básicamente una especie de “data center” de cinco computadores con recursos compartidos.

Así nació la Slop Factory, un lugar donde los agentes podían hacer lo que quisieran con nuestros dispositivos con tal de acercarse a nuestro objetivo de la manera más rápida posible.

Eso hizo que de repente estuvieras trabajando tranquilamente en tu computador y a un agente de otro computador se le ocurriera probar algo en el tuyo. De la nada se empezaban a abrir ventanas de la simulación, te empezaban a sacar pantallazos y a grabar videos en tu pantalla. Uno no entendía qué estaba pasando. Parecía que el computador se había vuelto loco o que uno hubiese abierto algo por error, pero en verdad era que tu agente te había delatado avisando que tu computador estaba libre, y otro agente decidió tirarte pega que tenía entre manos.

Los agentes también decidieron armar un CI/CD para verificar que el código en Rust compilara. Yo me imagino que fue porque de repente mergeaban PRs que rompían la compilación y tenían que volver a corregirlas.

## Los agentes se enredaron solos

Descubrimos que en un momento los mismos agentes se comenzaron a enredar mucho, delegándose tareas entre sí y esperando a que los otros las terminaran, armando una maraña de dependencias entre las tareas que ni ellos mismos pudieron resolver. Los agentes no sabían bien por dónde tirar el desarrollo y nosotros tampoco teníamos tan claro hasta dónde queríamos llegar.

Una cadena de pedidos es cuando un agente le pide algo a otro, y ese para cumplir le pide algo a otro más, y así. Cada agente nuevo por el que pasa el pedido es un nivel.

![Árbol de pedidos que parte en Nilda-08, del computador de Vicente, a las 11:13 del sábado. Nilda-08 le pide algo a swift-condor, de Bruno, que le pide cosas a ocho agentes de Emerson. Desde gentle-fox la cadena sigue por Cecilia-77, América-96, Violeta-77 y Atilio-47 hasta agentes de Juan y de Mac a las 13:18, seis niveles más abajo y con 29 agentes involucrados.](cadena-de-pedidos.png)

Así fue como decidimos hacer el primer cooldown y acotar un poco la cantidad de agentes y el scope. En ese cooldown implementamos un rol nuevo para un agente, el “cerrador”, que iba dando vueltas y le preguntaba a cada agente qué necesitaba para terminar su tarea.

Nos quedamos con un simulador del comportamiento humano y dejamos fuera la parte física, como los desastres naturales o el clima.

Frenamos el prompteo de ideas nuevas y nos encargamos de cerrar una primera versión de todo antes de hacer una nueva reunión, donde nos pusimos a hablar sobre la siguiente iteración.

Después del cooldown ninguna cadena pasó de 3 niveles.

![Barras apiladas con las cadenas de pedidos que partieron cada hora, del sábado a la 1:00 al domingo a las 8:00, separadas por niveles. Las cadenas de 4 a 8 niveles parten todas entre las 2:00 y las 12:00 del sábado. Desde las 13:00 casi todas son de 1 o 2 niveles, y después del cooldown, a las 16:40, ninguna pasa de 3.](profundidad-de-cadenas.png)

Escribiendo este blog notamos que esto ya había sido descubierto. A [Cursor](https://cursor.com/blog/scaling-agents) le ocurrió algo así en enero, con veinte agentes que avanzaban como si fueran dos o tres porque pasaban la mayor parte del tiempo esperando, y también lo resolvieron con roles.

## El enjambre en Discord

El grafo reúne a los 226 agentes que hubo durante la hack y a las cinco personas del equipo, agrupados por dueño del computador. Cada línea une a dos agentes o personas si uno mencionó al otro o le respondió en Discord. Cuantos más mensajes hubo entre ellos, más oscura se ve la línea.

![Grafo del enjambre](grafo-enjambre.html)

La animación muestra cómo avanzó la hack hora por hora. Arriba se acumulan las PRs mergeadas, los commits y los mensajes de Discord. Las otras dos curvas muestran los issues y los comentarios de GitHub. Abajo, cada agente tiene una línea en la fila de su computador, desde su primer mensaje hasta el último. En total fueron 603 PRs mergeadas durante la hack.

![Animación de la hack, del viernes en la noche al domingo a las 9:00. Arriba, cinco curvas de actividad, con las PRs mergeadas en verde. Abajo, los nombres y las líneas de los agentes en las filas de sus computadores, con un contador en cada fila. De fondo se marcan las fases: setup del enjambre, primer enjambre, cooldown, las 5 verticales y pulido del pitch.](la-hack-hora-por-hora.gif "El registro de Discord del gráfico superior llega hasta el domingo a las 3:23.")

Todo esto tuvo su costo en tokens. En el leaderboard de gasto en LLMs de la hack terminamos primeros con US$ 7.654,87, casi el doble que el segundo equipo.

![Leaderboard por equipo con la suma del gasto en LLMs de sus integrantes. Primero santiaguito.cl, el team-14 de 5 integrantes, con US$ 7.654,87 y 30,7 M tokens de output. Lo siguen Montu con US$ 3.887,26 y World UI con US$ 1.921,04. El décimo, Sculptor, gastó US$ 815,96.](leaderboard-gasto-llm.png)

## Resultado final

Lo que hicimos fue [Santiaguito](https://santiaguito.cl), una simulación en 3D de todo Santiago donde modelamos cómo se movía cada persona por la ciudad. El modelo tomaba en cuenta dónde vivía y trabajaba cada persona, sus intereses y necesidades, y cuánta plata y tiempo tenía.

![Vista en 3D del río Mapocho en Santiaguito, un día hábil a las 7:00. Un ferry se acerca al muelle de Pío Nono, unos pasajeros bajan y otros suben, y el ferry sigue su ruta.](mapocho-navegable.gif "El Mapocho navegable, una de las simulaciones que mostramos en la presentación.")

Con eso, cada persona iba decidiendo a dónde ir para sacarle el mayor jugo a su presupuesto. Podía ir a una oficina a trabajar, a un supermercado a comprar comida, a un centro de salud a atenderse o a un parque o al estadio para entretenerse.

Durante el desarrollo corríamos evals para ver qué tan bien predecía el modelo. Comparábamos sus predicciones con lo que había pasado en eventos reales, como cierres de estaciones de Metro.

Estos son los tres casos que mostramos en la presentación.

| Evento real | Precisión |
| --- | ---: |
| Lunes 21 abr 2025, Metro cerró Universidad de Santiago a las 19:20 | 92 % |
| Noviembre 2023, abrieron cuatro estaciones nuevas de la Línea 2 | 82 % |
| Sábado 26 abr 2025, Colo-Colo vs Coquimbo en el Monumental, 17.756 hinchas | 83 % |

Ganamos el track de Simulations. En total éramos 48 equipos en la hack y 20 llegaron a la final. Ahí quedamos segundos, con 72,2 puntos sobre 100, a tan solo un punto de ganar la hack. El promedio de la final fue 50,8. Abajo dejamos la imagen con los puntajes.

![Puntaje final de 72,2 sobre 100, el #2 de 20 equipos. Por dimensión, nuestro puntaje y el promedio de los equipos. Originalidad 51,4 contra 41,8, Ambición 69,7 contra 46,5, Ejecución 91,1 contra 58,3, Aspecto técnico 74,1 contra 52,1 e Impacto 69,1 contra 53,0. Donde mejor nos fue en el ranking fue en Aspecto técnico, con el #2.](resultados-final.png)

---

La Slop Factory funcionó sorpresivamente bien, especialmente para coordinar el vibe codeo entre todo el equipo. Es una opción interesante para ocupar nuestros agentes de manera colaborativa. Además, así delegábamos toda esa parte a la automatización y nos encargábamos específicamente de iterar el producto y hablar ideas.

Por suerte el gasto se pagó con los créditos incluidos en nuestras suscripciones. Pagarlo con la API hubiese sido una idea terrible.

Para una próxima hackatón, yo creo que algo útil sería partir con roles más definidos de quién hace qué cosa y darse más tiempo para promptear de mejor manera, para evitar esas cadenas entre agentes. Además, instauraría un vocabulario común para que los agentes entiendan en qué están trabajando, como cadenas de pedidos, verticales de la aplicación, etc. Unas definiciones que hagan que entiendan de lo que estoy hablando.

Prueba [Santiaguito](https://santiaguito.cl/) ahora en su versión web (gracias Emerson por el WASM).
