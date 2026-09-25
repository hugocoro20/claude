# Teoría de IPv6 — ARA (apuntes completos)

> Basado en el "Material de Clase" de Vozmediano (bloque IPv6, pág. 65-99). Lo que más cae en examen va marcado con ⭐.

---

## 1. ¿Por qué IPv6? (motivación)

IPv4 tenía dos grandes problemas:

**Ineficiencias / complejidad innecesaria:**
- Opciones de longitud variable (cabecera complicada de procesar).
- Fragmentación costosa.
- Formato de paquete inextensible.

**Direcciones insuficientes:** terminales siempre activos, más equipos con IP (móviles, hogar), despliegue en países emergentes, mala asignación histórica.

A IPv4 se le fueron añadiendo parches según surgían necesidades: IPsec (seguridad), Mobile IP (movilidad), RSVP (QoS), y para la escasez de direcciones → **DHCP, NAT, CIDR, VLSM**.

**Valoración del NAT** (pregunta posible): solo es solución provisional. Problemas: mutila el acceso a servidores internos (solo uno por puerto), daña el P2P, compromete rendimiento/robustez/seguridad, aumenta la complejidad de gestión y **no resuelve del todo** la escasez de direcciones.

**Características de IPv6:** direccionamiento extendido (128 bits), estructura jerárquica → tablas de encaminamiento compactas, autoconfiguración automática, cabecera optimizada con soporte de flujos, mejor soporte de opciones/extensiones.

---

## 2. Cabecera IPv6 vs IPv4 ⭐

La cabecera básica IPv6 son **40 octetos** y **8 campos** (frente a 20+ octetos y 13 campos en IPv4). Objetivo: acelerar el procesado en routers.

**Campos de la cabecera básica:** Versión, Clase de tráfico, Etiqueta de flujo, Longitud, Siguiente cabecera, Número de saltos, Dirección origen (128 bits), Dirección destino (128 bits).

**Qué se ELIMINA respecto a IPv4:**
- Tratamiento de la **fragmentación** (se hace solo en origen, ver MTU).
- **Opciones** IP (pasan a cabeceras de extensión).
- **Suma de verificación** (checksum).
- Campo de **longitud de cabecera** (es fija, 40 oct).
- El campo de longitud ahora **excluye** la cabecera.
- Todo **alineado a 64 bits**.

**Qué se RENOMBRA:**
- Tiempo de vida (TTL) → **número de saltos**.
- Protocolo → **siguiente cabecera**.
- Precedencia / tipo de servicio → **clase de tráfico**.
- Direcciones de 32 → **128 bits**.

**Qué se AÑADE:** la **etiqueta de flujo** (flow label).

---

## 3. Cabeceras de extensión

Sustituyen a los campos de opciones y al de protocolo encapsulado. Dan funcionalidad adicional y **se procesan en el destino** (DA). Se encadenan con el campo "siguiente cabecera".

**Orden obligatorio** en que deben aparecer:
1. Salto a salto (hop-by-hop)
2. Opciones de destino (solo si hay de encaminamiento)
3. De encaminamiento
4. De fragmento
5. De autenticación
6. ESP
7. De movilidad
8. Opciones de destino (si no hay de encaminamiento)
9. **Protocolo encapsulado** (UDP, TCP, ICMP, SCTP, OSPF…) → siempre la última.

---

## 4. Formato y representación de direcciones ⭐

**128 bits**, en tres campos de longitud variable:

```
| Global Routing Prefix (GRP) | Subred | Identificador de Interfaz |
```

- **GRP**: el prefijo identifica el tipo de dirección.
- **Subred**: identifica el enlace.
- **Id. de interfaz**: identifica una interfaz en el enlace (único en el enlace).

**Cómo se obtiene el identificador de interfaz (64 bits):**
- **EUI-64 autogenerado** desde la MAC.
- Número pseudoaleatorio temporal (privacidad, no trazable).
- Por DHCP.
- Manual.

### EUI-64 modificado ⭐ (¡esto hay que saberlo de memoria!)

Partiendo de la MAC IEEE 802 de 48 bits:
1. **Insertar `FFFE` en el centro** (entre los 24 bits del fabricante y los 24 del equipo).
2. **Complementar el bit U/L** (el 7º bit del primer octeto).

Ejemplo del libro (MAC `00:c0:fe:12:32:4f`):
1. Insertar FFFE: `00:c0:fe:`**`ff:fe`**`:12:32:4f`
2. Complementar el 7º bit del primer octeto: `00` (=0000 0000) → `02` (=0000 0010)
- Resultado EUI-64: `02:c0:fe:ff:fe:12:32:4f` → se escribe `02c0:feff:fe12:324f`

> Nota: aunque el id. se forme de la MAC, **NUNCA** se debe asumir que la MAC se puede recuperar de la dirección.

### Reglas de representación

- 8 grupos de 16 bits en hexadecimal separados por `:`
  `2031:0000:130F:0000:0000:09C0:876A:130B`
- **Ceros iniciales opcionales:** `2031:0:130F:0:0:9C0:876A:130B`
- **Colapsar ceros sucesivos con `::` una sola vez:** `2031:0:130F::9C0:876A:130B`
- `0:0:0:0:0:0:0:0` → `::`
- En URL van entre corchetes: `http://[2001:DB8:1003::1]:8080/index.html`
- Prefijos con máscara como en IPv4: `2000::/3`

---

## 5. Tipos de dirección ⭐

| Tipo | Alcance | Notas |
|------|---------|-------|
| **Unicast** | 1 ↔ 1 | Designa una interfaz |
| **Anycast** | 1 ↔ más cercano | Mismo espacio que unicast |
| **Multicast** | 1 ↔ N | `FF00::/8` |
| Reservadas | — | — |

**No existe la difusión (broadcast)** — se sustituye por multicast (hay direcciones de sobra). Una misma interfaz puede tener **varias direcciones** de cualquier tipo.

### Direcciones especiales
- **`::`** (no especificada, todo ceros): cuando aún no sabes tu dirección (p. ej. al pedir DHCP). No se asigna a ninguna interfaz ni se encamina.
- **`::1`** (autodirección / loopback): equivale a `127.0.0.1`.

### Subtipos de unicast ⭐

**Unicast global agregable (UGA):**
- `2000::/3` (por ahora). Es la encaminable en Internet.
- Estructurada para poder **agregarse** (escalabilidad de tablas).
- Formato: `GRP | SLA (Site-Level Aggregator) | Id. interfaz`. El SLA lo usa el dueño del prefijo para organizar su red en subredes.
- **Multihoming**: en IPv6 puedes tener 2 direcciones UGA sin ejecutar BGP (en IPv4 obligaba a BGP). Pega: si hay 2 routers de salida no está claro cuál elige el equipo.

**Unicast local al enlace (link-local):**
- **`FE80::/10`**, interfaz en formato EUI-64.
- Usadas en autoconfiguración y cuando no hay routers (no encaminable).
- **OBLIGATORIAS**: siempre se asignan.

**Unicast localmente única (unique local):**
- **`FC00::/8` o `FD00::/8`**. Formato: `FXRR:RRRR:RRRR:SSSS:Id.Interfaz` (R = aleatorios, S = para subredes).
- Encaminable en un área limitada, **no a Internet**. Independiente de operadora. Los 40 bits aleatorios hacen muy improbable la colisión.

**Unicast local a la ubicación (site-local):** `FEC0::/10` — **OBSOLETA**, reemplazada por las localmente únicas.

**Direcciones de migración:**
- Compatibles con IPv4 (`::/96`, en desuso, para túneles automáticos).
- Mapeadas a IPv4 (`::FFFF:/96`, p. ej. `::FFFF:193.147.162.130`, habituales en pilas duales).
- 6to4 (`2002:XXXX:XXXX::/48`).

### Direcciones imprescindibles de una interfaz
- Su **local al enlace** (autoconfiguración).
- Su dirección de **bucle** (loopback).
- Una **unicast**.
- La multicast **"a todos los nodos"** (`FF02::1`).
- Las multicast de los grupos a los que pertenezca.

Si además es **router**: añade la anycast de las subredes, la multicast "a todos los routers" (`FF02::2`) y las anycast configuradas.

---

## 6. Asignación de direcciones (jerárquica)

- **IANA** asigna, dentro de `2000::/3`, un **`/12` a cada RIR** (APNIC, ARIN, LACNIC, RIPE-NCC, AFRINIC).
- El RIR **no asigna a empresas, sino a ISP**. Al ISP se le da al menos un **`/32`**.
- Reparto típico del ISP al cliente:
  - **`/48`** por omisión (deja hasta `/64` para que el cliente haga subredes).
  - **`/64`** si solo habrá una subred.
  - **`/128`** si es usuario final con un solo equipo.

**Planificación (ejemplo ISP con un /32):** máscaras múltiplo de 4 bits; primer `/48` para infraestructura propia (enlaces PtP `/127`, LANs `/64`, loopbacks `/128`); clientes con `/48` agrupados geográficamente para poder agregar.

---

## 7. Multicast en detalle

Formato: `FF | flags (ORPT) | ámbito (4 bits) | grupo (112 bits)`.

**Ámbito (los valores que importan):** 1 = interfaz (loopback), 2 = enlace (no rutable), 5 = ubicación, 8 = organización (uso en VPNs), **E = global** (sale a Internet).

**Direcciones multicast reservadas (memoriza las clave):**
- `FF01::1` → todas las interfaces del nodo.
- **`FF02::1`** → todos los nodos del enlace.
- **`FF02::2`** → todos los routers del enlace.
- `FF02::9` → todos los routers RIP.
- `FF05::1:3` → todos los servidores DHCP.

**Dirección multicast de nodo solicitado (solicited-node) ⭐ — clave para ND:**
- `FF02::1:FFXX:XXXX`, donde `XX:XXXX` son los **24 bits menos significativos** del id. de interfaz.
- Solo la escucha un nodo concreto; todos tienen una. Se usa en vez de la difusión para "preguntar por un vecino".

**Mapeo multicast IPv6 → MAC:** prefijo `33:33` + los 32 bits menos significativos de la dirección multicast (no biunívoco, se pierden bits). Ej: `FF05::1:3` → `33:33:00:01:00:03`.

---

## 8. ICMPv6 ⭐

Versión mejorada de ICMP. **Código de cabecera 58.** Incorpora funciones que en IPv4 estaban separadas: **IGMP** (→ MLD), **ARP/RARP** (→ ND), establecimiento de vecindades (ND) y movilidad.

**Tipos de mensaje:**
- **De error:** destino inalcanzable, paquete demasiado grande, tiempo excedido, parámetro erróneo.
- **Informativos:** eco (ping), oyentes multicast (MLD, reemplaza IGMP), solicitud/anuncio de router, solicitud/anuncio de vecino, redirección.

**Descubrimiento de MTU de ruta:** la MTU mínima que un enlace debe soportar es **1280 octetos** (en IPv4 era mucho menor, 64). Como en IPv6 los routers **no fragmentan**, si quieres enviar >1280: envías el paquete, y si llega a un enlace donde no cabe, rebota un ICMPv6 "paquete demasiado grande" indicando la MTU → aprendes la MTU y reintentas.

---

## 9. Descubrimiento de vecino (ND) ⭐⭐ (¡esto es lo que cae en los diagramas!)

**Objetivo de ND:** determinar la dirección de enlace (MAC) de un vecino, encontrar routers, detectar direcciones duplicadas y monitorizar alcanzabilidad. Los paquetes ND con cuenta de saltos < 255 se ignoran (garantiza que vienen del enlace local).

### Solicitud y anuncio de router (RS / RA) — tipos 133 / 134
- **RS (133):** del equipo (origen `::` o su link-local) a **`FF02::2`** (todos los routers).
- **RA (134):** del router (origen su link-local) a **`FF02::1`** (todos los nodos), o a la unicast del que preguntó. Lleva: **prefijos, flag de autoconfiguración y MTU**. Se manda periódicamente o bajo demanda.

### Solicitud y anuncio de vecino (NS / NA) — tipos 135 / 136 ⭐
Es el **sustituto de ARP**:
- **NS (135):** origen = A, destino = **multicast de nodo solicitado de B** (NO broadcast). Datos = dirección de enlace de A. Pregunta: "¿cuál es la dirección de enlace de B?"
- **NA (136):** origen = B, destino = A. Datos = dirección de enlace de B. Flags: **R** (el emisor es router), **S** (respuesta solicitada, no periódica), **O** (revoca/override las anteriores → permite borrar la "caché ARP"). Puede ser espontáneo a `FF02::1` para propagar info nueva.

> **Pregunta trampa clásica:** ¿hace falta enviar algo a `FF:FF:FF:FF:FF:FF`? **NO** — IPv6 no tiene difusión; se usa la multicast de nodo solicitado, que solo molesta a un nodo (o muy pocos), no a todo el enlace.

### Detección de direcciones duplicadas (DAD) — tipo 135
Antes de usar una dirección, el equipo envía un **NS con origen `::`** preguntando por su propia dirección. Solo respondería alguien si esa dirección ya estuviera en uso. (Por eso va a la multicast de nodo solicitado y no directamente a A: A todavía no "existe" en la red.)

### Redirección — tipo 137
Un router (R1) informa a A de que hay un router/destino mejor (R2) para llegar a un destino.

### Ventajas del anuncio de router (RA)
Contiene la **IP del router** (no hace falta configurar gateway), la **MAC del router** (ahorra un ciclo "ARP"), y la **máscara/prefijo** (no hay que configurarla). Permite **renumerar** sin tocar los equipos, autoconfiguración sin estados y conocer la MTU.

---

## 10. SLAAC — Autoconfiguración sin estados ⭐⭐

Es el procedimiento por el que un equipo se configura solo, sin servidor:

1. El equipo arranca y envía un **RS**.
2. El router responde con un **RA** que lleva el **prefijo /64**.
3. El equipo forma su dirección = **prefijo del router + su propio EUI-64**.
4. (Antes de usarla, comprueba con **DAD** que no está duplicada.)

Basta con fijar el prefijo a /64 para que funcione. Para configuración más compleja (DNS, etc.) hace falta **autoconfiguración con estados (DHCPv6)** — el RA lleva un flag "DHCP disponible".

> **Diagrama de paso de mensajes completo (el de tu examen 2026):** A se enciende → DAD de su link-local → RS → RA (prefijo) → A forma su UGA y hace DAD de ella → ya puede resolver vecinos con NS/NA → envía el paquete UDP. En cada trama indica MAC origen/destino, IP origen/destino, protocolo encapsulado y contenido.

---

## 11. MLD — Descubrimiento de oyentes multicast ⭐

Equivale a IGMP de IPv4. **MLDv1 ≈ IGMPv2**, **MLDv2 ≈ IGMPv3**. Va sobre ICMPv6.

**Mensajes MLDv1:**
- **Query (tipo 130 general / 131…):** el router pregunta qué direcciones multicast atienden los equipos.
  - *General Query* (`FF02::1`): pregunta por todas.
  - *Address Specific Query*: pregunta por una dirección concreta.
- **Report (tipo 131):** el equipo indica la dirección que quiere atender (= JOIN).
- **Done (tipo 132):** el equipo indica que deja de atender (= LEAVE), se envía a `FF02::2`.

**Adhesión a grupo:** A envía Report (131) a la dirección multicast del grupo. Si B también quiere unirse, **no necesita enviar Report** (el router ya copia el flujo).

**Abandono:** A envía Done (132) a `FF02::2` → R1 envía Address-Specific-Query para ver si queda alguien → si B sigue interesado responde con Report, si no, R1 deja de copiar.

**Arranque rápido:** General Query a `FF02::1` → todos responden con Report (uno por dirección atendida); los emisores no repiten informes ya emitidos por otros que ven pasar.

---

## 12. DHCPv6

Mejora de DHCP: nuevo direccionamiento, más potente que SLAAC, sirve en entornos sin router, permite renumeración y registro automático DDNS.

**Funcionamiento:** como en IPv4, pero el cliente **primero busca routers** (RS/RA). Si los hay, mira el RA para ver si puede usar DHCP. Si no hay routers (o estando permitido), envía la petición a la multicast de servidores/repetidores usando su **link-local** como origen.
- `FF02::1:2` → todos los agentes DHCP (servidores y repetidores), ámbito enlace.
- `FF05::1:3` → todos los servidores DHCP, ámbito local.

---

## 13. Encaminamiento IPv6

Misma estrategia que IPv4: ruta por **prefijo coincidente más largo**, con cambios mínimos en los protocolos.

**RIPng:** vector de distancias, radio de 15 saltos, horizonte dividido + retorno envenenado, **puerto 521**, actualizaciones a la multicast **`FF02::9`**.

**OSPFv3:** va sobre IPv6 (no sobre IPv4). Usa `FF02::5` (todos los routers OSPF) y `FF02::6` (designados). Los id. de router/área siguen siendo de 32 bits pero ya no se basan en IPv4. Las vecindades usan direcciones de enlace; las LSA portan identificadores (no direcciones IPv4) y tienen alcance de inundación (enlace, área o AS).

---

## 14. IPv6 sobre enlace y DNS

- **IPv6 sobre Ethernet (RFC 2464):** soporta todas las variantes incluida VLAN. MTUs en RA superiores a 1500 se ignoran.
- **IPv6 sobre PPP (RFC 2472):** id. de protocolo PPP `0x0057`; direcciones por ICMPv6, no por LCP.
- **DNS:** registros **AAAA** (búsqueda directa nombre→IPv6) y **PTR** (inversa).

---

## 15. Migración y coexistencia con IPv4

**Alternativas:**
- **Pila dual:** implementar IPv4 e IPv6 a la vez; la aplicación elige versión según conteste el DNS o el formato del paquete. Es la más usada; permite actualización gradual.
- **Tunelado:** transportar IPv6 sobre IPv4.
- **Traducción de protocolos:** que un equipo solo-IPv6 hable con uno solo-IPv4.

**RFC 8305 (Happy Eyeballs):** el cliente resuelve a IPv4 e IPv6, intenta conectar por ambas casi a la vez y usa la que responda antes.

---

## Chuleta rápida (lo mínimo para el examen)

- **EUI-64:** MAC → insertar `FFFE` en medio + complementar 7º bit. ⭐
- **Prefijos clave:** UGA `2000::/3`, link-local `FE80::/10`, unique-local `FC00::/8`, multicast `FF00::/8`.
- **Multicast reservadas:** `FF02::1` nodos, `FF02::2` routers, nodo-solicitado `FF02::1:FFXX:XXXX`.
- **ND = ICMPv6:** RS 133 / RA 134 / NS 135 / NA 136 / Redirección 137.
- **NS/NA sustituye a ARP**, y NO usa broadcast (usa multicast de nodo solicitado).
- **SLAAC:** RS → RA (prefijo) → IP = prefijo + EUI-64 → DAD.
- **MLD:** Query 130 / Report 131 (JOIN) / Done 132 (LEAVE). ≈ IGMP.
- **Sin broadcast, sin fragmentación en routers, sin checksum.** Cabecera de 40 oct.
