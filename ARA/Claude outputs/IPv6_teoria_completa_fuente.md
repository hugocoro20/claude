# IPv6 completo para ARA (fuente para NotebookLM, actualizada a diciembre de 2026)

Teoría de IPv6 del libro ARA-OCR (páginas = numeración impresa) con los criterios que ha dado el profesor en clase y en la revisión de octubre. Si algo de un documento antiguo contradice esto, **manda este**.

## 1. Por qué IPv6

IPv4 tiene 32 bits (unos 4 300 millones de direcciones) y se agotaron. IPv6 usa **128 bits**. Además simplifica la cabecera, elimina el broadcast, permite autoconfiguración sin servidor (SLAAC) y los routers no fragmentan.

## 2. Formato y notación (págs. 69-70)

- 8 bloques de 4 cifras hexadecimales (16 bits cada uno), separados por `:`.
- **Siempre en notación compacta** (el profesor quitó puntos por no hacerlo):
  1. Se quitan los **ceros a la izquierda** de cada bloque: `0db8` → `db8`.
  2. Un tramo de bloques a cero se sustituye por **`::`**, **una sola vez**.
- Ejemplo: `fe80:0000:0000:0000:0211:22ff:fe33:445a` → `fe80::211:22ff:fe33:445a`.
- `/n` indica cuántos bits son de red. Cada red final es un **/64**.

## 3. Estructura y reparto (págs. 72-73)

- Dirección global: **GRP** (Global Routing Prefix, 48 bits, identifica a la organización) + **SLA o ID de subred** (16 bits, la organización hace sus subredes) + **identificador de interfaz** (64 bits, el equipo).
- Reparto jerárquico: IANA → RIR → **operador /32** → **cliente /48** (o /64 si solo tendrá una subred) → **cada red /64**. Punto a punto /127, loopbacks /128, accesos de cliente no numerados.
- **Agregación**: el operador anuncia a Internet solo su /32, que engloba a todos sus clientes. Así no crecen las tablas de rutas.
- **Multihoming (uso simultáneo)**: un cliente con dos operadores tiene **un /48 de cada uno** y **cada interfaz lleva dos direcciones globales**. Cada operador solo anuncia su /32. **El cliente no necesita AS ni BGP** (en IPv4 sí).

## 4. Tipos de dirección

- **Unicast** (a un equipo), **multicast** (a un grupo apuntado) y **anycast** (al más cercano de varios que comparten dirección). **No hay broadcast.**

### Unicast
| Tipo | Prefijo | Características |
|---|---|---|
| **Global agregable** | `2000::/3` (empieza por 2 o 3) | Pública, enrutable en Internet |
| **Link-local** | `fe80::/10` → `fe80::` + EUI-64 | **Obligatoria, siempre se asigna**. Solo vale en el enlace, no cruza routers. Se usa en la autoconfiguración, para los mensajes de control y cuando no hay router |
| **ULA (localmente única)** | `fc00::/8` o `fd00::/8` | Privada, enrutable dentro de un área limitada, no en Internet. Independiente del operador |
| Site-local | `fec0::/10` | **Obsoleta**, sustituida por las ULA |
| No especificada | `::` | Se usa como origen cuando el equipo aún no tiene dirección (DAD, RS) |
| Loopback | `::1` | El propio equipo |
| Migración | `::/96` (compatible IPv4, en desuso), `::ffff:0:0/96` (mapeada IPv4), `2002::/16` (6to4) | Convivencia con IPv4 |

### La ULA, que el profesor dijo "lo voy a preguntar" (pág. 75)
- Formato: `fX RR:RRRR:RRRR : SSSS : identificador de interfaz`, con X = C o D.
- **Los 40 bits R se generan aleatoriamente.** Así, si dos empresas se fusionan y unen sus redes, la probabilidad de colisión es **1/2^40**. En el examen hay que decirlo siempre.
- Ejemplo de clase: `fc42:7123:abf1::/48`, con las subredes `fc42:7123:abf1:1::/64` y `fc42:7123:abf1:2::/64`.

### Elección de direcciones (pág. 76, RFC 6724)
Como un equipo tiene varias direcciones, hay reglas para elegir. Para el **origen**: la misma con la que llegó el paquete que respondo, la de ámbito más restringido que alcance al destino, la que no esté en desuso, la de la interfaz de salida, la temporal, la de prefijo coincidente más largo. Para el **destino**: evitar las inalcanzables, el mismo ámbito, el prefijo más largo y, si no, el orden del DNS. Peso bajo en el examen; en la práctica explica que el control sale de la link-local y los datos de la ULA/global.

## 5. Identificador de interfaz: EUI-64 modificado (pág. 79)

Para que cada equipo se fabrique **él solo** su parte de equipo a partir de algo único, su **MAC**:
1. Partir la MAC: `00:11:22` | `33:44:5a`.
2. Meter `ff:fe` en medio.
3. Invertir el bit U/L del primer byte: `00` → `02`.
4. Resultado: `211:22ff:fe33:445a`.

## 6. Multicast (págs. 76-78)

- Empieza por `ff` + flags + **ámbito** (`2` enlace, `e` global).
- **Multicast frente a difusión**: el broadcast de IPv4 es costoso porque interrumpe a todos los equipos del enlace. IPv6 lo sustituye por multicast, que solo llega a los apuntados.
- Grupos fijos: `ff02::1` (todos los nodos), `ff02::2` (todos los routers).
- **Nodo solicitado**: `ff02::1:ff` + últimos 24 bits de la dirección. Cada equipo se apunta al de sus direcciones. Sirve para el DAD y para averiguar la MAC de alguien sin molestar a todos. La link-local y la ULA/global de un equipo comparten nodo solicitado.
- **MAC de una IP multicast**: `33:33` + últimos 32 bits. "Toda FF va a 33:33." No es biunívoca (`ff02::1` y `ff3e::1` dan la misma MAC).

## 7. ICMPv6 y Neighbor Discovery (págs. 82-84)

| Mensaje | Tipo | Uso | Destino |
|---|---|---|---|
| RS | 133 | Pedir datos al router | `ff02::2` |
| RA | 134 | Anunciar prefijo, MTU, flags y MAC del router | `ff02::1` |
| NS | 135 | DAD o averiguar una MAC (lo que hacía ARP) | Nodo solicitado |
| NA | 136 | Respuesta con la MAC | Unicast (o `ff02::1` si defiende un DAD) |
| Redirect | 137 | Avisar de un router mejor | Unicast |

- Todos con **hop limit 255**: si llegan con menos se descartan, así nadie de fuera del enlace los falsifica.

## 8. SLAAC (autoconfiguración sin estado)

Cuando un equipo se enciende:
1. Se fabrica la **link-local** con el EUI-64.
2. **DAD** de la link-local: NS desde **`::`** al nodo solicitado, con target = la dirección. Desde `::` porque aún no puede usar la dirección que comprueba. Si nadie contesta, es suya.
3. **RS** desde **`::`** a `ff02::2` (diapositiva de la pág. 83: "ICMPv6 133 del :: al FF02::2"). Sin opción de MAC.
4. **RA** desde la link-local del router a **`ff02::1`** (así lo dibujó el profesor en clase; RFC 4861: con RS desde `::`, la respuesta va en multicast a todos los nodos).
5. El equipo monta su **ULA o global** = prefijo del RA + el mismo EUI-64.
6. **DAD** de esa dirección (mismo nodo solicitado).

Ventaja: renumerar una red solo exige que el router anuncie otro prefijo.

## 9. Enviar datos a otra red

- El equipo manda la trama **al router** (MAC del router, que conoce por el RA), con IP destino la del destino final.
- El router averigua la MAC del destino con **NS** al nodo solicitado y **NA** del destino.
- El router reenvía con **MAC nuevas** e **IP iguales**. **El router nunca cambia las IP** (fallo de octubre).

## 10. MLD (pág. 86)

| Mensaje | Tipo | Destino | Cuándo |
|---|---|---|---|
| General Query | 130 | `ff02::1`, dirección multicast `::` | Periódica y **lo primero que hace el router al arrancar** |
| Query específica | 130 | El propio grupo | Tras un Done |
| Report | 131 | El propio grupo | "Quiero recibir este grupo" |
| Done | 132 | `ff02::2` | "Ya no lo quiero" |

- Todos desde **link-local** y con hop limit 1. Nadie manda Report de `ff02::1`.
- Si el grupo ya llega a la red, un nuevo interesado **se une en silencio**.
- Si el último interesado manda Done, el router hace una Query específica y, si nadie contesta, deja de reenviar.
- **Si un equipo se apaga de repente**, no hay Done: el router deja de reenviar cuando nadie contesta a las General Queries periódicas durante un tiempo.
- Los datos del flujo llevan como origen la **dirección del emisor**, que no cambia al cruzar el router.

## 11. Router que arranca (criterio del profesor en la revisión, confirmado por la RFC 2710)

Al arrancar, el router manda primero **General Queries** por cada interfaz (para saber qué grupos interesan) y **después el RA** con el prefijo. Los equipos contestan con Reports si escuchan algún grupo, montan su dirección con el RA y hacen DAD.

## 12. No fragmentación

Los routers IPv6 no fragmentan. Si un paquete no cabe, el router lo descarta y avisa con ICMPv6 **Packet Too Big**; el origen ajusta el tamaño (**Path MTU Discovery**). MTU mínima: 1280 octetos.
