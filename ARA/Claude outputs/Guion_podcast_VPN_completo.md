# Guía de enfoque — Podcast NotebookLM: Resumen completo de VPN (ARA)

Este documento no es la teoría en sí (ya está en `Teoria_VPN.pdf` y `ARA-OCR.pdf`) — es el mapa de énfasis para que NotebookLM organice el episodio. Súbelo junto a esos dos como fuente adicional. Creado el 29/9/2026, a 3 días del examen (viernes 2 de octubre de 2026).

**Contexto para el podcast:** estudiante de 4º de Ingeniería de Telecomunicaciones, examen de Arquitecturas de Redes Avanzadas (ARA). Domina MPLS puro y BGP con soltura; VPN es el bloque donde más tiempo ha invertido esta semana y quiere un repaso **completo y organizado**, no solo los puntos débiles. Practicas ya aprobadas con 9.54/10, así que el objetivo del episodio es consolidar, no memorizar desde cero. **Episodio de 20-25 minutos, se escucha conduciendo al trabajo.**

Pide que el episodio se organice en tres bloques grandes, en este orden: **(1) qué tipos de pregunta caen sobre VPN, (2) qué soluciones existen y en qué se basa cada una, (3) receta de conteo + trucos de examen.** Ese orden importa: primero situar el mapa de preguntas posibles, luego el contenido técnico de cada solución, y cerrar con el método práctico para resolverlas rápido en el examen.

## BLOQUE 1 — Tipos de pregunta que caen sobre VPN

Explicar cada tipo con un ejemplo mental corto, sin resolverlo entero (solo para reconocerlo al leer el enunciado):

1. **"Diseña la red y cuenta los elementos"** (el más frecuente, ~el grueso de la nota de VPN): dado un enunciado con sedes/clientes, pide describir la solución y dar número y tipo de CE, PE, AC, PWE3, túneles, VRF/VSI, sesiones iBGP. Puede combinar L2VPN y L3VPN en el mismo ejercicio.
2. **Formato de trama/paquete en un punto concreto de la red**: piden dibujar los campos de la trama que sale de un AC concreto, o que atraviesa un PWE3, o el paquete VRF-a-VRF en L3VPN (que NO lleva ninguna trama Ethernet dentro, solo el paquete IP con la etiqueta MPLS de VPN).
3. **Trama CE→PE con o sin etiqueta**: si la trama llega bruta o etiquetada al PE, y si la etiqueta (cuando existe) es delimitadora (la pone el operador, identifica al abonado) o no delimitadora (VLAN propia del cliente, transparente para el operador) — las 4 combinaciones posibles y qué hace el PE con cada una al encapsular sobre el PWE3.
4. **Comportamiento de puentes 802.1Q/802.1ad/802.1ah**: dado un tipo de trama de entrada y un tipo de puente, decir qué hace el puente (conmuta igual, apila etiqueta, encapsula MAC-in-MAC, descarta o trata como no etiquetada). Hay una chuleta ya verificada en `Chuleta_puentes_802.1Q_ad_ah.pdf` en esta misma carpeta.
5. **Conformado de tráfico MEF (CIR/CBS/EIR/EBS)**: calcular cuánto tráfico se transmite en verde/ámbar/rojo y si hay truncamiento — mencionar que ha caído dos convocatorias seguidas este curso.
6. **El método de "equivalencia"**: cuando el "cliente" de la VPN no es una empresa sencilla sino algo complejo (otro operador con su propia red interna, o routers "frontera" vs "internos") — hay que reducirlo primero a sedes/CE antes de aplicar el método normal.
7. **Número de subredes en red subyacente vs. red superpuesta**: distinguir las subredes que existen a nivel del núcleo MPLS del operador (subyacente/underlay) de las que ve cada cliente en su propia VPN (superpuesta/overlay) — no confundir ambos recuentos.
8. **Teoría corta**: definir y comparar VPWS/VPLS/L3VPN, ventajas e inconvenientes de cada uno, motivación de existencia de 802.1ad/ah frente a MPLS puro.

## BLOQUE 2 — Las soluciones VPN que existen y en qué se basan

### VPWS (Virtual Private Wire Service)
- La red de transporte **emula circuitos punto a punto** entre CE, como si hubiera un cable dedicado.
- El PE elige el PWE3 a usar **mirando solo el AC de entrada** — nunca mira ningún campo de la trama, en ningún extremo.
- Relación **AC↔PWE3 siempre 1 a 1**: nunca un PWE3 desemboca en más de un AC, ni más de un AC en un PWE3 (pero sí puede desembocar en **otro PWE3**, en un PE que actúa como punto de conmutación intermedio sin AC ahí — "VPWS carga poco a los PE, pero puede obligar a que una trama se conmute por varios PWE3", pág. 137 del ARA-OCR).
- Si los CE son puentes, la topología de PWE3 se diseña como **árbol** (no malla completa) porque RSTP en los CE podaría los bucles igualmente — así que no tiene sentido gastar PWE3 de más.
- Consecuencia práctica de conteo: un CE "hub" en una topología en estrella necesita **tantos AC como ramas**, aunque sea un único equipo físico.

### VPLS (Virtual Private LAN Service)
- La red de transporte **emula un puente/conmutador compartido**: todos los CE de un mismo cliente parecen estar en la misma LAN.
- El PE se comporta como una instancia de puente virtual por cliente (**VSI**, Virtual Switch Instance) que **aprende direcciones MAC** y decide el PWE3 de salida según la **MAC destino** de la trama (al contrario que VPWS).
- Requiere **malla completa** de PWE3 entre todos los VSI del mismo cliente (el CE destino se alcanza siempre con una sola conmutación).
- Como la malla completa tiene bucles por construcción, RSTP no sirve (podaría enlaces necesarios) — se sustituye por **horizonte dividido** (split horizon): una trama que entra por un PWE3 nunca vuelve a salir por otro PWE3.
- Cada CE solo necesita **1 AC** hacia su PE, sea cual sea el número de sedes del cliente (al contrario que en VPWS-hub).
- Problema de escalabilidad: el PE tiene que aprender MAC de todos los host finales → tablas enormes. Parche 1: obligar a que los CE sean siempre routers, así todas sus tramas salen con la misma MAC (la del router) y el PE aprende solo 1 MAC por sede. Parche 2: **H-VPLS** — jerarquía con malla reducida de pseudocables "medulares" + pseudocables "radiales" (spoke-and-hub) hacia nodos MTU, para no necesitar malla completa entre todos los PE.

### L3VPN basada en PE (RFC 4364, ant. 2547)
- Ni el CE ni el P saben nada de la VPN. El PE mantiene un **router virtual (VRF)** por cada cliente conectado a él — una tabla de rutas aislada.
- Cada VRF anuncia sus prefijos (más una **etiqueta MPLS de VPN**, una por VRF) a las demás VRF del mismo cliente mediante **sesiones MP-iBGP** — nunca mediante PWE3. Esto quedó fijado a fondo esta semana: la etiqueta de VPN se comporta igual que una etiqueta de PWE3 en el plano de datos (no cambia hasta el destino), pero **no es un PWE3**: distinta señalización (iBGP en vez de LDP/protocolos de pseudocable), distinto trabajo (identificar la ruta/VRF de destino en vez de emular un circuito), y el PE receptor hace un **lookup de nivel 3** en la VRF en vez de reenviar la trama a ciegas por AC.
- El dato del paquete: al llegar al PE remoto, la carga es **el paquete IP puro**, no lleva ninguna trama Ethernet — a diferencia de PWE3, que si transporta Ethernet completo.
- Permite que dos clientes distintos tengan **subredes IP solapadas** sin conflicto (cada uno vive en su VRF).
- Sesiones iBGP: malla completa entre los PE que tienen una VRF del mismo cliente (n(n−1)/2 si hay n sedes).
- Mención breve: también existe el modelo **basado en CE** (superpuesto) donde ni el PE ni el P saben nada de la VPN — el CE hace de router y se conecta a otros CE con una concatenación AC-PWE3-AC. Mucho menos usado, casi no aparece en examen, pero conviene nombrarlo para completitud.

### Combinación L2VPN + L3VPN en el mismo ejercicio
- Frecuente en exámenes recientes: una parte del tráfico va por VLAN (L2VPN, VPWS o VPLS) y otra por IP normal entre sedes (L3VPN), sobre la misma red de operador.
- Los **túneles subyacentes se comparten** entre servicios distintos si usan el mismo par de PE — nunca se duplican por tener 2 servicios encima.
- Estar conectado al mismo VSI/puente virtual **no implica** que tenga que haber conexión directa CE-CE sin pasar por el PE: entre cada CE y su VRF/VSI puede haber un pseudocable distinto.

### 802.1ad (QinQ) y 802.1ah (PBB) — la alternativa "de puentes", sin MPLS
- 802.1Q (0x8100) ya existe para VLAN del cliente. **802.1ad** añade una etiqueta de operador por encima (**S-TAG**, Ethertype 0x88a8, elegido para no chocar con el 0x8100 del cliente) — apilado de etiquetas (QinQ). Límite: solo 4094 S-VID posibles, y el núcleo aprende las MAC de los clientes (no escala).
- **802.1ah (PBB)** resuelve ambos problemas: encapsula la trama entera del cliente dentro de una nueva trama (**MAC-in-MAC**), con su propia MAC de dorsal, **B-TAG** (mismo formato/Ethertype 0x88a8 que el S-TAG — por eso un puente 802.1ad puede "leer" sin saberlo el B-TAG de una trama 802.1ah) e **I-TAG** (Ethertype 0x88e7, con I-SID de 24 bits → hasta 16 millones de clientes). El núcleo del operador solo aprende MAC de los puentes frontera, no de los clientes.

## BLOQUE 3 — Receta de conteo y trucos de examen

**Triaje inicial, siempre en este orden:**
1. ¿El cliente entrega tramas/VLAN o paquetes IP? → L2VPN o L3VPN.
2. Si L2VPN: ¿enlaces punto a punto entre sedes concretas, o LAN compartida todos-con-todos? → VPWS o VPLS. Elegir siempre la solución más simple que cumpla el enunciado.
3. Si el "cliente" es complejo (otro operador, red interna con routers frontera/internos): aplicar primero el **método de equivalencia** — reducir cada punto de conectividad independiente a 1 CE/sede (los routers ya conectados entre sí por la propia red del cliente, aunque sea dando un rodeo, cuentan como 1 sola sede; los routers puramente internos se eliminan del esquema).

**Reglas de conteo que hay que tener automatizadas:**
- AC↔PWE3 en VPWS: 1 a 1 siempre, salvo en un PE que actúa de punto de conmutación intermedio (0 AC ahí, el PWE3 se empalma con otro PWE3 — nunca más de 1 AC por extremo, pero puede ser 0).
- VPLS: siempre 1 AC por CE, sin importar el número de sedes del cliente.
- Túneles: se cuentan por par de PE realmente usado, compartidos entre todos los servicios que usen ese mismo par — nunca se duplican.
- L3VPN: 1 VRF por PE por cliente, 1 etiqueta de VPN por VRF (no es PWE3), sesiones iBGP en malla completa entre los PE con VRF del mismo cliente.
- El número de AC nunca depende de cuántos equipos tenga el cliente por dentro — depende de cuántos puntos de conexión independientes necesita hacia el proveedor.

**Las 4 pistas confirmadas por un compañero que ya se examinó este curso (enero y junio 2026) — dar énfasis fuerte:**
1. Conformado de tráfico MEF — repite, cambian los números.
2. IPv6 con variante multicast/puente (probablemente MLD en vez de UDP genérico, y un puente en vez de un router en la topología).
3. La matriz completa 802.1Q/ad/ah de comportamiento de puentes.
4. Un ejercicio de VPN donde el enunciado fuerza VPWS por alguna restricción no explícita.

## Qué NO hace falta cubrir (ya dominado, no perder tiempo de episodio en esto)
- Explicación básica de MPLS puro (push/swap/pop, LDP, PHP, RSVP-TE, fast reroute, GMPLS) y de BGP.
- Los "cuatro servicios de RFC 4026" como lista aislada de memorizar — ir directo a VPWS/VPLS/L3VPN con ejemplos.

## Estructura sugerida del episodio (≈20-25 min)
1. Arranque: por qué existen las VPN sobre la red de un operador (motivación), sin repetir MPLS puro.
2. Bloque 1 completo: recorrido rápido de los 8 tipos de pregunta, uno tras otro, con un ejemplo mental de cada uno.
3. Bloque 2: VPWS a fondo (árbol, AC↔PWE3 1:1, conmutación entre varios PWE3 sin AC intermedio).
4. VPLS y H-VPLS (horizonte dividido, malla completa, parche del router).
5. L3VPN y la VRF (etiqueta de VPN vs. PWE3 — remarcar bien la diferencia, es sutil y ha costado esta semana).
6. Combinación L2+L3VPN y compartición de túneles.
7. 802.1ad vs 802.1ah (QinQ vs PBB, el dato del Ethertype compartido 0x88a8).
8. Bloque 3: la receta de triaje + método de equivalencia con el ejemplo mental corto de la oficina de dos edificios.
9. Repaso de las 4 pistas confirmadas de este curso.
10. Cierre: "si solo recuerdas 5 cosas de este episodio..." — una por VPWS, VPLS, L3VPN/VRF, equivalencia, y las pistas confirmadas.
