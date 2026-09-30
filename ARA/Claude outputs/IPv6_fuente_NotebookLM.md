# IPv6 — Arquitecturas de Redes Avanzadas (US, 4º Telecomunicación)
## Material de repaso para generar un podcast explicativo

Este documento reúne toda la teoría de IPv6 vista en la asignatura y los tipos de ejercicio de examen que suelen aparecer, con ejemplos reales de convocatorias anteriores. Está pensado como fuente única para un resumen en audio (podcast) que explique el tema de principio a fin, conectando teoría con la forma en que se pregunta en examen.

---

## PARTE 1 — TEORÍA

### 1.1 Estructura general de una dirección IPv6
- 128 bits, escritos en 8 grupos de 4 dígitos hexadecimales.
- Se puede comprimir: quitar ceros a la izquierda de cada grupo, y sustituir UNA secuencia de grupos todo-ceros consecutivos por `::` (solo una vez en toda la dirección).
- La mayoría de direcciones siguen el patrón: 64 bits de prefijo de red + 64 bits de identificador de interfaz.

### 1.2 Jerarquía de asignación de direcciones globales
- **IANA** reparte bloques `/12` a cada **RIR** (Registro Regional de Internet: RIPE NCC en Europa, ARIN en Norteamérica, LACNIC en Latinoamérica, APNIC en Asia-Pacífico, AFRINIC en África).
- El **RIR** reparte bloques `/32` (mínimo) a cada **operador/ISP**.
- El **operador** reparte a sus **clientes**: `/48` si el cliente puede tener varias subredes, `/64` si solo tiene una, `/128` para un único dispositivo final.
- **Regla fija en toda subred final** (LAN o enlace punto a punto): siempre `/64`. Los bloques `/32` y `/48` son agregados que aún no se han repartido, no subredes reales.
- **Multihoming sin BGP**: un cliente conectado a dos operadores a la vez puede tener dos direcciones globales agregables simultáneas (una de cada bloque), sin necesitar sesiones BGP. Ojo: si el cliente está multihomed, **toda la LAN detrás del router de acceso** necesita los dos prefijos simultáneos, no solo el router — cada host de esa LAN necesita una dirección por cada prefijo del operador que le da servicio.

### 1.3 Tipos de dirección unicast
| Tipo | Prefijo | ¿Enrutable? | ¿Hasta dónde? |
|---|---|---|---|
| Global agregable | `2000::/3` | Sí | Todo Internet |
| Local única (unique-local) | `FC00::/8` y `FD00::/8` | Sí | Solo dentro de la organización |
| Local a la ubicación (site-local) — **OBSOLETA** | `FEC0::/10` | Sí (con bug de diseño) | Solo dentro de la organización |
| Local al enlace (link-local) | `FE80::/10` | **No** | Solo el enlace físico |

- **Global agregable**: estructura `GRP | SLA | Id.Interfaz` (RFC 3513). Es la que se agrega en las tablas de rutas (el operador solo anuncia su bloque completo, no cada `/64`).
- **Local al enlace**: obligatoria en TODA interfaz, siempre, automática, no depende de que exista un router. Se forma con el prefijo fijo `FE80::` (10 bits fijos + 54 bits a cero, porque no hace falta numerar subredes: solo hay un link-local por interfaz) + el identificador de interfaz (normalmente EUI-64). Un router **nunca** reenvía un paquete con origen o destino link-local a otro enlace — regla dura del protocolo.
- **Local única**: sustituta moderna de la site-local. Estructura `FXRR:RRRR:RRRR:SSSS | Id.Interfaz`, con 40 bits aleatorios para que la probabilidad de colisión entre dos organizaciones sea mínima. Útil para redes privadas que algún día podrían interconectarse.
- **Site-local (obsoleta)**: mismo concepto que la local única, pero el prefijo del "sitio" no era único → ambigüedad al conectar dos sitios. Por eso se sustituyó.

### 1.4 Direcciones de migración/transición
- **IPv4-compatible** (`::a.b.c.d`): obsoleta, no escala.
- **IPv4-mapped** (`::FFFF:a.b.c.d`): usada en sockets dual-stack para que una app IPv6 hable con un peer IPv4.
- **6to4** (`2002:XXXX:XXXX::/48`): XXXX:XXXX es la IPv4 en hexadecimal, para tunelizar IPv6 sobre una red IPv4.

### 1.5 Direcciones especiales
- **`::`** — no especificada. Se usa, por ejemplo, como origen al pedir dirección por DHCP. Nunca se asigna a una interfaz real ni se enruta.
- **`::1`** — loopback. Equivalente a 127.0.0.1 en IPv4.

### 1.6 Multicast
- Prefijo `FF00::/8`. Estructura: `FF` + flags `0RPT` + campo de ámbito (scope) + 112 bits de grupo.
- Ámbitos comunes: 1=loopback, 2=local al enlace, 4=administrativo, 5=sitio, 8=organización, E=global.
- Direcciones reservadas: `FF02::1` (todos los nodos del enlace), `FF02::2` (todos los routers del enlace).
- **No hay broadcast en IPv6** — todo lo que en IPv4 sería broadcast, en IPv6 se hace con multicast dirigido a un grupo concreto.
- **Solicited-node multicast**: `FF02::1:FFXX:XXXX`, donde los últimos 24 bits vienen del identificador de interfaz de una dirección unicast/anycast. Se usa en DOS casos, ambos relacionados con Neighbor Discovery:
  1. **DAD** (Duplicate Address Detection): antes de usar una dirección nueva, se pregunta "¿alguien tiene ya esta dirección?" — se hace una vez por cada dirección nueva que se configura.
  2. **Resolución de direcciones** (equivalente a ARP): "¿quién tiene esta IP, dame tu MAC?" — se repite cada vez que se necesita hablar con un vecino que no está en la caché.
- **Correspondencia IPv6 multicast → MAC Ethernet**: NO es biunívoca. Regla: prefijo fijo `33:33` + los **últimos 32 bits** de la dirección IPv6 multicast. Ejemplo: `FF05::1:3` → `33:33:00:01:00:03`. Esta MAC es adicional a la MAC unicast propia de la tarjeta — el NIC escucha ambas.

### 1.7 EUI-64 modificado (identificador de interfaz a partir de la MAC)
Pasos para convertir una MAC de 48 bits en un identificador de interfaz de 64 bits:
1. Partir la MAC en dos mitades de 24 bits (3 octetos cada una).
2. Insertar `FF:FE` justo en el medio.
3. Complementar el bit U/L (Universal/Local) del primer octeto — es el segundo bit contando desde la derecha. Esto convierte un `00` en `02`, un `02` en `00`, etc.

Ejemplo con MAC `00:11:22:33:44:0A`:
- Partir: `00:11:22` | `33:44:0A`
- Insertar FFFE: `00:11:22:FF:FE:33:44:0A`
- Complementar primer octeto (00→02): `02:11:22:FF:FE:33:44:0A`
- Como identificador de interfaz IPv6: `0211:22FF:FE33:440A`
- Dirección link-local resultante: `FE80::0211:22FF:FE33:440A`

El identificador de interfaz es el MISMO para todas las direcciones de un dispositivo que comparten esa MAC (link-local, global, etc.) — lo que cambia entre direcciones es solo el prefijo de red.

### 1.8 ND (Neighbor Discovery) — sustituye a ARP
- **RS/RA** (Router Solicitation / Router Advertisement, tipos ICMPv6 133/134): para descubrir routers y prefijos.
- **NS/NA** (Neighbor Solicitation / Neighbor Advertisement, tipos 135/136): para resolver MAC de un vecino — van a la multicast de nodo solicitado, NUNCA a broadcast (en IPv6 no existe la MAC de broadcast `FF:FF:FF:FF:FF:FF` para esto).
- **Redirect** (tipo 137).
- **DAD**: NS con dirección origen `::` preguntando por la propia dirección candidata, antes de empezar a usarla.

### 1.9 SLAAC (Stateless Address Autoconfiguration)
Proceso completo cuando un equipo arranca:
1. Se forma la dirección **link-local** de inmediato (prefijo fijo + EUI-64 de su MAC) — no necesita preguntar a nadie.
2. Se hace **DAD** sobre esa link-local (por si hay colisión en el enlace).
3. Se manda un **RS** (Router Solicitation) para pedir el prefijo de la red — **verificado en la diapositiva del profesor (pág. 83 del ARA-OCR): el RS se manda con IP origen `::`, no con la link-local ya validada**, aunque ya se disponga de ella. El propio profesor lo marca como pregunta ("¿por qué `::`?"): la respuesta razonable es que el router puede responder usando la MAC de origen de la propia trama Ethernet, sin necesitar la IP origen para nada, así que no hace falta "gastar" la link-local aquí — se mantiene la misma convención `::` que en el DAD. El RA sí responde por **unicast al demandante** (según la misma diapositiva: "se responde ICMPv6 134 a la unicast demandante").
4. El router responde con un **RA** (Router Advertisement), que lleva: el prefijo (para formar la dirección global), la MTU, flags de autoconfiguración, y opcionalmente la MAC del router (para ahorrar un ciclo de resolución). Origen de la RA: la **link-local del router** (nunca `::`, el router no está validando nada suyo).
5. Con el prefijo del RA + el mismo EUI-64, se forma la dirección **global** (o **localmente única/ULA**, si el enunciado lo pide así — el mecanismo es idéntico, solo cambia el prefijo que reparte la RA).
6. Se hace **DAD** también sobre la dirección global/ULA — mismo mecanismo que el DAD de la link-local (Target = la nueva dirección candidata), y la MAC/IP de nodo solicitado **no cambian** respecto al DAD anterior, porque dependen solo del identificador de interfaz (que es el mismo en todas las direcciones del equipo), no del prefijo.
7. A partir de aquí, el equipo ya puede comunicarse — el primer paquete de datos típico (en el ejercicio clásico) es UDP, aunque también puede ser un evento de multicast/MLD (ver más abajo). Si el destino está en otra subred (hay un router de por medio), la trama Ethernet se reescribe en cada salto (nuevas MAC origen/destino), pero la IP origen/destino del paquete nunca cambia en el trayecto. Y normalmente no hace falta ningún NS adicional antes de mandar el primer dato: la MAC del router ya la tiene el equipo por la opción de la RA, y la MAC del destino final (si lleva tiempo encendido) ya la tiene cacheada el router.

Ventajas del RA sobre ARP+configuración manual: lleva la IP y la MAC del router (ahorra un ciclo de resolución), lleva la máscara (no hace falta configurarla a mano en los equipos finales), permite renumerar toda la red sin tocar los equipos finales, y permite conocer la MTU del enlace.

### 1.10 MLD (Multicast Listener Discovery) — equivalente a IGMP para IPv4
Mensajes (todos ICMPv6, todos de ámbito de enlace — origen siempre link-local, nunca cruzan un router):
- **Query** (tipo 130): el router pregunta.
  - **General Query**: pregunta por TODAS las direcciones multicast que escucha cualquiera → destino `FF02::1` (todos los nodos). Uso periódico de mantenimiento.
  - **Address Specific Query**: pregunta si alguien sigue escuchando UNA dirección concreta → destino la propia dirección del grupo. Se usa justo después de recibir un DONE, antes de dejar de reenviar ese grupo.
- **Report** (tipo 131, ≈ JOIN): el host indica que quiere atender una dirección → destino **la propia dirección del grupo** (no "todos los routers").
- **Done** (tipo 132, ≈ LEAVE): el host indica que deja de atender una dirección → destino **`FF02::2`** (todos los routers del enlace).

Detalle clave: **si el flujo de un grupo YA está activo en tu segmento** (porque otro host ya mandó el Report antes), un host que se quiere unir **no necesita mandar Report** — simplemente empieza a escuchar esa MAC multicast localmente, y el router ya está copiando el flujo. Por el mismo motivo, si nunca mandó Report, tampoco manda Done al irse — el router no sabe individualmente que estuvo ahí.

Proceso completo cuando el último miembro de un grupo se va:
1. El host manda **DONE** → `FF02::2` (contenido: qué grupo abandona).
2. El router, al no saber si era el único miembro, manda una **Address Specific Query** al grupo en cuestión, con un Maximum Response Delay.
3. Espera esa ventana de tiempo.
4. Si nadie responde con un **Report**, el router concluye que no queda nadie y deja de reenviar ese grupo hacia esa interfaz (cambio de estado interno, no genera tráfico).

### 1.11 Elección de direcciones (RFC 6724)
Cuando un host tiene varias direcciones candidatas (de origen o destino) para una comunicación, sigue un conjunto de reglas de preferencia: mismo ámbito antes que ámbito distinto, coincidencia de prefijo más larga, evitar direcciones obsoletas/deprecadas, preferir el orden que da el DNS, etc. No es tan preguntado como el resto, pero el libro le dedica una diapositiva completa — conviene tenerlo identificado aunque sea a nivel de "existe y para qué sirve".

### 1.12 Por qué IPv6 no fragmenta en los routers
Objetivo de diseño: acelerar el reenvío en los routers, evitando el coste de CPU de fragmentar en cada salto y la fragilidad de perder un fragmento en redes con muchos saltos. La fragmentación se traslada por completo al **host origen**, mediante **Path MTU Discovery** (el router que no puede reenviar un paquete por ser demasiado grande manda un ICMPv6 tipo 2, "Packet Too Big", en vez de fragmentarlo él). Existe una MTU mínima obligatoria de enlace de **1280 octetos** (frente a los 64 de IPv4).

### 1.13 "Una interfaz puede tener varias direcciones de cualquier tipo" + "No hay difusión"
Estas dos frases del libro están relacionadas por causa-efecto: como no existe broadcast, todo se apoya en multicast, y eso obliga a que las interfaces manejen simultáneamente varias suscripciones multicast y varias direcciones unicast a la vez (link-local siempre + global si hay red + multihoming con varias globales si hay varios operadores).

---

## PARTE 2 — TIPOS DE EJERCICIO DE EXAMEN SOBRE IPv6

Hay 4 tipos de ejercicio "grande" que se repiten en las convocatorias de esta asignatura.

### Tipo 1 — Asignación de direcciones
Dos variantes:
- **Variante A — Jerarquía y conteo**: dado un escenario con varios operadores y clientes, asignar rangos a los operadores y contar cuántas direcciones globales agregables hacen falta en total (contando dominios de difusión, no hosts). Ejemplos reales: examen de junio 2017 pregunta 5a (dos operadores, dos clientes A/RA y B/RB, cada cliente multihomed a los dos operadores → hacía falta contar bien las interfaces multihomed, la trampa típica es olvidar que el cliente está conectado a MÁS de un operador), examen de diciembre 2017 pregunta 4a (tres operadores, cuatro clientes).
- **Variante B — Asignación por interfaz**: dado un router concreto de la topología, asignar dirección + subred + máscara a cada una de sus interfaces. Ejemplo real: examen de julio 2018 pregunta 1d (router "14", conectado a TRES operadores a la vez más una LAN compartida con dos clientes — la trampa es no contar bien cuántos operadores tocan a ese router).

Trampas típicas de este tipo de ejercicio: un router con N interfaces necesita N direcciones globales (nunca "una para el router"); un dominio de difusión es una sola subred aunque tenga muchos hosts; la máscara casi siempre es `/64`; la link-local es obligatoria pero no cuenta en el total pedido; si un cliente está multihomed a varios operadores, tanto sus enlaces de subida como su LAN completa necesitan un prefijo por cada operador.

### Tipo 2 — Diagrama de paso de mensajes: resolución de direcciones (ND, sin ARP)
Ejemplo real: examen de diciembre 2014 pregunta 2 — "En IPv6 no existe ARP. Explique, en un diagrama de paso de mensajes, cómo un equipo determina la MAC destino para una IP dada. Indique si hace falta algún envío a FF:FF:FF:FF:FF:FF." La respuesta pasa por Neighbor Solicitation a la dirección de nodo solicitado del destino, y Neighbor Advertisement de vuelta con la MAC real — y la respuesta a la pregunta trampa es que NO, nunca hace falta broadcast, porque IPv6 siempre usa multicast dirigido.

### Tipo 3 — Diagrama de paso de mensajes: SLAAC completo
El ejercicio "grande": un equipo arranca apagado, hace DAD de su link-local, manda RS, recibe RA, forma su dirección global, hace DAD de la global, y termina enviando un primer paquete de datos. Ejemplo real — el examen del propio curso de este alumno (enero 2026, pregunta 3): "Las direcciones 802.1 de cada interfaz son... A está inicialmente apagado, el resto lleva tiempo encendido. Asigne direcciones localmente únicas. Represente el tráfico desde que se enciende A hasta que recibe de él un paquete UDP. Indique MACs, IPs, protocolo encapsulado y contenido de cada trama."

**Pista relevante para la próxima convocatoria**: según un compañero que se presentó a la convocatoria anterior y fue a revisión con el profesor, el final de este ejercicio podría NO terminar en un paquete UDP genérico, sino en algo relacionado con multicast/MLD (grupo de vecinos) — es decir, el Tipo 3 y el Tipo 4 (ver abajo) podrían fusionarse en un solo ejercicio.

### Tipo 4 — Diagrama de paso de mensajes: MLD / multicast
Unirse y/o abandonar un grupo multicast, con las reglas de Report/Done ya explicadas arriba. Ejemplos reales: examen de junio 2014 pregunta 5, examen de enero 2015 pregunta 2 (ambos: A y B empiezan desde cero, nadie recibe nada al principio — así que el primero en unirse SÍ manda Report), y un examen de wuolah más reciente pregunta 3 (A emite el flujo, B ya lo recibía desde el principio, C se une después sin necesitar Report porque el flujo ya estaba activo en su segmento, y luego C y B se van en momentos distintos — el último en irse sí genera DONE + Address Specific Query).

### Teoría aplicada — elegir el tipo de dirección según el servicio
A veces la teoría de tipos de dirección no se pregunta suelta, sino metida dentro de un ejercicio de diseño: dado un escenario con varios servicios (uno de datos interno sin salida a Internet, uno de telefonía interna, uno de vídeo multicast hacia decodificadores), razonar qué tipo de dirección IPv6 (global, local única, multicast...) usar para cada uno. Ejemplo real: examen de diciembre 2019 pregunta 4a.
