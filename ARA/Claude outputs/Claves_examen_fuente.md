# Claves para el examen de ARA (2 de octubre de 2026): estructura, IPv6 y VPN

Documento fuente para NotebookLM. Resume todo lo practicado en las sesiones de repaso, con las correcciones verificadas en el libro ARA-OCR. **Páginas = numeración impresa del libro.**

---

## 1. Estructura de los últimos exámenes

| Bloque | 2025-2c | 2025-26 1ª conv. (enero) | 2025-26 2ª conv. (junio, según un compañero) |
|---|---|---|---|
| Teoría corta | MPLS protección local/restauración; bucles en MPLS; cliente IPv4 con 2 ISP sin AS | BGP valle libre; incidente de Pakistán | MEF (CIR/CBS/EIR/EBS); matriz de puentes 802.1Q/ad/ah |
| Diagrama IPv6 | MLD (A emite a FF3E::1, B y C entran y salen) | SLAAC (A apagado, direcciones localmente únicas, hasta un UDP) | SLAAC calcado del de enero |
| VPN grande | L3VPN + VLAN extendidas pasando por S1: equipos, AC, PWE3, túneles, formato de paquete, subredes | CE solo routers, un solo puerto de PE: solución, trama del AC, direcciones IPv6 | VPWS impuesta, 4 sedes y 2 clientes: dibujar, justificar, asignar IP, trama CE->PE con etiquetado |
| Vectores de camino BGP | No | No | No |

**Patrón:** siempre un **diagrama de mensajes IPv6** (unos 2 puntos), siempre una **VPN grande con apartados** (4 o 5 puntos, casi siempre con **trama del AC** y **direcciones IPv6**) y **2 o 3 preguntas cortas de teoría**. Los vectores de camino de BGP llevan más de dos años sin caer.

En la revisión de junio, el profesor comentó que el diagrama IPv6 podría **terminar en algo de multicast (MLD)** en lugar de en un paquete UDP, y llevar **un puente en lugar de un router**. En un audio de septiembre, el compañero dijo que, por lo que el profesor dejó caer en la revisión, cree que mañana pueden volver a caer MEF, SLAAC, la matriz de puentes y una VPN donde el enunciado obligue a usar VPWS. Es una predicción, no un examen ya hecho. Lo único que de verdad se ha repetido es el diagrama SLAAC (enero y junio).

---

## 2. IPv6: claves del diagrama de mensajes

### 2.1 Cómo reconocer el tipo de ejercicio

- **Resolución de direcciones (ND):** "A ya tiene su dirección y quiere mandar un paquete a B". No se enciende nada.
- **SLAAC:** "A está apagado" o "se enciende".
- **MLD:** "flujo multicast a FFxx::, en t1 empieza a recibirlo, en t2 deja de recibirlo".
- **Asignación de direcciones:** "asigne cuantas direcciones globales agregables sean necesarias".

### 2.2 Cálculos que siempre hacen falta

- **EUI-64 modificado:** partir la MAC en dos mitades, insertar FF:FE en medio e invertir el bit U/L (el segundo bit menos significativo del primer octeto). Ejemplo: MAC 00:11:22:33:44:0B da el identificador de interfaz 0211:22FF:FE33:440B, y la link-local FE80::211:22FF:FE33:440B.
- **Multicast de nodo solicitado:** FF02::1:FF seguido de los **últimos 24 bits** del identificador de interfaz. En el ejemplo, FF02::1:FF33:440B.
- **MAC multicast:** 33:33 seguido de los **últimos 32 bits** de la IP multicast. En el ejemplo, 33:33:FF:33:44:0B. FF02::2 da 33:33:00:00:00:02. FF02::1 da 33:33:00:00:00:01.
- La correspondencia **no es biunívoca**: FF3E::1 también da 33:33:00:00:00:01, la misma MAC que FF02::1.
- El nodo solicitado y su MAC son **los mismos** para la link-local y para la global, porque solo dependen del identificador de interfaz.

### 2.3 SLAAC, trama a trama

1. **DAD de la link-local:** NS (tipo 135). IP origen **::**, IP destino el nodo solicitado, MAC destino 33:33:FF más los 24 bits. El contenido lleva como **target** la dirección que se comprueba. Si nadie contesta, la dirección es única.
2. **RS (tipo 133):** IP origen **::**, IP destino **FF02::2**, MAC destino **33:33:00:00:00:02**. Sin opción de MAC, porque el origen es ::. Lo dice la diapositiva de la página 83: "ICMPv6 133 del :: al FF02::2". El profesor pregunta en la diapositiva "¿Por qué ::?". Respuesta razonable: el router no necesita la IP para contestar, le basta la MAC origen de la trama.
3. **RA (tipo 134):** IP origen la **link-local del router**. Según la misma diapositiva, el RA que responde a un RS va "**a la unicast demandante**": MAC destino la del equipo y destino su link-local. El RA **periódico** es el que va a FF02::1. Lleva el prefijo (flags L y A), la MTU, el flag de autoconfiguración y la MAC del router.
4. **Dirección global o localmente única** = prefijo del RA + el mismo identificador de interfaz.
5. **DAD de la global:** igual que el primero, mismo nodo solicitado, solo cambia el target.
6. **Primer dato:** si pasa por un router, hay **dos tramas**. La IP origen y destino no cambia nunca; la trama se reescribe en cada salto. No hace falta NS hacia el router, porque el RA ya traía su MAC.

### 2.4 MLD

- **Report (131):** va **al propio grupo** (por ejemplo, FF3E::1), con origen la **link-local**.
- Si el grupo ya está activo en ese segmento, el nuevo equipo **se une en silencio**.
- **Done (132):** va a **FF02::2**. Solo lo manda el que envió el último Report.
- Tras un Done, el router manda una **Query específica (130) al propio grupo**. Si nadie contesta, deja de reenviar el flujo. La Query general va a FF02::1.
- Los **datos** del flujo llevan como origen la **dirección global** del emisor (FF3E tiene ámbito E, global, y cruza routers). Los mensajes MLD van siempre desde **link-local**.
- Los receptores no necesitan dirección global para MLD; solo aparece su link-local.
- Variante probable: **SLAAC que termina en MLD**. Primero todo el SLAAC del equipo que se enciende y después su Report.
- Si hay **un puente** en lugar de un router: el puente **no cambia las tramas** (no es un salto IP) y solo **aprende las MAC**. Sin router no hay RA, así que solo habría link-local.

### 2.5 ND simple

- NS a la multicast de nodo solicitado del destino, con origen la propia IP y la propia MAC como opción.
- NA en **unicast** directo (flags S y O).
- Pregunta trampa de siempre: ¿hace falta broadcast FF:FF:FF:FF:FF:FF? **Nunca** en IPv6.

### 2.6 Asignación de direcciones (páginas 72, 73 y 80)

- Operador: un **/32** del RIR. Cliente: **/48** por defecto, o **/64** si solo tendrá una subred. Cada subred final: **/64**.
- Punto a punto: **/127**. Loopbacks: **/128**. Accesos del cliente: se recomienda **no numerarlos** (solo link-local).
- El /N de una dirección de interfaz indica **la subred en la que está la interfaz**, no que la dirección sea "final". Por eso una LAN va con /64.
- **Multihoming en IPv6:** "cada interfaz de los equipos del cliente tendrá 2 direcciones UGA", una de cada operador. Cada operador "solo anuncia su /32". El cliente **no necesita AS ni BGP** (en IPv4 sí).
- Si un router CE corta VLAN, **cada VLAN de cada sede es un /64 distinto**.

---

## 3. VPN: claves y trampas

### 3.1 Primera pregunta siempre: ¿qué quiere el cliente?

- **Extender dominios de difusión (VLAN)** -> nivel 2: VPWS o VPLS, con **CE puentes**.
- **Unir subredes IP** -> nivel 3: L3VPN, con **CE routers**.
- **¿Qué tipo de CE impone el enunciado?** Es la restricción que lo decide todo.

### 3.2 Los servicios

- **VPWS:** el PE es "ciego". Cada AC se une a **un** PWE3 ("nunca un PWE3 desemboca en más de un AC, ni más de un AC en un PWE3"). Con **CE puentes** no se hacen bucles entre ellos (RSTP los cortaría), así que topología en **árbol o estrella**: el CE central tiene tantos AC como ramas. Con **CE routers** se emulan enlaces punto a punto. Un PE intermedio puede conmutar de PWE3 a PWE3.
- **VPLS:** una **VSI por cliente y PE** que aprende MAC. **Malla completa** de PWE3: n(n-1)/2. **Horizonte dividido**: lo que llega por un PWE3 nunca se reenvía por otro PWE3. **Un AC por CE.**
- **L3VPN basada en PE:** una **VRF por cliente y PE**. Sesiones **MP-iBGP** entre PE (malla). **Una etiqueta VPN por VRF.** RD para distinguir prefijos repetidos entre clientes. **Sin PWE3 ni VSI.** El CE es un router.
- **L3VPN basada en CE:** el PE es **igual que en VPWS** (AC-PWE3-AC). El CE tiene que ser **router**.

### 3.3 Cómo contar

- **Un PE por ciudad**, compartido por todos los clientes de esa ciudad.
- **Un CE por sede.** Si el equipo que ya hay sirve, él mismo es el CE. Si el enunciado impone otro tipo, el CE es un equipo nuevo.
- **Túneles: por pares de PE**, compartidos entre clientes. Si se piden unidireccionales, el doble.
- **PWE3:** uno por enlace emulado (bidireccional). Dos unidireccionales.
- **Etiquetas:** la de túnel cambia en cada salto y se quita en el penúltimo (PHP). La de PWE3 o VPN es fija de extremo a extremo.
- Misma ciudad y mismo PE -> conmutación local, sin PWE3 ni túnel.
- Si el enunciado es ambiguo (ciudades, si se quitan los enlaces internos), **escribir la hipótesis** al principio.

### 3.4 Trampas de examen

- **CE router y VLAN (enero 2026):** el **CE router corta el dominio de difusión**. Las VLAN no se pueden extender con ningún servicio. Limitación: cada VLAN de cada sede es una subred distinta. Por eso se elige L3VPN basada en PE: VPLS no recuperaría el nivel 2 y costaría una malla de PWE3 para nada. Si el router hiciera bridging, se saltaría la restricción.
- **Un solo puerto de PE:** se pone un **agregador**. Si los CE son routers, basta un **802.1Q**, porque los routers ya quitaron las VLAN del cliente y no hay nada que apilar. Si los CE son puentes y las empresas repiten VLAN, hace falta **802.1ad** (S-TAG distinta por empresa).
- **El AC es la VID delimitadora** en el puerto del PE: VID 10 para la empresa 1 y VID 20 para la empresa 2. El PE elige la VRF por el AC.
- **Regla de etiquetas:** hay etiqueta donde varios comparten cable, y no la hay donde el cable es de uno solo.
- **El CE que tiene que poner la S-TAG debe ser 802.1ad**, porque un 802.1Q no puede apilar.
- **Trama CE->PE:** DA (MAC del PE), SA (MAC del CE), TPID 0x8100, PCP, DEI, **VID** (identifica el AC, tantos valores como clientes en el puerto), Ethertype 0x86DD, paquete IPv6, relleno y **FCS (CRC)**. Las VLAN del cliente no aparecen si el CE es un router.
- **Paquete en el PWE3:** cabecera L2 | túnel | PW | CW | trama Ethernet del cliente. **En L3VPN:** cabecera L2 | túnel | etiqueta VPN | paquete IP.
- **Transporte bruto o etiquetado:** bruto + delimitadora = eliminar; bruto + no delimitadora = no hacer nada; etiquetado + delimitadora = insertar o nada; etiquetado + no delimitadora = insertar otra.
- **L2 con CE router sí funciona** cuando lo que se quiere es unir routers con enlaces punto a punto: la L2VPN emula un cable. El router recibe tramas igual que siempre; solo cambia cómo elige la salida (por IP en lugar de por MAC).

---

## 4. Mensaje final

Antes de escribir: identificar el tipo de ejercicio, la restricción clave del enunciado y escribir las hipótesis. En IPv6, poner siempre valores concretos (MAC e IP calculadas), no "la de nodo solicitado". En VPN, contar siempre PE, CE, AC, PWE3, túneles, VSI, VRF y etiquetas, aunque alguno sea cero.
