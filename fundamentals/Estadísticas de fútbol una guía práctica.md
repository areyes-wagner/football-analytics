# Estadísticas de fútbol: una guía práctica

Por Alberto Reyes Wagner

Una guía escrita sobre las estadísticas detrás del análisis de fútbol: qué mide cada número, cómo leerlo y cómo evitar que el ruido nos engañe.

# Parte 1: Lo básico

Idea central: **cada estadística mide algo muy específico, y casi nunca mide lo que uno cree.**

## 1. Resultados y tabla

- **Puntos:** 3 por ganar, 1 por empatar. Es lo único que importa para la tabla, pero es el dato con más ruido.
- **Diferencia de gol (DG):** goles a favor menos goles en contra. Predice mejor el futuro que los puntos: un equipo que gana 1-0 todos los partidos acumula puntos con una DG frágil.
- **Puntos por partido (PPP):** puntos divididos por partidos jugados, para comparar equipos con distinta cantidad de partidos.

## 2. Ataque

- **Goles:** el resultado final, el dato más escaso y ruidoso del fútbol (un partido típico tiene 2 o 3).
- **Tiros y tiros al arco:** miden volumen de intentos. No todos valen lo mismo (un remate de 30 metros no es un mano a mano), y eso lo arregla el xG en la Parte 2.
- **Asistencias:** el último pase antes del gol. Dependen de que el compañero la meta, así que son ruidosas.
- **Pases clave:** pases que terminan en un tiro. Más estables que las asistencias.

## 3. Control del juego

- **Posesión:** porcentaje del tiempo con el balón. Una de las más malinterpretadas: más posesión no significa jugar mejor. Hay equipos que ganan con 35% porque juegan al contragolpe.
- **Pases y precisión de pases:** porcentaje de pases completados. Un defensa central que pasa corto y seguro tendrá cerca de 95%; un creador que arriesga, cerca de 80%. Precisión alta no significa mejor jugador, depende del rol.

## 4. Defensa

- **Quites e intercepciones:** acciones para recuperar el balón. Muchos quites pueden indicar un buen defensor, o un equipo que se defiende todo el partido. Sin contexto no se interpretan.
- **Duelos ganados, despejes, bloqueos:** parecido, miden actividad, no calidad.
- **Goles en contra y vallas invictas:** dependen de la defensa, del arquero y del rival.

## 5. Arquero

- **Atajadas:** tiros al arco detenidos. Muchas atajadas pueden significar un buen arquero o un equipo que concede muchos tiros.
- **Porcentaje de atajadas:** atajadas divididas por tiros al arco recibidos. Mejor que el conteo, pero no distingue tiros fáciles de difíciles (otra vez, lo que arregla el xG).

## 6. Disciplina y otros

- **Faltas, tarjetas, offsides, córners:** describen estilo de juego, pero rara vez explican el rendimiento por sí solos.

## 7. La regla que lo une todo: normalizar

Comparar jugadores por totales es injusto: quien jugó 2.700 minutos siempre tendrá más goles que quien jugó 900. Por eso se usa **por 90 minutos**:

> estadística por 90 = (total / minutos jugados) × 90

Con pocos minutos el dato por 90 es muy inestable: 3 goles en 200 minutos son 1,35 goles por 90, pero casi seguro no se mantiene. Esta idea conecta después con el enfoque bayesiano.

## Ideas para llevarse

1. Cada estadística mide una acción, no calidad.
2. Los conteos no distinguen entre acciones fáciles y difíciles.
3. El contexto del equipo (estilo, rival, posesión) cambia cómo se lee casi todo.
4. Siempre normalizar por minutos y desconfiar de las muestras chicas.

# Parte 2: xG y métricas esperadas

Idea central: **el xG mide la calidad de las ocasiones, no el resultado.** Arregla lo visto en la Parte 1: un remate de 30 metros y un mano a mano cuentan como "1 tiro", pero no valen lo mismo.

## 1. Qué es el xG (goles esperados)

Cada tiro recibe un número entre 0 y 1: la **probabilidad de que ese tiro termine en gol**, según cómo se ha resuelto históricamente ese tipo de tiro.

- Un penal vale cerca de 0,76 xG.
- Un remate desde unos 27 metros baja a cerca de 0,03 xG.
- Un tiro con 0,30 xG es gol 3 de cada 10 veces.

**De qué depende:** distancia al arco, ángulo, parte del cuerpo, tipo de jugada (juego abierto, balón parado, contragolpe) y tipo de pase previo. Un modelo estadístico aprende esas probabilidades de miles de tiros.

**xG de un partido o temporada:** se suma el xG de todos los tiros. Si un equipo suma 1,8 xG en un partido, "debería" haber metido unos 1,8 goles.

## 2. La familia de métricas esperadas

- **xGF y xGA:** calidad de las ocasiones creadas y concedidas.
- **Diferencia de xG (xGD):** xGF menos xGA. El equivalente "limpio" de la diferencia de gol, y suele predecir mejor el futuro que la DG real.
- **npxG:** xG sin penales. Sirve para medir a un delantero sin el "regalo" de los penales.
- **xA (asistencias esperadas):** el xG de los tiros que un jugador genera con su pase, haya sido gol o no.
- **PSxG (post-shot xG):** xG calculado después del remate, incorporando dónde va el tiro. Se usa para evaluar arqueros: goles evitados = PSxG menos goles recibidos.
- **xPts (puntos esperados):** se simulan los tiros del partido con sus probabilidades para estimar cuántos puntos "merecía" cada equipo.

## 3. Cómo se lee

- **Goles menos xG:** si es positivo, el jugador o equipo define mejor de lo esperado. Puede ser habilidad, pero con pocos partidos casi siempre es suerte y tiende a volver al promedio (regresión a la media).
- **Puntos reales menos xPts:** lo mismo para equipos. Un exceso de puntos sobre xPts puede venir de dos fuentes distintas:
  - **Habilidad real:** define mejor que el promedio, tiene un arquero sobresaliente o un delantero en gran nivel. Puede sostenerse en parte.
  - **Suerte:** ganó partidos parejos por la mínima, el rival falló ocasiones claras, goles de tiros de baja probabilidad. No se sostiene.
- El exceso no viene solo del ataque: también puede venir de la defensa o del arquero (concede menos de lo que sus xGA indicarían).
- La regresión a la media suele ser **parcial**: el equipo baja hacia lo que indican sus ocasiones, pero no necesariamente hasta ahí, porque parte del exceso puede ser habilidad. Separar cuánto es qué es un problema bayesiano.
- Un equipo con xGD alto y malos resultados suele estar siendo "castigado" por la mala suerte y tiende a mejorar.

## 4. Limitaciones

1. **No hay un solo xG.** Cada proveedor (Opta, Understat, StatsBomb) tiene su propio modelo y los números difieren. Dentro de un análisis, usar siempre la misma fuente y declararla.
2. **No ve todo:** muchos modelos no incluyen la posición de los defensores ni la presión sobre el rematador.
3. **Describe un proceso, no predice un partido:** su valor aparece al sumar muchos partidos.
4. **Muestras chicas:** con 12 partidos la incertidumbre es enorme, un par de resultados cambian el panorama y hay que considerar a qué rivales se enfrentó el equipo. La conclusión honesta no es "es el mejor" ni "no es el mejor", sino "estos son los rangos plausibles de su nivel real".

## Ideas para llevarse

1. El xG mide calidad de ocasiones, no resultados.
2. La diferencia entre lo real y lo esperado (goles menos xG, puntos menos xPts) es la señal de suerte o eficiencia.
3. El xG sirve más sumado en muchos partidos que en uno solo.
4. Usar siempre una sola fuente de xG y declarar cuál.

# Parte 3: Estadísticas por jugador

Idea central: **un jugador solo se puede evaluar comparado con jugadores de su misma posición y rol, con suficientes minutos.** Un número suelto no dice nada.

## 1. El problema de comparar jugadores

Un central y un delantero no se pueden comparar en goles ni en quites: cada uno hace cosas distintas. Incluso dentro de una posición hay roles distintos: un lateral que sube todo el partido y uno que se queda atrás tienen perfiles opuestos, y los dos pueden ser buenos. Antes de comparar hay que definir **a quién contra quién**.

## 2. Pasos para una comparación justa

1. **Filtrar por posición** (o por grupo de roles similares): delanteros centro, extremos, mediocampistas creativos, mediocampistas defensivos, laterales, centrales, arqueros.
2. **Filtrar por minutos mínimos.** Bajo cierto umbral (por ejemplo 900 minutos, unos 10 partidos completos) el dato por 90 es demasiado inestable.
3. **Normalizar por 90 minutos** todas las estadísticas de acumulación.
4. **Elegir las métricas que importan para esa posición** (no todas).
5. **Convertir cada métrica en percentil** dentro de ese grupo.

## 3. Percentiles

El percentil responde: **"¿a cuántos jugadores de su grupo supera?"**

- Percentil 90 en xG por 90: supera al 90% de los delanteros de la liga.
- Percentil 50: está en la mediana, es "normal".
- Percentil 10: está entre los más bajos.

**Por qué se usan:** ponen todas las métricas en la misma escala (0 a 100), así se pueden comparar goles, pases y duelos en un solo gráfico. Ese es el radar chart o el gráfico de barras de percentiles de los informes de scouting.

**Cuidados:**

- Un percentil siempre depende del grupo con el que se compara. El mismo jugador puede ser percentil 85 contra su liga y 40 contra una liga top. Hay que declarar el grupo.
- Un percentil alto con pocos minutos sigue siendo poco confiable.
- El percentil no dice cuánta diferencia hay: pasar del 95 al 99 puede ser una diferencia enorme en la métrica, y del 50 al 55 casi nada.

## 4. Métricas típicas por posición

Con los datos gratuitos que quedan (Understat) hay sobre todo métricas ofensivas. Las defensivas y de pase suelen requerir proveedores pagos o fuentes menos completas, y un análisis honesto debe decirlo.

- **Delanteros:** npxG por 90, tiros por 90, xG por tiro, goles menos xG, xA por 90.
- **Extremos y mediocampistas ofensivos:** xA por 90, pases clave por 90, npxG por 90, xGChain y xGBuildup (participación en cadenas de jugadas que terminan en tiro).
- **Mediocampistas y defensas:** la información gratuita es más limitada; es donde más se nota la pérdida de las estadísticas avanzadas de FBref.
- **Arqueros:** PSxG menos goles recibidos (goles evitados), si la fuente lo tiene.

## 5. Lo que los números no capturan

- **Rol táctico:** un delantero que baja a asociarse tiene menos xG pero hace jugar al equipo.
- **Calidad del equipo:** un delantero en un equipo dominante recibe más ocasiones; sus números reflejan en parte al equipo, no solo al jugador.
- **Edad y trayectoria:** un percentil alto a los 19 años no significa lo mismo que a los 32.
- **Intangibles:** liderazgo, presión sin balón, movimientos que abren espacios. Los datos de eventos casi no los ven.

## Ideas para llevarse

1. Comparar solo dentro de la misma posición y rol.
2. Exigir un mínimo de minutos antes de sacar conclusiones.
3. Los percentiles ponen todo en la misma escala, pero siempre hay que declarar contra quién.
4. Los datos describen lo que se registra, no todo lo que hace un jugador.

# Parte 4: No engañarse con la estadística

Idea central: **en fútbol casi todo lo que se ve en una muestra chica es una mezcla de talento y azar, y la tarea del analista es separarlos con honestidad.**

## 1. Por qué el fútbol es tan ruidoso

- Pocos goles por partido (2 o 3 en promedio): un solo gol cambia el resultado.
- Pocos partidos por temporada (38 en Serie A).
- Mucho azar en jugadas puntuales: rebotes, postes, errores individuales, penales, tarjetas rojas.

Un equipo muy bueno puede perder y uno malo ganar. Con 12 partidos, la tabla tiene bastante azar.

## 2. Señal y ruido

> resultado observado = nivel real (señal) + azar (ruido)

La señal es lo que se mantiene en el tiempo; el ruido es lo que no. El objetivo es estimar la señal sin que el ruido engañe.

**Cómo saber si una métrica tiene mucha señal:** si se mantiene parecida entre una mitad de la temporada y la otra, es estable (xG, tiros). Si cambia mucho (goles, asistencias, porcentaje de atajadas), tiene mucho ruido.

## 3. Regresión a la media

Cuando se observa algo extremo, lo más probable es que la próxima medición sea menos extrema, no porque el equipo "se canse", sino porque parte de lo extremo fue suerte, y la suerte no se repite.

- Un delantero con 8 goles en 6 partidos: lo esperable es que baje.
- Un equipo con muchos más puntos que sus xPts: lo esperable es que se acerque a lo que dicen sus ocasiones.

**Es parcial** porque lo extremo mezcla suerte y habilidad: la suerte desaparece, la habilidad se queda. Cuánto regresa depende de qué parte de la métrica es habilidad y de cuántos datos hay.

**Errores comunes:**

- Atribuir el cambio a una causa ("lo retó el DT", "está en mala racha") cuando es regresión.
- Pensar que regresa del todo.

## 4. Muestras chicas e incertidumbre

Con pocos datos, una estimación no es un número, es un **rango**: "el nivel real del equipo está probablemente entre X e Y", no "es el mejor".

**Enfoque bayesiano:**

- Se parte de una **creencia previa** (el promedio de la liga, o el de la posición del jugador).
- Se actualiza con los datos nuevos.
- Con pocos datos, el resultado se queda cerca de la creencia previa; con más datos, se acerca a lo observado (shrinkage o encogimiento).
- Un delantero con 3 goles en 200 minutos no queda con 1,35 goles por 90, sino con un valor mucho más moderado y con una banda de incertidumbre amplia.

## 5. Sesgos y trampas frecuentes

1. **Narrativa:** buscar una historia que explique lo que fue azar ("tiene mentalidad ganadora").
2. **Cherry-picking:** mirar solo los últimos 5 partidos porque dan la conclusión que quiero.
3. **Sesgo de supervivencia:** analizar solo a quienes llegaron a profesionales y concluir que cierta característica explica el éxito.
4. **Correlación vs. causa:** mucha posesión y más victorias no significa que la posesión cause ganar.
5. **Ignorar el contexto:** rival, local o visita, lesionados, calendario.
6. **Falsa precisión:** muchos decimales cuando la incertidumbre es grande.

## 6. Cómo escribir con honestidad

- Siempre decir cuántos partidos o minutos hay detrás de un número.
- Mostrar rangos o incertidumbre, no solo promedios.
- Declarar la fuente de datos y sus limitaciones.
- Separar "lo que dicen los datos" de "mi interpretación".
- Evitar veredictos tajantes con muestras chicas.

## Ideas para llevarse

1. Todo dato es señal más ruido; con pocos partidos domina el ruido.
2. Los extremos tienden a regresar a la media, normalmente de forma parcial.
3. Las estimaciones con poca muestra son rangos, no números únicos.
4. La honestidad sobre la incertidumbre distingue un buen análisis de uno llamativo.

# Glosario

## Resultados y tabla

- **DG** (diferencia de gol): goles a favor menos goles en contra.
- **PPP** o **PPG** (puntos por partido / points per game): puntos obtenidos divididos por partidos jugados.
- **xPts** (expected points, puntos esperados): puntos que un equipo "merecía" según la calidad de las ocasiones de cada partido.

## Métricas esperadas

- **xG** (expected goals, goles esperados): probabilidad de que un tiro termine en gol, de 0 a 1. La suma de los xG de los tiros es el xG del partido o de la temporada.
- **xGF** (xG a favor): calidad de las ocasiones que crea un equipo.
- **xGA** (xG en contra): calidad de las ocasiones que concede.
- **xGD** (diferencia de xG): xGF menos xGA. Equivalente "limpio" de la DG.
- **npxG** (non-penalty xG): xG sin penales.
- **xA** (expected assists, asistencias esperadas): xG de los tiros que un jugador genera con su pase, haya sido gol o no.
- **xAG** (expected assisted goals): variante de xA usada por algunos proveedores.
- **PSxG** (post-shot xG): xG calculado después del remate, incluyendo dónde va el tiro. Se usa para evaluar arqueros.
- **G − xG** (goles menos xG): diferencia entre lo marcado y lo esperado. Positivo = define mejor que lo esperado (habilidad o suerte).
- **xG/Sh** (xG por tiro): calidad promedio de las ocasiones que toma un jugador.
- **xGChain:** xG de todas las jugadas de posesión en las que un jugador participó, con tiro o sin tiro. Dato de Understat.
- **xGBuildup:** igual que xGChain pero sin contar los tiros ni los pases clave del propio jugador. Mide su aporte en la construcción.

## Normalización y contexto

- **p90** o **/90** (por 90 minutos): estadística dividida por minutos jugados, por 90.
- **Min** (minutos jugados): base para filtrar muestras pequeñas.
- **Percentil:** porcentaje de jugadores del grupo al que supera.

## Otras siglas frecuentes en fuentes de datos

- **KP** (key passes, pases clave): pases que terminan en un tiro.
- **SoT** (shots on target, tiros al arco).
- **PPDA** (passes allowed per defensive action): cuántos pases deja hacer el rival antes de que el equipo presione. Menor valor = presión más intensa.
- **xT** (expected threat, amenaza esperada): valor que aporta cada pase o conducción por mover el balón a zonas más peligrosas.
- **SCA** y **GCA** (shot-creating actions / goal-creating actions): acciones que llevan a un tiro o a un gol.
- **GK** (goalkeeper, arquero).

## Términos de método

- **Regresión a la media:** tendencia de los valores extremos a acercarse al promedio en la siguiente medición.
- **Shrinkage** (encogimiento): ajuste que acerca la estimación de un jugador o equipo con pocos datos hacia el promedio de su grupo.
- **Prior** (creencia previa): lo que se espera de un jugador o equipo antes de ver sus datos; punto de partida del enfoque bayesiano.
- **Intervalo de incertidumbre:** rango de valores plausibles para el nivel real.
