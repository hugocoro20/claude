# Teoría corta — lo que realmente ha preguntado el examen (filtrado y verificado)

Este documento recoge **todas las preguntas de "teoría corta"** (no los problemas grandes de VPN/BGP/IPv6, esos ya están trabajados aparte) que han aparecido en los exámenes disponibles de la asignatura, **filtradas para quedarnos solo con lo que sigue vigente** en `ARA-OCR.pdf` — descarto explícitamente todo lo que ya no aparece en el temario actual (ver sección final). Cada respuesta está construida y verificada contra el propio `ARA-OCR.pdf`, citando dónde hace falta.

---

## MPLS

### 1. Protección local ("fast reroute") vs. restauración extremo a extremo — ventajas e inconvenientes
*(Preguntado en `2025-2c` P1)*

**Protección local:**
- Objetivo: recuperar un fallo en **decenas de ms** (el encaminamiento IP normal tarda varios segundos en adaptarse).
- Si falla un enlace o un nodo, el LSP protegido se desvía por un **LSP de reserva** que "puentea" el fallo, sin esperar a que se recalcule toda la ruta.
- Dos variantes de asignación del LSP de reserva:
  - **Detour LSPs**: un LSP protegido tiene su(s) propio(s) LSP(s) de reserva, solo para él.
  - **Bypass LSP**: varios LSP protegidos comparten un mismo LSP de reserva.
- Además, se avisa al LSR origen con un mensaje **PATHERR**, que puede a su vez restaurar el LSP de extremo a extremo si lo considera necesario.
- Señalización: extensiones a RSVP, campos `FAST_REROUTE` y `DETOUR`.
- **Ventaja**: muchísimo más rápida. **Inconveniente**: exige preestablecer y mantener LSPs de reserva (consumo de recursos permanente, esté o no fallando nada).

**Restauración extremo a extremo:**
- Ante un aviso de fallo, el LSR **origen** reasigna el tronco de tráfico a otro LSP completo (de extremo a extremo).
- Puede estar **preestablecido** o calcularse **sobre la marcha**, según el atributo de resistencia del tronco.
- **Inconveniente**: en todo caso, un mecanismo **más lento** que la protección local (el aviso tiene que llegar hasta el origen, y desde ahí recalcular/activar la ruta alternativa completa).

**Ejemplo de flujo (protección local 1 a 1):** LSP protegido A-C-E-F, con desvíos A-B-E, C-B-D-F y E-D-F. Si falla el nodo E, C detecta el fallo (por plazo de "hola" o aviso de nivel inferior), usa el LSP de reserva preestablecido y avisa a A con PATHERR; el encaminamiento informa del nuevo estado y A calcula un nuevo LSP (A-B-D-F).

### 2. Detección y prevención de bucles en MPLS
*(Preguntado en `2025-2c` P2)*

- Los bucles pueden darse en transitorios tanto de nivel 3 como de MPLS.

**Detección (obligatoria, en el plano de datos):**
- Se basa en el **TTL** (tiempo de vida), cuyo uso concreto depende del protocolo.
- Sobre IP, los saltos MPLS deben contar como saltos IP: en el ingreso, `TTL_MPLS <= IP_TTL`; en nodos intermedios, `TTL <= TTL-1`; en el egreso, `IP_TTL <= TTL`.
- Nota: en la etiqueta no general o en nivel 2 puede no existir TTL ("segmentos no-TTL"), lo que limita la detección ahí.

**Prevención (opcional, en el plano de control):**
- Idea básica: incorporar la secuencia de LSR recorridos a los mensajes de establecimiento del LSP.
- Un LSR solo permite progresar un LSP si eso no implica formar un bucle (comprobando si él mismo ya aparece en la secuencia).
- Depende del modo de distribución de etiquetas: con distribución **ordenada** es más natural prevenir; con distribución **independiente** se recurre más a la detección.

### 3. Estrategias de conservación de etiquetas
*(Preguntado en `ex201802` P2)*

Cuando un LSR recibe una etiqueta de un vecino para una FEC, pero ese vecino **no es** (o deja de ser) el siguiente salto hacia esa FEC, ¿la guarda o la descarta?

- **Conservación liberal**: el LSR **guarda todas** las etiquetas que le llegan para una FEC, sean o no del vecino que es su siguiente salto actual. Ventaja: si cambia la topología y ese vecino pasa a ser el mejor camino, la etiqueta ya está lista, recuperación más rápida. Inconveniente: más consumo de memoria (guarda cosas que quizá nunca use).
- **Conservación conservadora**: el LSR **solo mantiene** las etiquetas correspondientes a las FEC para las que el emisor **es** el siguiente salto actual. Ventaja: menos memoria. Inconveniente: peor adaptación a cambios (si cambia el mejor camino, hay que pedir/esperar la etiqueta de cero).
- Es, en el fondo, un compromiso **consumo de memoria vs. velocidad de adaptación a cambios**.

---

## BGP

### 4. Política del "valle libre" (la "otra política frecuente" de los operadores)
*(Preguntado en `exaara2526-1c` P1)*

Todo operador BGP aplica, además de "un cliente no propaga a otros AS prefijos que no sean suyos", esta segunda política: **lo que aprendes de un peer o de un proveedor NO se lo vuelves a anunciar a otro peer ni a otro proveedor — solo se anuncia a tus propios clientes.**

**¿Cuándo NO se aplica y por qué?** Entre **cliente y proveedor** esta restricción no aplica: al proveedor sí le cuentas todo lo tuyo y de tus clientes (te paga para ofrecerte tránsito, necesita saber a quién puede entregarte tráfico), y de tu proveedor sí recibes y propagas todo lo que él te da (tú le pagas por ese tránsito completo). La restricción solo tiene sentido entre **peers** o entre **proveedores** (relaciones sin pago o de igual a igual), donde no hay incentivo económico para hacer de tránsito gratuito de tráfico ajeno.

### 5. Incidente BGP de Pakistán (2008)
*(Preguntado en `exaara2526-1c` P2)*

- YouTube (AS36561) se anuncia con el bloque `208.65.152.0/22`.
- El gobierno de Pakistán ordena bloquear YouTube. Pakistan Telecom (AS17557) se anuncia como ruta al bloque más específico `208.65.153.0/24` (dentro del /22 de YouTube).
- Al ser una ruta **más específica**, gana la comparación BGP y todo el tráfico a/desde YouTube en Pakistán se habría interceptado — **hasta aquí, habría sido correcto** para el objetivo de bloquear solo dentro de Pakistán.
- **El fallo real**: no limitaron el anuncio a su propia red — lo propagaron hacia su proveedor ascendente y, de ahí, a todo el mundo. Resultado: YouTube caído globalmente durante ~2 horas.

**¿Cómo se habría conseguido el objetivo sin esas consecuencias?**
- Bloqueando el tráfico **localmente** dentro de la red de Pakistan Telecom (p. ej. con una ACL/política de filtrado en sus propios routers de acceso, sin tocar BGP), o
- Si se insistía en usar BGP con la ruta más específica, aplicando una **política de exportación** en el router de frontera que impidiera que ese anuncio saliera hacia el proveedor ascendente (filtrar el prefijo/AS_PATH para que no se propagara fuera del propio AS).

### 6. Necesidad y conveniencia de propagar eBGP↔iBGP en cada combinación
*(Preguntado en `ex201406` P3)*

La regla base es: **lo que aprendes por eBGP, lo comunicas por iBGP** (para que el resto de tu AS se entere) **y lo que aprendes por iBGP, lo comunicas por eBGP** (para dárselo a tus vecinos externos). Pero la pregunta pide las otras dos combinaciones:

- **a) Propagar por eBGP lo aprendido por eBGP** (reanunciar a un vecino externo una ruta aprendida de otro vecino externo): es necesario y conveniente **solo si tu AS ofrece tránsito** entre esos dos vecinos (eres un ISP/operador intermedio). Si tu AS es un simple cliente/stub sin negocio de tránsito, no tiene sentido — solo debes anunciar tus propios prefijos, nunca los aprendidos de un proveedor hacia otro.
- **b) Propagar por iBGP lo aprendido por iBGP** (reanunciar a un vecino iBGP una ruta aprendida de otro vecino iBGP): **no es el comportamiento estándar de iBGP** — por defecto no se hace, precisamente para evitar bucles dentro del AS (no hay mecanismo de cuenta de saltos entre iBGP). Es necesario únicamente cuando se usa un **reflector de rutas** (el RR sí reenvía lo aprendido de un cliente a los demás) — sin RR ni confederación, esta propagación no ocurre y por eso hace falta la malla completa de iBGP.

### 7. Confederaciones y reflectores de rutas: dos soluciones al mismo problema — ¿cuál?
*(Preguntado en `ex201406` P4)*

El problema común: **los vecinos iBGP se conectan generalmente en malla completa, y eso no escala** (n·(n-1)/2 sesiones). Ambas son formas de evitar esa malla total manteniendo la consistencia de la información:
- **Confederaciones**: dividen el AS en sub-AS, usan eBGP entre ellos (preservando NEXT_HOP, LOCAL_PREF y MED) y malla de iBGP dentro de cada sub-AS. Solución "natural" pero más compleja.
- **Reflectores de rutas (RR)**: un vecino iBGP del que dependen otros ("clientes"); si el RR recibe la mejor ruta de un cliente la reenvía a todos, si la recibe de un no-cliente solo la reenvía a sus clientes. Más simple, por eso suele preferirse.

### 8. Las técnicas de escalabilidad de BGP
*(Preguntado en `ex201912` P3: "enuncie las 6 técnicas... explique dos")*

El libro nombra explícitamente **5** bajo el título "Escalabilidad": **refresco de rutas** (ROUTE-REFRESH, evita reiniciar BGP tras un cambio de política), **grupos de vecinos** (agrupar vecinos con la misma política de salida para generar un solo UPDATE), **mitigación de oscilaciones** (route flap damping: penaliza cambios frecuentes y suprime rutas inestables), **confederaciones** y **reflectores de rutas** (ver punto 7).

⚠️ Igual que ya tenías anotado: el examen pide "6", el libro solo nombra 5 de forma explícita bajo ese título. El candidato más plausible para la sexta es el **ECMP** (Equal-Cost Multipath, también mejora la escalabilidad aunque el libro no lo agrupe ahí) — no está confirmado al 100%, mejor tenerlo como respuesta de reserva si hace falta un sexto punto.

---

## Encaminamiento

### 9. Funciones universales del encaminamiento y las dos grandes familias de protocolos
*(Preguntado en `ex201706` P2)*

**Funciones universales** (todo protocolo de encaminamiento las cumple, sea cual sea la familia):
1. Establecimiento de vecindades.
2. Distribución y recogida de información de encaminamiento.
3. Cálculo de tablas (rutas) mediante un algoritmo de camino más corto.

**Las dos familias**, que se diferencian en **qué información intercambian** para resolver el punto 2 y 3:
- **Vector de distancia**: cada router anuncia a sus vecinos su propia tabla (distancia estimada a cada destino), sin conocer la topología completa. Más simple, pero más lento en converger y más sensible a bucles transitorios (cuenta a infinito).
- **Estado de enlace**: cada router distribuye a todos el estado de sus propios enlaces (no su tabla), y cada uno construye localmente el mapa completo de la red para calcular el camino más corto (Dijkstra). Converge más rápido, más complejo de implementar.

(BGP en sí es de una tercera familia distinta a estas dos: **vector de caminos**, que sí lleva la secuencia completa de AS recorridos, no solo la distancia.)

---

## OAM Ethernet

### 10. Diferencias entre IEEE 802.1ab (LLDP) y la ITU-T Y.1731 / IEEE 802.1ag
*(Preguntado en `ex201606` P3 y `ex201912` P1)*

- **802.1ab (LLDP)**: objetivo es **reducir errores de configuración**, no gestionar fallos. Los equipos anuncian **unidireccionalmente** su presencia y capacidades al resto de la red local (VLAN a la que pertenecen, alimentación requerida, agregación de enlaces...), sin que constituya un diálogo — no hay pregunta/respuesta. Los datos se guardan en una MIB específica, consultable por SNMP (aunque LLDP no exige SNMP). Ethertype propio `0x88CC`. Ámbito: **un único enlace/segmento local**, nunca cruza un puente (se controla con la MAC destino de grupo multicast: p. ej. `01:80:c2:00:00:0e` no se propaga ni al puente más cercano).
- **Y.1731 / 802.1ag (CFM — Connectivity Fault Management)**: las funciones de OAM se **extienden al servicio completo**, pudiendo abarcar un enlace individual, la red de un operador, o la de un proveedor — **cruza múltiples saltos**, a diferencia de LLDP. Introduce **niveles jerárquicos de OAM** (dominios de mantenimiento anidados: p. ej. el operador ve un nivel, el cliente otro), de forma que un equipo de un nivel inferior no procesa mensajes OAM de un nivel superior al suyo. Es, en esencia, gestión de **fallos y prestaciones** extremo a extremo del servicio, no solo descubrimiento de vecinos.

**Resumen de la diferencia clave**: LLDP es descubrimiento/inventario **de un solo salto, sin diálogo**; Y.1731/802.1ag es verificación de conectividad y fallos **de servicio completo, con niveles jerárquicos**, pudiendo atravesar muchos saltos y varios dominios administrativos.

### 11. Nombre los protocolos de gestión para Ethernet de operador
*(Preguntado en `ex201906` P3)*

Los tres protocolos de OAM Ethernet vistos en el temario:
1. **IEEE 802.3ah** — OAM de **enlace individual** (un solo salto físico, típicamente el de acceso).
2. **IEEE 802.1ab (LLDP)** — descubrimiento de vecinos/inventario, un solo salto, sin diálogo (ver punto 10).
3. **ITU-T Y.1731 / IEEE 802.1ag (CFM)** — gestión de fallos y prestaciones de **servicio completo**, con niveles jerárquicos, pudiendo cruzar varios saltos y dominios administrativos (ver punto 10).

---

## PON (redes ópticas pasivas)

### 12. Diferencias entre IEEE 802.3ah (EPON) e ITU-T G.984 (GPON) en la capa MAC
*(Preguntado en `ex201802` P1, `ex201806` P3, `ex201812` P2, `ex201906` P4)*

- **802.3ah (EPON)**: transporta **tramas Ethernet nativas**, sin encapsulado adicional — el truco es que "roba" 64 bits del propio **preámbulo** Ethernet para meter un **LLID** (identificador de enlace de la ONU, 16 bits, asignado automáticamente por la OLT) + un CRC-8 de protección. El control de acceso al medio (TDMA) se gestiona con tramas de control **MPCPDU** (`GATE`: la OLT asigna instante/duración de transmisión; `REPORT`: la ONU informa el estado de sus colas — 7 niveles de prioridad; si una ONU no contesta, la OLT la da de baja).
- **G.984 (GPON)**: usa un encapsulado propio llamado **GEM** (GPON Encapsulation Method), que **no reutiliza el preámbulo Ethernet** — es un contenedor genérico con su propia cabecera, capaz de transportar tanto tramas Ethernet completas como **fragmentos TDM** (p. ej. para telefonía tradicional G.711, aunque en la práctica se suele preferir VoIP) u otros octetos. Cuando no hay nada que transmitir, manda tramas GEM vacías (solo cabecera). La sincronización/delimitación de tramas se hace por validación de un campo HEC.

**La diferencia de fondo**: EPON mantiene el framing Ethernet intacto y solo reutiliza el preámbulo para multiplexar; GPON encapsula **todo** (incluido Ethernet) dentro de un contenedor propio, tecnológicamente agnóstico, capaz de transportar también tráfico TDM nativo — por eso GPON es más flexible para servicios mixtos, a costa de más complejidad de encapsulado.

(Capa física, por si acaso se pregunta junto: EPON a 1Gb/s ascendente/descendente, distancia 10-20km; GPON asimétrico 1,24 Gb/s ascendente / 2,5 Gb/s descendente, hasta 60km con separación entre ONUs <20km, mejores detectores que EPON.)

### 13. Procedimiento de registro de la IEEE 802.3ah
*(Preguntado en `ex201706` P1 y `ex201812` P3)*

Diagrama de paso de mensajes, entre OLT y una ONU nueva (sin registrar):

1. **OLT → todas (LLID de difusión)**: `GATE(LLID_DIF)` — indica el comienzo y duración de una **ventana de registro**. Las ONUs ya registradas lo ignoran.
2. **ONU nueva → OLT**: tras una **espera aleatoria** (para evitar colisión con otras ONUs nuevas), manda `REGISTER_REQ(LLID_DIF)`.
3. **OLT → ONU**: `REGISTER(LLID)` — la OLT **asigna un LLID** a la MAC de esa ONU e indica la sincronización de alcance (ranging).
4. **OLT → ONU**: `GATE(LLID)` — concede permiso para que la ONU responda al REGISTER.
5. **ONU → OLT**: `REGISTER_ACK(LLID)` — confirma el registro. A partir de aquí, la ONU ya puede solicitar y obtener permisos de transmisión con el ciclo normal GATE/REPORT.

---

## VPN

### 14. Diferencia entre un PE de L3VPN basada en CE y un PE de VPWS
*(Preguntado en `ex201706` P3)*

Respuesta corta, y es la típica pregunta "trampa": **desde el punto de vista del propio PE, no hay ninguna diferencia**. Está verificado contra la definición del modelo L3VPN basado en CE (modelo superpuesto): *"Ni PE's ni P saben nada de las VPN (ignoran IPs del abonado). El CE es un encaminador que se conecta con otros CE con una concatenación AC-PWE3-AC."* — es decir, arquitectónicamente es **exactamente la misma concatenación AC-PWE3-AC que en VPWS**, y el PE en ambos casos se limita a conmutar por AC de entrada, sin mirar ni entender el contenido de la trama.

La diferencia real está **en el CE, no en el PE**: en L3VPN basada en CE, el CE es obligatoriamente un **router** que ejecuta su propio protocolo de encaminamiento (típicamente BGP) hacia los demás CE del cliente, formando la VPN "por encima" del transporte; en VPWS puro, el CE puede ser cualquier cosa (router o puente) y no le importa en absoluto al PE ni a la red del operador qué hace con esa conectividad punto a punto.

---

## Temas descartados (aparecían en exámenes antiguos, pero YA NO están en `ARA-OCR.pdf` — no los repases)

Comprobado con búsqueda exhaustiva en el temario actual (0 menciones de cada uno):
- **Triple oferta**: arquitectura general, multiplexores MPEG, Punto de Acceso Indirecto (PAI), direcciones IP para BTV/nVoD/telefonía IP, arquitectura de protocolos VoD.
- **Modalidades de acceso al bucle de abonado** (ADSL, desagregación...).
- **UMTS-R99 / UMTS-R5** (arquitectura de red móvil).

Si alguno de estos apareciera de todas formas, probablemente sería un resto de una versión anterior del temario — no merece la pena invertir tiempo de repaso ahí con el poco tiempo que queda.
