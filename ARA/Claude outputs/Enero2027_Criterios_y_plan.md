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
> E2: 2 sedes en una ciudad y 1 en las otras, cada una con 1 subred IPv6.
> Suponiendo que la compañía operadora solo da servicio **L2VPN**, se pide: diseñar la red virtual indicando los equipos, cómo se implementará el AC, y asignar el direccionamiento que sea necesario.

**Solución de clase:**
- *"Dado que es L2VPN, se puede usar VPLS o VPWS. Vamos a escoger **VPWS**"*, *"porque solo me hace falta mirar la boca por la que entra"*.
- *"En este ejercicio **hay que explicar**. El dibujo no te puntúa."*
- En cada sede de E1: VLAN 100/200 → **802.1Q** → **802.1ad (CE)** → PE. E2 tiene **routers** (sus sedes son subredes IPv6).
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

---

## 4. Plan hasta el 8 de enero

| Semana | Bloque | Qué hacer |
|---|---|---|
| **10-16 dic** | **IPv6** | Rehacer el SLAAC de clase sin mirar, con notación compacta y todos los campos. Variante del switch. Router que arranca (General Query → RA). MLD con router y apagado repentino. Asignar ULA explicando los 40 bits |
| **17-23 dic** | **VPN** | El ejercicio "cae seguro" en L2VPN (VPWS con 802.1ad delimitadora) y el de octubre en L3VPN (CE router + 802.1Q). **Dibujar siempre la trama** con valores. **Hacer siempre el direccionamiento** |
| **24-30 dic** (Navidad, ritmo suave) | **BGP + teoría de clase** | Escenario 2.3, ex201501/ex201412, ex201812: sesiones y vectores hasta que salgan rápido. Repasar la tabla de la sección 3.4 |
| **31 dic-7 ene** | **Simulacros** | 2 o 3 exámenes completos cronometrados (MEF + IPv6 + BGP + VPN). Revisar los fallos de la sección 2 antes de cada uno |
