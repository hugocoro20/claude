# ARA, examen del 8 de enero de 2027: criterios del profesor, pistas de clase y plan

Este documento junta tres fuentes:
1. **La revisión de octubre**: lo que te corrigió el profesor.
2. **Los apuntes de clase de tu amigo** (diciembre de 2026, fotos en `ARA/Apuntes_amigo_dic2026/`): lo que el profesor dijo que "cae seguro" o "lo voy a preguntar".
3. **La estructura de los últimos exámenes.**

Páginas = numeración impresa del libro ARA-OCR (en el PDF, +3).

---

## 1. Estructura esperada (octubre 2026, la más reciente)

| Bloque | Valor en octubre | Tu nota |
|---|---|---|
| Ejercicio de cálculo MEF (EBS mínimo para no truncar) | 2 | **2 (perfecto)** |
| IPv6: diagrama de mensajes (equipo inicialmente apagado → flujo multicast; y qué pasa si se apaga de repente) | 1,5 | Parcial |
| BGP: ejercicio de vectores "de los exámenes antiguos" | 1,5 | 0,2 |
| VPN: L3VPN basada en PE, 3 ciudades, 2 clientes, 1 puerto libre: solución 2,5 + trama 1,5 (o 1) + direcciones 1,5 (o 1) | ~5 | Casi nada |

En octubre **no hubo teoría corta**: la sustituyó el ejercicio de BGP. Pero el profesor va dejando preguntas de teoría en clase (sección 3), así que puede volver.

---

## 2. Lo que te corrigió en la revisión (no repetir)

### IPv6
- **Rellena todos los campos de todas las tramas.** Te faltó una IP destino.
- **El router no cambia la IP origen.** En el flujo multicast pusiste la del router; es **la del equipo que emite**. Al cruzar un router solo cambian las MAC.
- **Notación: sin ceros a la izquierda.** `2001:db8::211:22ff:fe33:440b`, nunca `2001:0db8:…`.
- **Si el que arranca es el router**: antes de nada manda una **General Query** (MLD, a `FF02::1`) y **después el RA**.
  - General Query: link-local del router → `ff02::1` (MAC `33:33:00:00:00:01`), ICMPv6 tipo 130, dirección multicast `::`. Por cada interfaz.
  - Los equipos que escuchan algún grupo contestan con un Report (tipo 131) al propio grupo, desde su link-local.
  - Después el RA (tipo 134) a `ff02::1` con el prefijo; los equipos montan su ULA/global y hacen DAD.
  - Por qué: primero pregunta qué grupos multicast interesan en cada enlace; después anuncia el prefijo.
  - No confundir con el caso en que arranca un **equipo**: DAD link-local → RS → RA → DAD ULA/global.
  - **Contrastado con las RFC:** RFC 2710 sec. 4 (*"On startup, a router SHOULD send [Startup Query Count] General Queries… on all attached links"*, a `FF02::1` con dirección multicast 0); RFC 4861 sec. 6.2.4 (hasta 3 RA no solicitados al activarse). La RFC no fija el orden entre los dos: **GQ → RA es el criterio del profesor**.
  - RFC 4861 sec. 6.2.6: la respuesta a un RS puede ir en unicast solo si el RS no salió de `::`; *"the usual case is to multicast the response to the all-nodes group"*. Con RS desde `::`, el RA va a `FF02::1` (como en clase).
  - Matices de la norma que el profesor no dibuja: el router también hace DAD de sus direcciones (RFC 4862) y los equipos se apuntan al nodo solicitado (Report) antes del DAD.

### VPN
- **"Si es L3VPN, el CE tiene que ser un router; la VLAN no se transporta."** Para este profesor no hay discusión: **L3VPN ⇒ CE router**. La VLAN muere en el CE.
- **La trama hay que dibujarla**, campo a campo y con valores concretos. Describirla en genérico no puntúa.
- **El direccionamiento** son 1-1,5 puntos casi mecánicos: hay que dejar tiempo para él.

### BGP
- 0,2. Hay que practicar vectores hasta que salgan rápido.

---

## 3. Lo que ha dicho en clase este curso (apuntes de tu amigo)

### 3.1 VPN: "CAE SEGURO" (foto 6)

> Hay 2 empresas con sedes en distintas ciudades C1, C2, C3. El PE solamente tiene 1 boca libre.
> E1: 1 sede en cada ciudad, con VLAN 100 → 1 subred IPv6 y VLAN 200 → 1 subred IPv6.
> E2: 2 sedes en C1 y 1 en C2 y en C3 ("1 subred IPv6"; ambiguo: una por sede o una para todas; en enero de 2026 decía "cada sede de E2 contiene una subred").
> Suponiendo que la compañía operadora solo da servicio **L2VPN**, se pide: diseñar la red virtual indicando los equipos, cómo se implementará el AC, y asignar el direccionamiento que sea necesario.

> **Aclaración de Hugo (29/12):** el **enunciado es tal cual el del profesor**, pero el **dibujo es un intento del compañero** y no vale como solución. Las anotaciones de al lado, sin confirmar si son del profesor o suyas. No usar esta "solución" como criterio.

**Lo anotado en la foto:**
- *"Dado que es L2VPN, se puede usar VPLS o VPWS. Vamos a escoger **VPWS**"*, *"porque solo me hace falta mirar la boca por la que entra"*.
- *"En este ejercicio **hay que explicar**. El dibujo no te puntúa."*
- En cada sede de E1: VLAN 100/200 → **802.1Q** → **CE puente** → PE. En el dibujo el CE es **802.1d en C1 y C3** (el AC es la boca, no hace falta etiqueta) y **802.1ad en C2** (dos AC en la misma boca, separados por etiqueta de servicio). E2 tiene **routers** (sus sedes son subredes IPv6).
- *"Voy a tener **2 etiquetas de servicio**: una externa Δ con interna 100 o 200, y otra externa B con interna 100 o 200."*
- *"Δ: **etiqueta delimitadora, la pone el CE**. Transporte bruto o etiquetado según convenga."*
- *"En las ciudades 1 y 3 **el AC es la boca**. En la 2, **el AC es la etiqueta**."* (Donde hay más de una cosa que meter por el único puerto, la etiqueta delimitadora identifica el AC.)

**Lo que esto te dice:** el diseño que hiciste en octubre (CE 802.1ad que apila una S-TAG delimitadora) es **justo el de este ejercicio, pero en L2VPN**. La regla:
- **L2VPN (VPWS/VPLS):** CE puente válido; el 802.1ad pone la S-TAG delimitadora y la VLAN del cliente viaja dentro.
- **L3VPN:** CE router; la VLAN muere en el CE y al PE solo llega IP con una etiqueta delimitadora 802.1Q por sede.

### 3.2 IPv6: "ESTO CAE SEGURO" (fotos 7 y 8)

El ejercicio SLAAC de enero (exaara2526-1c P3), resuelto en clase:
- MAC `00:11:22:33:44:5i`, con i = A, B, C, 1, 2. *"Toda FF va a 33:33."*
- **ULA elegida en clase:** `FC42:7123:ABF1::/48` (los 40 bits aleatorios: `42:7123:ABF1`). Subred 1 y subred 2.

| Equipo | Dirección |
|---|---|
| R (interfaz 1) | `FC42:7123:ABF1:1:211:22FF:FE33:4451` |
| A | `FC42:7123:ABF1:1:211:22FF:FE33:445A` |
| R (interfaz 2) | `FC42:7123:ABF1:2:211:22FF:FE33:4452` |
| B | `FC42:7123:ABF1:2:211:22FF:FE33:445B` |

Secuencia y tramas, tal como las dibujó:
1. **RS:** `::` → `FF02::2`; MAC `00:11:22:33:44:5A` → `33:33:00:00:00:02`.
2. **RA:** `FE80::211:22FF:FE33:4451` → **`FF02::1`**; MAC `00:11:22:33:44:51` → `33:33:00:00:00:01`. **Ojo: en clase lo mandó a todos los nodos**, no en unicast. Usa esto en el examen.
3. **DAD:** `::` → `FF02::1:FF33:445A`; MAC `00:11:22:33:44:5A` → `33:33:FF:33:44:5A`.
4. **UDP (A → B):** `FC42:7123:ABF1:1:…:445A` → `FC42:7123:ABF1:2:…:445B`; MAC A → MAC R1 (`…:51`).
5. **NS del router** (para conocer la MAC de B): `FC42:7123:ABF1:2:…:4452` → `FF02::1:FF33:445B`; MAC `…:52` → `33:33:FF:33:44:5B`.
6. **NA de B:** `…:445B` → `…:4452`; MAC `…:5B` → `…:52`.
7. **UDP reenviado** a B (misma IP, trama nueva).

**Variante que empezó y no terminó (foto 8):** A y B unidos por un **switch**, sin router. *"Se utilizan las locales al enlace."* DAD: `00:11:22:33:44:5A` → `33:33:FF:33:44:5A`, `::` → `FF02::1:FF33:445A`. Link-local de A `FE80::211:22FF:FE33:445A`, de B `FE80::211:22FF:FE33:445B`.

**Otra variante que mencionó:** un router entre A y B/C y A envía tráfico multicast (el de 2025-2c P3).

**ULA (foto 1, pág. 74):** *"En el examen, si preguntan asignar direcciones localmente únicas (porque lo voy a preguntar), al menos decir que **algunos bits se escogen aleatoriamente**."* Son 40 bits; si se juntan dos empresas, la probabilidad de colisión es **1/2⁴⁰**.

### 3.3 BGP (foto 4: escenario 2.3 de prácticas)

AS A (R1, R2), B (R3, R4), C (R6, R7, R8), D (R5, R9), E (R10).
- *¿Quién necesita BGP?* A, B, C, D. Si todos tienen BGP, todos necesitan AS: **13 sesiones**.
- *En IPv4, aunque los AS sean clientes, tienen que usar BGP; en IPv6 los clientes no.* Si A y E son clientes con IPv6: **8 sesiones**.
- Vectores entre A y B (R3 → R2): B (`B`), D (`B D`), E (`B D E`), C (`B C`), A (`B C A`, que A descartará).
- *¿Qué cambia si A es cliente?* R2 → R3 solo anuncia **A**. En IPv4 se anuncia solo a sí misma; en IPv6 no anuncia nada.
- *Para que R4 mande todo el tráfico por un sitio:* **LOCAL_PREF** mayor en ese enlace.

### 3.4 Preguntas de teoría que dejó caer en clase

| Pregunta | Respuesta (según apuntes) | Página |
|---|---|---|
| ¿Por qué el vecino LDP con la **loopback** más alta inicia la sesión TCP? | Porque la sesión sobre loopback no depende de un enlace: si cae uno, no se pierde todo. Igual que en BGP | 103 |
| ¿Por qué en **eBGP** no establecemos la vecindad con la loopback? | Porque entre vecinos eBGP normalmente hay un único enlace directo: no hay rutas alternativas, no tiene sentido | 103 |
| ¿Por qué LDP/BGP sobre **TCP** y no UDP? | 1) UDP no da fiabilidad (los HOLA en UDP son cortos y periódicos); 2) dos equipos BGP pueden no estar directamente conectados y la sesión cruza routers intermedios | 102-103 |
| ¿Cómo consigue fiabilidad **RIP**? | Siendo pesado: repitiendo la información periódicamente | 102 |
| ¿Cómo descubre LDP a sus vecinos? | Directos: HOLA a UDP 646, IP `224.0.0.2` (multicast). No directos: HOLA UDP 646 unicast | 102 |
| ¿Por qué la etiqueta no puede ser la misma (p. ej. 462) en todo el camino? | Requeriría un mecanismo de **unicidad** de etiquetas en toda la red; por eso se cambian salto a salto | 103 |
| ¿Ventajas de usar **direcciones privadas** dentro del AS con MPLS? (son 2) | 1) **No soy alcanzable desde fuera**; 2) **no consumo direcciones públicas**. Solo las patas exteriores de los routers BGP llevan públicas. Con MPLS el núcleo conmuta por etiquetas y no ve la IP | 118 |
| ¿Idea de **GMPLS**? | Separar las funciones de **conmutación** del **control de etiquetado**; las "etiquetas" pueden ser longitudes de onda, posiciones TDM, puertos… | 118 |
| ¿Dónde van OSPF e IS-IS? | OSPF sobre IP; IS-IS directamente sobre la capa de enlace | 102 |
| Valle libre, Pakistán (preguntas de enero de 2026) | Ver `Repaso_teoria_final.pdf` | 55-56 |

### 3.5 Nuevo material de clase (16-17 de diciembre)

Archivos en `ARA/Apuntes_amigo_dic2026/`: `VPN_L3VPN_resuelto_en_clase.pdf`, `Preguntas_teoria_y_IPv6_clase.pdf`, `foto9_escenario_practica5.jpg` y los audios con su transcripción (`transcripcion_audios_16-17dic.txt`).

**Lo que dijo el profesor (audios):**
- *"Ya os he dicho todas las preguntas del examen."* Ha repasado en clase preguntas de exámenes anteriores.
- Avisó de que los repetidores que no van a clase suspenden. **Ojo con la fecha:** en el audio se oye "8 de enero" y "18 de enero"; **confirmar la fecha oficial del examen.**
- En la práctica 5 preguntó a los alumnos cómo se configuraban los atributos de OSPF y no supieron responder. Insiste en **capturar tráfico en los enlaces de la práctica 5 (Wireshark), "porque lo voy a preguntar en el examen"**.

**Práctica 5 (foto 9):** tres PE con VRF en triángulo, cada uno con un CE y un equipo, acceso por VLAN. Pregunta: **"¿Qué formato de trama va por ahí?"**, señalando el **enlace entre dos PE**. Respuesta esperada: `[Ethernet: MAC PE → MAC PE vecino] [etiqueta de túnel MPLS] [etiqueta VPN] [IPv6: origen y destino de los equipos] [datos] [CRC]`. Por el **acceso** (CE–PE) va en cambio `[Ethernet] [802.1Q con la VLAN] [IPv6] [datos] [CRC]`.

#### La VPN de octubre, resuelta por el profesor (`VPN_L3VPN_resuelto_en_clase.pdf`)

Enunciado: 3 ciudades, 2 empresas (E1 = E2) con 2 sedes por ciudad, 1 subred IPv6 por sede, y los PE con una sola boca libre.

> **Ojo: esa es la versión simplificada de clase.** El enunciado real de octubre (reconstruido con lo que Hugo grabó al salir del examen y con su dibujo) tenía **2 VLAN por sede (100 y 200)**, conectadas a un **conmutador 802.1Q**. Las empresas eran idénticas y las sedes también. Pedía **L3VPN basada en PE** y había un solo puerto de PE libre por ciudad. Apartados: solución (2,5), trama CE–PE con **cómo se identifica el tráfico y cuántos valores puede tomar ese campo** (1-1,5; confirmado por Hugo), direccionamiento IPv6 (1-1,5). El texto literal no se conserva.

- **Por cada subred pone un router de salida y luego un CE: 1 CE por sede.**
- Los 4 CE de una ciudad van a un **puente agregador** delante del PE. Cada CE tiene **su etiqueta** (q1, q2, q3, q4): las etiquetas identifican **el AC**.
- *"¿Puedo poner en empresas distintas la misma etiqueta (q1 y q2)?"* **No**: al llegar al PE se mezclarían.
- En cada PE, **VRF1** (E1) y **VRF2** (E2).
- *"Dos clientes de VPN pueden poner las mismas direcciones IP"* (los separan las VRF).
- Recuento que hizo: **el P tiene 6 etiquetas de túnel** (3 PE × 2 sentidos); 6 caminos entre VRF; **3 túneles** (o 4, "comprobar"); **12 etiquetas** (2 × 6).
- **"Lo voy a preguntar: el formato de trama que entra por esa boca."** Trama dibujada: `P (preámbulo) | DA | SA | etiqueta 802.1Q (la del AC) | IP origen | IP destino | TCP | CRC`.
- Variante: dos routers conectados a un puente y a la VRF *"se podría hacer, pero si etiquetas en el PE, las tramas que van de router a router no las pillas: conceptualmente incorrecto, aunque se podría hacer"*.
- Subredes: anotó **14** en E2 y **15** en E1, localmente únicas, con un *"¿por qué?"* pendiente. Al pasar a VPLS: **"¿Cuántas subredes IP tiene E1? 7"**. Hay que poder justificar el número en cada diseño (LAN de cada sede + enlaces router–CE + enlaces CE–PE según el caso).
- *"Hemos utilizado 3 routers (VRF) por empresa. Al menos 1 P habría que poner."*

**La misma con VPLS ("¿por qué no VPWS y VPLS? Vamos a hacerlo"):**
- Routers de cada sede con subinterfaces etiquetadas (`.q100` para una empresa, `.q200` para la otra) hacia un puente → PE con **VSI1 y VSI2**.
- **"Los VSI tienen que estar en malla total, ya que aplican el horizonte dividido."**
- **"¿Cuántos AC hay? 1 por comunicación CE–PE."**
- **"¿Etiqueta delimitadora o no? Sí, la pone la operadora."**
- **"Las etiquetas aquí no son dominio de difusión, son AC."**
- Rechaza un diseño en el que el tráfico entre sedes de la misma ciudad pasa **sin etiquetar** por el puente.

**Solución solo con IEEE** (página 3): puentes 802.1d en las sedes, 802.1Q que separan las empresas con `.q100`/`.q200` y un 802.1d central.

#### Preguntas de teoría que hizo en clase (`Preguntas_teoria_y_IPv6_clase.pdf`)

| # | Pregunta | Respuesta (apuntes + libro) |
|---|---|---|
| 1 | En MPLS, ¿cómo se resuelve el descubrimiento de vecinos? | LDP envía **HOLA a una dirección multicast** (UDP 646, `224.0.0.2`) a los vecinos directos; a los no directos, HOLA unicast (pág. 102) |
| 2 | ¿Y en BGP? | Los vecinos **se configuran a mano** (`neighbor …`, como en las prácticas). Si están directamente conectados se usa la IP del enlace; si están lejos, la loopback |
| 3 | Diferencias que pides al protocolo intradominio y al interdominio | **Pág. 36, "Función de coste":** intradominio → una única métrica y un coste por ruta que se minimiza. Interdominio → **varias métricas** a lo largo de la ruta, **no puede existir un coste directo**; se sustituye por una **función compleja** que combina características de la ruta en una **preferencia** (políticas) |
| 4 | ¿Por qué queremos que un protocolo sea lento? | **Pág. 150, "Protocolos lentos":** son los que tienen pocas necesidades de latencia y tasa; **pueden implementarse en software, lo que facilita su actualización**. Restricciones: ≤10 tramas/s, ≤10 protocolos lentos, tramas ≤128 octetos, **nunca atraviesan conmutadores** y **nunca van etiquetadas con VLAN** |
| 5 | ¿Cómo da soporte la 802.3ah a la comprobación de continuidad? | **Págs. 151-153:** la OAM de 802.3ah es un **protocolo lento** (subtipo 3, Ethertype `0x8809`, destino `01:80:c2:00:00:02`). Los extremos del enlace intercambian **periódicamente tramas OAM de información** (sin esperar respuesta) |
| 6 | ¿Cómo me doy cuenta de que se ha perdido la continuidad? | Porque **dejan de llegar las tramas OAM**: **5 s sin recibir tramas** = pérdida de conectividad (pág. 153) |
| 7 | Alternativas de un operador para un núcleo de transporte con ingeniería de tráfico | **MPLS** (LSP con encaminamiento explícito, RSVP-TE: cada LSR pone sus etiquetas) y la alternativa IEEE **802.1Qay (PBB-TE)**, puentes de dorsal con ingeniería de tráfico (pág. 143) |

#### Ejercicio de IPv6 hecho en clase (misma hoja)

- Red: un router R, dos switches, equipos A1, B1 (en el primer switch) y A2, B2 (en el segundo). Las MAC empiezan por `0c:00:00`. **SLAAC.**
- Direcciones: A en `fc12:3456:7890:10::/64` y B en `…:20::/64`; A1 = `fc12:3456:7890:10:e00:ff:fe00:a1/64`.
- **¡Ojo con el EUI-64!** MAC `0c:00:00:00:00:a1` → `0e:00:00:ff:fe:00:00:a1`. El bit U/L se **invierte** (`0c` → `0e`); no es siempre `00` → `02`. Regla general: **sumar 2 al primer byte si el bit está a 0, restarlo si está a 1**.
- **A1 → B1, "¿qué pasa por todos los latiguillos?":**
  - **No hay descubrimiento de router** (ya se hizo SLAAC y A1 conoce la MAC del router). A1 lo manda al router **con una etiqueta** (A y B están en VLAN distintas sobre el mismo switch).
  - El router hace **descubrimiento de vecinos**: NS a la multicast de nodo solicitado de B1 (`ff02::1:ff00:b1`, MAC `33:33:ff:00:00:b1`).
  - B1 responde: IP origen B1, IP destino R, MAC origen B1, MAC destino R.
  - El paquete: IP origen A1, IP destino B1, MAC origen A1, MAC destino R (y después del router a B1).

---

## 4. Plan hasta el 8 de enero

| Fechas | Bloque |
|---|---|
| 26-27 dic | Cerrar BGP: Dic 2018 (IPv4 e IPv6) y Jun 2019 |
| 28 dic-1 ene | **VPN** (la mitad del examen): L3VPN de octubre, L2VPN "cae seguro", trama dibujada y direccionamiento |
| 2-3 ene | Teoría de clase (LDP, OAM 802.3ah, protocolos lentos, valle libre, Pakistán) y un cálculo MEF de repaso |
| 4-7 ene | Simulacros cronometrados y repaso de fallos |
