# Guía de enfoque — Podcast NotebookLM: VPN + teoría corta (ARA)

Este documento no es la teoría en sí (ya la tienes en `Teoria_VPN.pdf` y `ARA-OCR.pdf`) — es una guía para que NotebookLM sepa **qué priorizar** dentro de esos documentos al generar el audio. Súbelo como una fuente más, junto a los otros dos. Actualizado el 28/9/2026 tras una sesión larga de repaso — añade el método de "equivalencia" (la parte que más costó) y el bloque de MEF/CIR.

**Contexto para el podcast:** estudiante de 4º de Ingeniería de Telecomunicaciones, examen de Arquitecturas de Redes Avanzadas (ARA) el viernes 2 de octubre de 2026 (quedan pocos días). Ya domina MPLS a fondo (etiquetas, LDP, PHP, jerarquía) y el método básico de VPWS/VPLS/L3VPN (CE/PE/AC/PWE3/túnel). Lo que más le cuesta ahora es un tipo concreto de problema: cuando el "cliente" de la VPN no es una empresa sencilla, sino algo más complejo (otro operador con su propia red interna, o una topología con routers "frontera" e "internos"). El examen reparte ~30% teoría corta + ~70% problemas, y VPN es el bloque de más peso de los tres recurrentes (junto a BGP e IPv6). **Pide un episodio de unos 20-25 minutos, se escucha en el coche de camino al trabajo.**

## Qué SÍ debe cubrir el episodio (por orden de prioridad)

1. **Vocabulario de arquitectura de acceso (RFC 4664): CE, PE, P, AC, PWE3, túnel.** Es la base de casi todos los problemas de VPN del examen. Explicar qué hace cada uno y por qué el PE es "el que trabaja de verdad" mientras que el P solo transporta.

2. **VPWS vs. VPLS — la comparación más preguntada.** Insistir en la diferencia clave: en VPWS el PE elige el pseudocable mirando solo por qué AC entró la trama (nunca mira la trama), relación PWE3↔AC 1 a 1, y es el propio CE (con RSTP) quien poda bucles. En VPLS el PE se comporta como un conmutador virtual (VSI) que aprende MAC y decide por la MAC destino, lo que obliga a una malla total de PWE3 entre los PE del cliente — y como esa malla tiene bucles por definición, se sustituye RSTP por **horizonte dividido** (split horizon: una trama que entra por un PWE3 nunca sale por otro PWE3). Explicar también H-VPLS como parche de escalabilidad (PW medulares + radiales, nodos MTU).

3. **L3VPN (RFC 4364) y el papel de la VRF.** Cada PE mantiene una VRF (tabla de rutas aislada) por cliente, anuncia prefijos + etiqueta por iBGP a los demás PE del mismo cliente, y la red MPLS solo transporta esa etiqueta. Mencionar que permite IPs solapadas entre clientes distintos.

4. **La "receta" para resolver un problema de examen tipo "monta la red y cuenta los elementos":** ¿el cliente entrega tramas/VLAN o paquetes IP? (L2VPN vs L3VPN). Si es L2VPN, ¿quiere enlaces punto a punto entre sedes concretas (VPWS) o una LAN compartida todos-con-todos (VPLS)? Después, contar explícitamente CE, PE, AC, PWE3 (recordar que van de 2 en 2 por ser unidireccionales), túneles y VRF/VSI según lo que pida el enunciado.

5. **Trama MAC de CE a PE (verificado que cayó en junio 2026):** la trama puede llegar bruta o etiquetada, y la etiqueta (si existe) puede ser delimitadora (la pone el operador para diferenciar abonados) o no delimitadora (VLAN propia del cliente, transparente para el operador). Según la combinación, el PE al encapsular sobre el PWE3: no hace nada, elimina la etiqueta, o inserta otra. Repasar las 4 combinaciones.

6. **Encapsulado de trama al entrar en distintos tipos de puente (verificado que cayó en junio 2026):** trama sin etiquetar entrando en un puente 802.1Q (acepta con PVID o rechaza); trama etiquetada 802.1Q entrando en un puente 802.1ad/QinQ (añade S-TAG encima, apilado); trama etiquetada entrando en un puente 802.1ah/PBB (encapsula la trama entera, MAC-in-MAC, con B-TAG + I-TAG/I-SID). Remarcar la regla mnemotécnica: más VLAN encima = apilado; trama entera envuelta = encapsulado MAC-in-MAC.

7. **802.1ad (QinQ) vs. 802.1ah (PBB) — por qué existe el segundo.** Limitación de 802.1ad: solo 4094 clientes (S-VID de 12 bits) y el núcleo del operador aprende las MAC de los clientes (no escala). 802.1ah lo resuelve separando espacios de MAC (el núcleo solo aprende MAC de puentes frontera) y amplía a 16 millones de clientes (I-SID de 24 bits).

## NUEVO — El método de la "equivalencia" (lo que más le costó hoy, dar bastante tiempo a esto)

Cuando el problema de VPN no es una empresa sencilla con varias sedes, sino algo más enrevesado (otro operador con su propia red interna de routers, o una topología con nodos "frontera" e "internos"), hay un método de 3 pasos para reducirlo siempre al mismo esqueleto CE/PE/AC/PWE3 que ya domina:

1. **Identificar quién es realmente "el cliente" de la nueva VPN.** A veces no es una empresa normal — puede ser otro operador entero (con su propio AS, sus propios routers, su propia red ya interconectada). Da igual lo complejo que sea por dentro: para la VPN nueva, todo ese operador es "un cliente" más.

2. **Reducir los equipos del cliente a sedes/CE, con la regla de oro:** un router o grupo de routers del mismo cliente cuenta como **una sola sede (un solo CE)** si ya están conectados entre sí por la propia red del cliente (aunque sea dando un rodeo de varios saltos) — porque el cliente no necesita la ayuda del nuevo proveedor VPN para hablar consigo mismo. Solo se cuentan como sedes distintas los puntos que **no** tienen ya conectividad propia entre ellos, o que el enunciado marca explícitamente como independientes (por ejemplo, por estar en ciudades distintas, o por decir literalmente "sede central" y "sede" como cosas separadas). El router que da la cara hacia el exterior en cada sede se llama a veces "router frontera": es el que ya tocaba algo fuera de la red del cliente (otro operador, un cliente final...) antes de que existiera la nueva VPN, y ese mismo router pasa a hacer de CE — no hace falta añadir ningún equipo nuevo, ni tampoco dibujar los routers puramente internos del cliente (esos se eliminan del esquema final, ya no pintan nada).

3. **A partir de ahí, aplicar el método normal de siempre:** VPWS → árbol (elegir un hub, contar ramas, recordar que en VPWS la relación AC↔PWE3 es siempre 1:1, así que un hub con *n* ramas necesita *n* AC aunque sea un único CE físico). VPLS → malla completa de VSI/PWE3 entre todas las sedes, 1 AC por sede siempre. Túneles → se agrupan por par de PE usado y se comparten entre servicios distintos si coincide el par de PE (no se duplican).

Ejemplo mental corto para el podcast: una empresa cliente tiene 2 routers en la misma ciudad, ya unidos entre sí por su propio cable. Aunque sean 2 routers físicos, solo hace falta 1 AC ahí — es como una oficina con dos edificios unidos por un cable privado que solo necesita una conexión a internet, no dos.

## NUEVO — Conformado de tráfico MEF (CIR/CBS/EIR/EBS) — probabilidad muy alta este año

Tema de teoría corta, con un ejemplo de cálculo tipo "el cubo que se llena". Aparece en `ARA-OCR.pdf` pág. 163 y ya ha caído (según un compañero) en dos convocatorias seguidas de este mismo curso.

**Los 5 parámetros:** CIR (tasa garantizada), CBS (ráfaga garantizada, en bits, no en bits/s), EIR (tasa extra tolerada sin garantía), EBS (ráfaga extra), CM (si el cliente ya marca el color).

**Los 3 colores:** verde = por debajo de CIR/CBS, garantizado, llega seguro. Ámbar (DEI=1) = por encima, tolerado pero se descarta primero si hay congestión, no se sabe si llega. Rojo = por encima de EIR/EBS, se descarta directamente, nunca se cursa.

**El método de cálculo, siempre en este orden:**
1. `T_total = Fichero(bits) / Rbin` (tiempo que tardaría en enviarse sin límites, con Rbin la tasa real del enlace).
2. `Tasa_verde = Rbin − CIR`, luego `T_verde = CBS / Tasa_verde` (cuánto tarda en llenarse el cubo verde).
3. `Tasa_amarillo = Tasa_verde − EIR` (atajo: reutiliza el resultado anterior en vez de restar tres términos), luego `T_amarillo = EBS / Tasa_amarillo`.
4. Si `T_verde + T_amarillo ≥ T_total` no se trunca nada. Si es menor, se trunca, y el tiempo de descarte es `T_total − T_verde − T_amarillo`.

Insistir en que las unidades del ejemplo del libro son: fichero en octetos ×8 para pasarlo a bits, CBS y EBS en bits (no en bits por segundo, es el error más fácil de cometer).

## Trucos generales de examen y qué ha caído confirmado este curso 2025-26

**Pistas confirmadas por un compañero de clase (ya se presentó a las convocatorias de enero y junio de este mismo curso), dar énfasis fuerte a estas cuatro:**

1. **Conformado de tráfico MEF (ver bloque de arriba)** — repite, cambia solo los números.
2. **IPv6 con variante multicast/puente:** el mismo diagrama de siempre (RS/RA/SLAAC/DAD) pero en vez de terminar con un paquete UDP genérico, puede terminar con algo de "grupo de vecinos" (probablemente MLD) y en vez de un router en la topología, un puente. No confirmado al 100% pero repasar MLD igualmente junto a SLAAC/DAD/ND.
3. **La matriz completa de qué hace cada tipo de puente (802.1d/802.1Q/802.1ad/802.1ah) con cada tipo de trama de entrada** — pregunta de "ir uno a uno diciendo qué pasa". Ya está verificada celda a celda contra `ARA-OCR.pdf` (págs. 7, 128, 144) en el documento `Chuleta_puentes_802.1Q_ad_ah.pdf` de esta misma carpeta — la idea clave para el podcast: un puente que no reconoce una etiqueta la trata como datos y sigue conmutando por MAC (nunca falla), salvo que el puerto esté configurado para rechazar tramas no reconocidas, o que la trama sea demasiado grande. Y el dato más bonito: el B-TAG de 802.1ah usa el mismo Ethertype (0x88a8) que la S-TAG de 802.1ad, por eso un puente 802.1ad puede leer sin saberlo el B-TAG de una trama 802.1ah.
4. **Un ejercicio de VPN donde el enunciado fuerza VPWS** por alguna restricción no especificada — repasar bien el criterio de decisión de servicio (tramas/VLAN → L2VPN; punto a punto sin necesitar LAN compartida → VPWS en vez de VPLS).

**Trucos generales, independientes de la convocatoria concreta:**
- En casi todo problema de VPN, antes de contar nada, hacer el triaje: ¿tramas/VLAN o paquetes IP? (L2VPN vs L3VPN). Si L2VPN: ¿punto a punto entre sedes concretas o LAN compartida todos-con-todos? (VPWS vs VPLS). Elegir siempre la solución más simple que cumpla el enunciado, nunca sobre-diseñar.
- El número de AC nunca depende de cuántos equipos internos tenga un cliente, depende de cuántos puntos de conexión independientes necesita hacia el proveedor (ver el bloque de "equivalencia" arriba).
- Los túneles se comparten entre servicios distintos cuando usan el mismo par de PE — nunca se duplican.
- En problemas de BGP, la primera subpregunta casi siempre es "número y tipo de sesiones" — 1 eBGP por enlace que cruza frontera de AS, n(n−1)/2 sesiones iBGP en malla completa dentro de cada AS (salvo que haya reflectores de rutas).

## Qué NO hace falta cubrir (ya lo domina, no perder tiempo del episodio)

- Explicación básica de qué es MPLS, push/swap/pop, LDP, penultimate hop popping, apilado de etiquetas genérico, RSVP-TE, fast reroute, GMPLS. Todo esto ya lo tiene trabajado a fondo.
- Los "cuatro servicios de RFC 4026" como lista teórica aislada — mejor ir directo a VPWS/VPLS/L3VPN con ejemplos.

## Puntos que su compañero confirmó que cayeron en la convocatoria de junio 2026 (dar énfasis especial)

- Ejercicio de VPN con 4 sedes (2 clientes × 2 sedes por ciudad), tecnología ya decidida (VPWS dada, no había que elegirla) — pedía dibujar topología, justificar conexiones y asignar IPs.
- Pregunta de trama MAC CE→PE con su etiquetado (ver punto 5 arriba).
- Pregunta de encapsulado 802.1Q/802.1ad/802.1ah al entrar en distintos puentes (ver punto 6 arriba).

## Estructura sugerida para el episodio (≈20-25 min)

1. Arranque rápido: por qué existe VPN sobre MPLS (motivación de operador, no repetir la parte de MPLS puro).
2. Vocabulario CE/PE/P/AC/PWE3/túnel con un ejemplo mental sencillo (una empresa con dos sedes).
3. VPWS a fondo, con un ejemplo de 3 sedes (árbol, hub, relación AC↔PWE3 1:1).
4. VPLS a fondo, insistiendo en el horizonte dividido y por qué sustituye a RSTP.
5. L3VPN y VRF, comparando brevemente con L2VPN.
6. **El método de la "equivalencia"** (bloque nuevo) — cuando el cliente es complejo (otro operador, routers frontera vs. internos), con el ejemplo mental de la oficina de dos edificios.
7. La receta de decisión para un problema de examen (L2 vs L3, VPWS vs VPLS).
8. **Conformado de tráfico MEF/CIR** (bloque nuevo) — el método de las 4 fórmulas, remarcando las unidades.
9. **Trama CE-PE y matriz de encapsulado de puentes** (802.1Q/ad/ah) — mencionar que hay una chuleta en PDF ya verificada, y el dato del Ethertype compartido 0x88a8.
10. **Repaso rápido de las 4 pistas confirmadas de este curso** (MEF, IPv6 multicast/puente, matriz de puentes, VPN→VPWS forzado) y los trucos generales de examen.
11. Cierre: resumen de 30 segundos tipo "si solo recuerdas cinco cosas de este episodio..." (una por cada bloque grande: CE/PE/AC/PWE3, VPWS vs VPLS, equivalencia, MEF, matriz de puentes).
