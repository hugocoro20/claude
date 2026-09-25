# Plan de estudio ARA — Examen jueves 18/06, 10:30–13:00

**Objetivo:** sacar ≥4 en teoría (con tu 9,54 en prácticas, un 4 → nota final 5,39 = aprobado).
**Estrategia:** el examen es ~30% teoría + ~70% problemas (3 tipos: BGP, IPv6, VPN). Si clavas los 3 problemas, el aprobado está hecho. Dedícale el grueso del tiempo a eso.
**Ritmo:** ~2-3 h al día. No hace falta más para un 4, ya conoces la práctica.

---

## Domingo 14 — BGP (el más recurrente)

**Teoría (1 h):**
- Tipos de sesión: **iBGP** (dentro del AS, en malla) vs **eBGP** (entre AS distintos). Por qué se necesita iBGP.
- Atributos clave: **AS_PATH** (vector de caminos, detecta bucles), **NEXT_HOP**, **LOCAL_PREF** (solo iBGP, mayor = mejor, elige salida), **MED** (a vecinos externos, menor = mejor, elige entrada), **ORIGEN** (IGP<EGP<desconocido).
- Orden de selección de ruta (prelación): next-hop alcanzable → prefijo más específico → mayor LOCAL_PREF → AS_PATH más corto → menor origen → menor MED → eBGP sobre iBGP → menor coste IGP → menor router-ID.
- Políticas: cliente-proveedor vs entre pares (peering). **Política de "valle libre"**: un operador no propaga a un peer/proveedor las rutas aprendidas de otro peer/proveedor (solo propaga las de sus clientes). No se aplica entre cliente-proveedor.
- Escalabilidad (memoriza las 6): refresco de rutas, grupos de vecinos, mitigación de oscilaciones, confederaciones, **reflectores de rutas**, [route-refresh].
- Seguridad: ataques (agujero negro, redirección, redistribución 0.0.0.0/0). **Incidente Pakistán 2008**: AS17557 anunció 208.65.153.0/24 (más específico que el /22 de YouTube) y NO limitó el anuncio a Pakistán → bloqueo mundial. Solución correcta: filtrar el anuncio para que no salga del AS / usar políticas de exportación.

**Problemas (1-1,5 h):** resuelve los de vectores de camino:
- `ex201412` P1, `ex201501` P1 (con atributos), `ex201806` P1, `ex201812` P1.

---

## Lunes 15 — IPv6

**Teoría (1 h):**
- Direcciones: **global agregable** (2000::/3), **local al enlace** (FE80::/10), **local única**, multicast (FF00::/8). No hay broadcast.
- **EUI-64 modificado**: MAC 48 bits → insertar FFFE en medio + complementar bit U/L. Ej: 0011:22FF:FE33:445A.
- **SLAAC**: el equipo arranca, envía RS → el router responde con RA (prefijo /64) → el equipo forma su IP = prefijo + EUI-64. Antes hace **DAD** (NS a su propia dirección) para comprobar que no está duplicada.
- **ND (sustituye a ARP)**: para saber la MAC de un vecino, NS a la multicast de nodo solicitado (no broadcast) → el vecino responde NA. RS/RA para routers, redirección.
- **MLD** (≈ IGMP en IPv6): gestión de grupos multicast.

**Problemas (1-1,5 h):** los tipos son pocos, hazlos todos:
- Asignar direcciones: `ex201706` P5a, `ex201802` P4a, `ex201806` P1d.
- Diagrama paso de mensajes: `ex201412` P2 (ND), `ex201501` P2 (MLD), y **el de tu examen `exaara2526-1c` P3 (SLAAC completo)** — ese es el más probable.

---

## Martes 16 — VPN (el que más puntos vale)

**Teoría (1,5 h):**
- Arquitectura IETF: **CE** (cliente), **PE** (frontera del operador, hace el trabajo), **P** (núcleo, solo transporta), **AC** (circuito de acceso CE↔PE), **PWE3** (pseudocable extremo a extremo, unidireccional → 2 por sentido), **túnel** (transporta varios PW).
- **VPWS** (L2VPN punto a punto): el PE solo conmuta por el AC de entrada, no aprende MAC. CE poda bucles con RSTP.
- **VPLS** (L2VPN emulando un puente): el PE actúa como switch virtual (**VSI**), aprende MAC, malla total de PWE3 con horizonte dividido (sin RSTP en troncal). H-VPLS añade jerarquía.
- **L3VPN** (RFC 4364): el PE tiene una **VRF** por cliente, usa iBGP+MPLS, la red MPLS solo transporta entre VRF.
- 802.1ad (QinQ): S-TAG del operador + VID del cliente, hasta 4094 abonados. 802.1ah (PBB / MinM): separa dorsal y metro, I-SID, B-VID.
- **Cómo elegir el servicio**: si el cliente da tramas Ethernet/VLAN → L2VPN (VPWS si es punto a punto sin malla; VPLS si quiere todos-con-todos como una LAN). Si da paquetes IP → L3VPN.

**Problemas (1,5 h):** monta la red y cuenta CE/PE/AC/PWE3/túnel/VRF/VSI:
- `ex201412` P3, `ex201706` P5c, `ex201806` P1e, `ex201812` P1d, `ex201906` P1, y **`exaara2526-1c` P4** (el tuyo).

---

## Miércoles 17 — Teoría de preguntas cortas + repaso

**Preguntas cortas típicas (1,5 h):** prepara respuestas breves de:
- **OAM Ethernet**: diferencias 802.3ah (link, punto a punto, lento subtipo 3) vs Y.1731/802.1ag (servicio, extremo a extremo, CFM). → `ex201606` P3, `ex201912` P1.
- **PON**: diferencias capa MAC/física EPON (IEEE 802.3ah) vs GPON (ITU-T G.984). → `ex201906` P4, `ex201802` P1, `ex201812` P2.
- **MPLS**: conservación de etiquetas, apilado, LDP. → `ex201802` P2.
- **Registro 802.3ah** (diagrama paso de mensajes). → `ex201706` P1, `ex201812` P3.
- **Funciones universales de encaminamiento** y familias (vector distancia vs estado de enlace). → `ex201706` P2.
- LLDP, VXLAN (encapsula en UDP 4789, VNI 24 bits), triple oferta (por si acaso, lectura rápida).

**Repaso (1 h):** revisa los 3 problemas que más te costaron de los días anteriores.

---

## Jueves 18 — Examen 10:30–13:00

- Tienes la mañana: repaso tranquilo antes de salir (atributos BGP, pasos de SLAAC y la tabla CE/PE/AC/PWE3). 2,5 h de examen da margen, no hay prisa.
- En el examen: empieza por el problema que mejor domines. Sé conciso (el enunciado avisa: no puntúan lo que exceda el espacio). En los de montar red, dibuja el esquema y justifica brevemente cada elemento.

---

### Resumen de prioridad (si vas justo de tiempo)
1. **VPN** (más puntos) → 2. **BGP** (más recurrente) → 3. **IPv6** (pocos tipos) → 4. **Teoría corta**.
