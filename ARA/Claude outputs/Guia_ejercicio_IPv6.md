---
title: "Guía del ejercicio tipo de IPv6 (ARA)"
subtitle: "Qué te piden, cómo leer el enunciado, cómo hacer cada trama y por qué"
---

# 0. Qué es este ejercicio

En los últimos exámenes siempre hay un **diagrama de paso de mensajes de IPv6** (1,5-2 puntos). Te dan una red pequeña, las MAC de cada interfaz y una situación ("A se enciende", "B quiere recibir un flujo multicast"…). Tienes que dibujar **todas las tramas que circulan**, en orden, y para **cada trama** indicar:

- **MAC origen y MAC destino**
- **IP origen e IP destino**
- **Protocolo** (ICMPv6 con su tipo, o UDP)
- **Contenido** (qué dice el mensaje)

El profesor ha dicho en clase que **"esto cae seguro"**, y en octubre te quitó puntos por tres cosas: una trama **sin IP destino**, la **IP origen cambiada** al cruzar el router y la **notación con ceros a la izquierda**. Esta guía está hecha para que no te vuelva a pasar.

---

# 1. Lo primero: leer el enunciado

Antes de dibujar nada, contesta a cuatro preguntas. Cada respuesta te dice **qué tramas existen y cuáles no**.

## 1.1 ¿Quién está apagado y quién lleva tiempo encendido?

- **"A está inicialmente apagado" / "se enciende"**: A no tiene ninguna dirección, así que tiene que **autoconfigurarse (SLAAC)** desde cero. Esto genera varias tramas antes del dato.
- **"El resto lleva suficiente tiempo encendido"**: los demás **ya tienen sus direcciones** y no hacen SLAAC. Solo aparecen cuando les toca intervenir.
- **"Los equipos llevan tiempo funcionando (no hay SLAAC ni DAD)"**: no dibujes nada de autoconfiguración; empieza directamente por lo que te pidan.
- **"El router está inicialmente apagado"**: al arrancar, el router manda primero una **General Query** de MLD y después el **RA**. Lo verás en la sección 5.1.

**Por qué importa:** si dibujas SLAAC cuando no toca, o no lo dibujas cuando toca, el ejercicio queda mal desde el principio.

## 1.2 ¿Hay router o solo un switch?

- **Hay router**: el router es quien conoce el **prefijo de red** y lo anuncia. Los equipos tendrán **dos direcciones**: la link-local y la ULA (o global). Los datos que van a otra red **pasan por el router**.
- **Solo hay un switch**: un switch no sabe nada de IP, solo reenvía tramas por MAC. **Nadie anuncia prefijos**, así que los equipos **solo tienen link-local** y se hablan directamente.

## 1.3 ¿Qué tipo de direcciones piden?

- **"Asigne direcciones localmente únicas"**: son las **ULA**, para redes internas (como las privadas `192.168.x.x` de IPv4). Ver sección 2.4. **El profesor ha dicho que lo va a preguntar.**
- **"Globales agregables"**: públicas, empiezan por `2`. Te inventas un prefijo del operador y le das un /64 a cada red.
- **Si no dice nada y no hay router**: solo link-local.

## 1.4 ¿En qué termina?

- **"…hasta que B recibe un paquete UDP de A"**: termina cuando el UDP llega a B (pasando por el router).
- **"…hasta que recibe tráfico multicast"**: termina con el Report y el flujo llegando.
- **"¿Qué pasa si se apaga de repente?"**: hay que explicar qué hace el router cuando el equipo desaparece sin avisar.

---

# 2. Calcular las direcciones (siempre igual)

Haz esto **antes** de dibujar tramas, en una tablita. Así luego solo copias.

## 2.1 La notación: compacta siempre

Una dirección IPv6 son 128 bits en 8 bloques de 4 cifras hexadecimales. **Hay que abreviarla** (te quitaron puntos por no hacerlo):

1. **Quita los ceros a la izquierda de cada bloque**: `0db8` -> `db8`, `0211` -> `211`, `0001` -> `1`.
2. **Sustituye UN tramo de bloques a cero por `::`**, solo una vez.

Ejemplo: `fe80:0000:0000:0000:0211:22ff:fe33:445a` -> **`fe80::211:22ff:fe33:445a`**.

## 2.2 El identificador de interfaz (EUI-64)

**Para qué sirve:** cada dirección tiene una parte de red (64 bits) y una parte de equipo (64 bits). El EUI-64 permite que el equipo se fabrique **él solo** su parte de equipo a partir de su MAC, que es única. Así no hace falta que nadie reparta direcciones.

**Cómo se hace** con la MAC `00:11:22:33:44:5a`:

1. Partirla por la mitad: `00:11:22` | `33:44:5a`
2. Meter `ff:fe` en medio: `00:11:22:ff:fe:33:44:5a`
3. Invertir el bit U/L del primer byte: `00` -> `02`
4. Agrupar de 4 en 4 y abreviar: **`211:22ff:fe33:445a`**

Con las MAC del examen (`00:11:22:33:44:5i`) siempre sale **`211:22ff:fe33:445i`**: solo cambia la última cifra.

**Ojo:** el paso 3 **invierte** un bit, no siempre convierte `00` en `02`. En clase el profesor usó MAC que empiezan por `0c`: `0c:00:00:00:00:a1` → `0e:00:00:ff:fe:00:00:a1` → `e00:ff:fe00:a1`. Regla: si el primer byte es par en su segundo bit (0, 1, 4, 5, 8, 9, c, d en la segunda cifra), se le **suma 2**; si no (2, 3, 6, 7, a, b, e, f), se le **resta 2**.

## 2.3 La dirección link-local

**Para qué sirve:** es la dirección que el equipo tiene **desde el primer segundo**, sin depender de nadie. Con ella habla con sus vecinos del mismo cable para configurarse. Es **obligatoria** y **nunca cruza routers**.

**Cómo se forma:** `fe80::` + EUI-64 -> **`fe80::211:22ff:fe33:445a`**.

**Se usa para:** todos los mensajes de control (RS, RA, NS, NA, MLD) y, si no hay router, también para los datos.

## 2.4 La dirección localmente única (ULA)

**Para qué sirve:** es una dirección **privada** para usar dentro de una organización. No sale a Internet.

**Cómo se forma:**

```
fc 42:7123:abf1 : 0001 : 211:22ff:fe33:445a
   \-----------/   \--/   \----------------/
   40 bits         subred   EUI-64 del equipo
   ALEATORIOS
```

- Empieza por **`fc`** o **`fd`**.
- Los **40 bits siguientes se eligen al azar**. Así, si dos empresas se fusionan y unen sus redes, es casi imposible que tengan el mismo prefijo (probabilidad 1/2^40). **En el examen dilo siempre**: el profesor dijo *"al menos decid que algunos bits se escogen aleatoriamente"*.
- Con eso tienes un **/48** para la empresa.
- Después, **un /64 por cada red**: la de A (subred 1) y la de B (subred 2).

Ejemplo de clase: **`fc42:7123:abf1::/48`**, con las redes `fc42:7123:abf1:1::/64` y `fc42:7123:abf1:2::/64`.

## 2.5 El router tiene dos direcciones de cada tipo

El router tiene **una interfaz en cada red**, y cada una tiene **su propia MAC**, así que también su propia link-local y su propia ULA:

- Interfaz 1 (red de A): MAC `00:11:22:33:44:51` -> `fe80::211:22ff:fe33:4451` y `fc42:7123:abf1:1:211:22ff:fe33:4451`
- Interfaz 2 (red de B): MAC `00:11:22:33:44:52` -> `fe80::211:22ff:fe33:4452` y `fc42:7123:abf1:2:211:22ff:fe33:4452`

## 2.6 La multicast de nodo solicitado

**Para qué sirve:** en IPv6 **no hay broadcast**. Cuando un equipo quiere preguntar *"¿quién tiene esta dirección?"*, no se lo dice a todos, sino a un grupo al que **solo pertenece quien tiene esa dirección**.

**Cómo se forma:** `ff02::1:ff` + **los últimos 24 bits** (las últimas 6 cifras) de la dirección.

- Para `…fe33:445a` -> **`ff02::1:ff33:445a`**

**Importante:** la link-local y la ULA de un equipo terminan igual, así que **tienen el mismo nodo solicitado**.

## 2.7 La MAC de una dirección multicast

**Para qué sirve:** Ethernet no entiende IP. Para que la tarjeta de red sepa si una trama multicast le interesa, cada IP multicast se traduce a una MAC.

**Regla:** **`33:33` + los últimos 32 bits** (las últimas 8 cifras) de la IP. *"Toda FF va a 33:33."*

| IP multicast | MAC |
|---|---|
| `ff02::1` (todos los nodos) | `33:33:00:00:00:01` |
| `ff02::2` (todos los routers) | `33:33:00:00:00:02` |
| `ff02::1:ff33:445a` (nodo solicitado de A) | `33:33:ff:33:44:5a` |

## 2.8 Tabla resumen del ejercicio de clase

| Interfaz | MAC | Link-local | ULA |
|---|---|---|---|
| A | `00:11:22:33:44:5a` | `fe80::211:22ff:fe33:445a` | `fc42:7123:abf1:1:211:22ff:fe33:445a` |
| R1 | `00:11:22:33:44:51` | `fe80::211:22ff:fe33:4451` | `fc42:7123:abf1:1:211:22ff:fe33:4451` |
| R2 | `00:11:22:33:44:52` | `fe80::211:22ff:fe33:4452` | `fc42:7123:abf1:2:211:22ff:fe33:4452` |
| B | `00:11:22:33:44:5b` | `fe80::211:22ff:fe33:445b` | `fc42:7123:abf1:2:211:22ff:fe33:445b` |

---

# 3. Los mensajes que vas a usar

Todos son **ICMPv6** salvo el dato (UDP). Apréndete el tipo y **a quién van**.

| Mensaje | Tipo | Qué dice | IP destino |
|---|---|---|---|
| **RS** (Router Solicitation) | 133 | "¿Hay algún router? Dame tus datos" | `ff02::2` (todos los routers) |
| **RA** (Router Advertisement) | 134 | "Soy el router; el prefijo de esta red es…" | `ff02::1` (todos los nodos) |
| **NS** (Neighbor Solicitation) | 135 | "¿Quién tiene esta dirección?" (DAD) o "¿cuál es tu MAC?" | Nodo solicitado |
| **NA** (Neighbor Advertisement) | 136 | "Esa dirección es mía y mi MAC es esta" | Unicast al que preguntó |
| **MLD Query** | 130 | "¿Quién quiere grupos multicast?" | `ff02::1` (general) o el grupo (específica) |
| **MLD Report** | 131 | "Quiero recibir este grupo" | El propio grupo |
| **MLD Done** | 132 | "Ya no quiero este grupo" | `ff02::2` |

---

# 4. El ejercicio de clase, trama a trama y con el porqué

**Enunciado:** A — (1) R (2) — B. MAC `00:11:22:33:44:5i`. Direcciones localmente únicas. Se usa SLAAC. A está inicialmente apagado y el resto lleva tiempo encendido. Desde que se enciende A hasta que B recibe de él un paquete UDP.

## Trama 1: DAD de la link-local de A

A se enciende y se fabrica su link-local. **Antes de usarla** comprueba que nadie más la tiene.

- **MAC:** `00:11:22:33:44:5a` -> `33:33:ff:33:44:5a`
- **IP:** `::` -> `ff02::1:ff33:445a`
- **Protocolo:** ICMPv6, NS (135)
- **Contenido:** target = `fe80::211:22ff:fe33:445a`

**Por qué `::`:** A **todavía no puede usar** la dirección que está comprobando. **Por qué al nodo solicitado:** solo lo recibiría quien tuviera esa misma dirección. Si nadie contesta, la dirección es de A.

## Trama 2: RS

A ya puede hablar en su cable, pero necesita el **prefijo de red**, y eso solo lo sabe el router. Pregunta a todos los routers.

- **MAC:** `00:11:22:33:44:5a` -> `33:33:00:00:00:02`
- **IP:** `::` -> `ff02::2`
- **Protocolo:** ICMPv6, RS (133)
- **Contenido:** solicitud de router (sin opción de MAC, porque sale de `::`)

## Trama 3: RA

El router contesta con el prefijo. Como el RS venía de `::`, no puede contestar a nadie en concreto: lo manda **a todos los nodos**.

- **MAC:** `00:11:22:33:44:51` -> `33:33:00:00:00:01`
- **IP:** `fe80::211:22ff:fe33:4451` -> `ff02::1`
- **Protocolo:** ICMPv6, RA (134)
- **Contenido:** prefijo `fc42:7123:abf1:1::/64`, MTU, autoconfiguración, MAC del router

## Trama 4: DAD de la ULA de A

A monta su ULA (prefijo del RA + su EUI-64) y **la comprueba** igual que antes.

- **MAC:** `00:11:22:33:44:5a` -> `33:33:ff:33:44:5a` (la misma que en la trama 1)
- **IP:** `::` -> `ff02::1:ff33:445a` (el mismo nodo solicitado)
- **Protocolo:** ICMPv6, NS (135)
- **Contenido:** target = `fc42:7123:abf1:1:211:22ff:fe33:445a`

## Trama 5: UDP de A hacia el router

B está **en otra red**, así que A manda la trama **al router**. Ya conoce la MAC del router porque venía en el RA.

- **MAC:** `00:11:22:33:44:5a` -> **`00:11:22:33:44:51`** (MAC del router)
- **IP:** `fc42:7123:abf1:1:211:22ff:fe33:445a` -> **`fc42:7123:abf1:2:211:22ff:fe33:445b`** (IP de B)
- **Protocolo:** UDP
- **Contenido:** datos

**Fíjate:** la **IP destino es la de B**, aunque la trama vaya al router. La IP dice a dónde va el paquete al final; la MAC dice a quién se entrega en este cable.

## Trama 6: NS del router para conocer la MAC de B

El router tiene que mandar el paquete a B, pero **no sabe su MAC**. La pregunta (es lo que hacía ARP en IPv4).

- **MAC:** `00:11:22:33:44:52` -> `33:33:ff:33:44:5b`
- **IP:** `fc42:7123:abf1:2:211:22ff:fe33:4452` -> `ff02::1:ff33:445b`
- **Protocolo:** ICMPv6, NS (135)
- **Contenido:** target = `fc42:7123:abf1:2:211:22ff:fe33:445b` + MAC del router

## Trama 7: NA de B

B contesta **solo al router** con su MAC.

- **MAC:** `00:11:22:33:44:5b` -> `00:11:22:33:44:52`
- **IP:** `fc42:7123:abf1:2:211:22ff:fe33:445b` -> `fc42:7123:abf1:2:211:22ff:fe33:4452`
- **Protocolo:** ICMPv6, NA (136)
- **Contenido:** target = la ULA de B + MAC de B (flags S y O)

## Trama 8: UDP del router hacia B

El router reenvía el paquete a B.

- **MAC:** **`00:11:22:33:44:52` -> `00:11:22:33:44:5b`** (cambian)
- **IP:** **`fc42:7123:abf1:1:211:22ff:fe33:445a` -> `fc42:7123:abf1:2:211:22ff:fe33:445b`** (NO cambian: siguen siendo A y B)
- **Protocolo:** UDP
- **Contenido:** los mismos datos

**La regla de oro (fallo de octubre): el router cambia las MAC, nunca las IP.**

---

# 5. Variantes que pueden caer

## 5.1 El router está inicialmente apagado

Al arrancar, el router no sabe nada de sus redes. Primero **pregunta** qué grupos multicast interesan y después **anuncia** el prefijo. Lo dijo el profesor en la revisión y lo confirma la RFC 2710 (*"On startup, a router SHOULD send General Queries…"*).

1. **General Query** (por cada interfaz): link-local del router -> `ff02::1`, MAC `33:33:00:00:00:01`, ICMPv6 130, dirección multicast `::`.
2. **Reports** de los equipos que escuchan algún grupo: link-local del equipo -> el propio grupo, ICMPv6 131.
3. **RA** a `ff02::1` con el prefijo.
4. Los equipos montan su ULA/global y hacen **DAD**.

## 5.2 Solo un switch entre A y B

No hay router, así que no hay RA ni prefijos: **solo link-local**. El switch no cambia nada de la trama.

1. DAD de A: `::` -> `ff02::1:ff33:445a`, MAC A -> `33:33:ff:33:44:5a`.
2. Si A quiere hablar con B y no conoce su MAC: NS a su nodo solicitado y NA de B.
3. Datos: `fe80::…445a` -> `fe80::…445b`, MAC A -> MAC B.

## 5.3 Flujo multicast con router (MLD)

A emite un flujo a un grupo (por ejemplo `ff3e::1`) y B, en la otra red, quiere recibirlo.

1. **Report** de B: link-local de B -> `ff3e::1`, MAC `33:33:00:00:00:01`, ICMPv6 131, grupo `ff3e::1`.
2. El router empieza a reenviar el flujo a la red de B.
3. **Datos del flujo**: IP origen = **la ULA/global de A** (no la del router: fallo de octubre), IP destino `ff3e::1`, MAC origen la del router, MAC destino `33:33:00:00:00:01`.
4. Si otro equipo de la misma red se une, **no manda nada**: el flujo ya llega.
5. Cuando B ya no lo quiere: **Done** a `ff02::2`. El router manda una **Query específica** al grupo; si nadie contesta, deja de reenviar.

## 5.4 El equipo se apaga de repente

No manda Done. El router sigue reenviando el flujo hasta que, en las **General Queries periódicas**, nadie contesta con un Report durante un tiempo. Entonces da el grupo por abandonado y deja de enviar (si no queda nadie escuchando).

---

# 6. Lista de comprobación antes de entregar

- [ ] He decidido quién arranca, si hay router, qué direcciones y en qué termina.
- [ ] Tengo la tabla de direcciones (EUI-64, link-local, ULA/global, nodo solicitado).
- [ ] He dicho que **los 40 bits de la ULA son aleatorios**.
- [ ] **Cada trama** tiene MAC origen, MAC destino, IP origen, IP destino, protocolo y contenido.
- [ ] Todas las direcciones en **notación compacta**.
- [ ] El DAD y el RS salen de **`::`**.
- [ ] El RA va a **`ff02::1`**.
- [ ] Al cruzar el router: **misma IP, MAC nuevas**.
- [ ] Mensajes de control desde **link-local**; datos desde **ULA/global**.
