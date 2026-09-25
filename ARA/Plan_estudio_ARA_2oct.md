# Plan de estudio ARA — Examen 2ª convocatoria, viernes 2 de octubre de 2026

**Objetivo:** ≥4 en el examen. Con tu 9,54 de prácticas (peso 25%) y el examen al 75%:
`0,25 × 9,54 + 0,75 × 4 = 5,39` → **aprobado** con margen. No hace falta bordarlo, pero como esta vez tienes 6 semanas por delante (hoy es 18/08), aprovecha para dejarlo más sólido que un simple "raspa el 4" — apunta a un 5-6 cómodo por si el examen sale más duro de lo esperado.

**Contexto:** no te presentaste a la de junio (18/06), así que este plan sustituye al anterior (`Plan_estudio_ARA.md`, que puedes seguir usando como referencia rápida de teoría BGP/VPN — mucho de ese contenido está reaprovechado aquí). Esta vez, al tener más tiempo, el plan reparte el temario en 6 semanas + repasos finales en vez de un sprint de 4 días.

**Sobre las referencias a página de `ARA-OCR.pdf`:** todas las páginas que cito abajo son el **número impreso al pie de cada diapositiva** (el mismo por el que te guías tú), no el contador de página del lector de PDF. Confirmado contigo: tu página 8 = mi página 11 del archivo → hay un desfase constante de **3** (página impresa = página de archivo − 3). Ya está corregido en todo el documento.

**Estructura del examen (según los modelos):** ~30% teoría + ~70% problemas, tres bloques recurrentes: **BGP, IPv6, VPN**, más preguntas cortas de teoría (OAM Ethernet, PON, MPLS, registro 802.3ah, familias de encaminamiento...).

**Ritmo sugerido:** 3-4 sesiones de ~1,5-2 h por semana en las semanas 1-4 (temario), y sesiones más largas (exámenes completos cronometrados) en las semanas 5-7. Ajusta el ritmo a tu disponibilidad real — sobra tiempo de margen.

**Material de referencia en la carpeta:**
- `Plan_estudio_ARA.md` — teoría BGP y VPN ya resumida (reaproveitada abajo).
- `Teoria_IPv6.md` — apuntes completos de IPv6 con lo marcado con ⭐ como lo más probable en examen.
- `Examenes/` — exámenes de 2013 a 2026, incluido **`exaara2526-1c.pdf`** (1ª convocatoria de tu propio curso 2025-26 — el más parecido en estilo al que te toca, guárdalo para el final como simulacro).

---

## Pistas de un compañero (examen real de junio + revisión posterior)

Un compañero de curso sí se presentó a la convocatoria de junio y luego fue a la revisión con el profesor. Esto es lo que contó (tomarlo como orientativo, no como filtración segura — pero encaja con lo que ya sabíamos y añade detalle nuevo):

- **Nadie aprobó** en su convocatoria de junio, así que el profesor fue repasando fallo por fallo con cada alumno en la revisión.
- **Conformado de tráfico CIR/CBS/EIR/EBS (MEF):** salió un ejercicio de teoría de tráfico — "el del embudo que se llena de agua" — de calcular tiempos de llenado del cubo verde/amarillo. Comprobado contra `ARA-OCR.pdf` (págs. 162-163): es el modelo de perfiles de ancho de banda MEF con CIR/CBS/EIR/EBS, no el leaky/token bucket genérico. **No estaba en el plan original**, lo añado abajo en la Semana 4. El compañero cree que puede repetir en octubre.
- **IPv6:** en junio salió **exactamente el mismo ejercicio que en la 1ª convocatoria** (`exaara2526-1c` P3, el de SLAAC). En la revisión, el profesor comentó que para la próxima (la tuya, 2 oct) podría plantear una variante: en vez de terminar con el envío de un paquete UDP, quizá termine con algo relacionado con un **grupo de vecinos / multicast**, y en vez de un router en la topología, un **puente**. Comprobado contra `ARA-OCR.pdf`: el bloque de **MLD** (pág. 86) existe como tema real, justo a continuación del de **ND/SLAAC** (págs. 84-85), así que la parte de "multicast" encaja perfectamente con un cambio de MLD en vez de un paquete UDP genérico. Lo de "un puente en vez de un router" es más raro — en los apuntes, RS/RA/SLAAC son siempre cosa de un **router** (un puente no participa en ND/SLAAC) — así que puede que el compañero recordara mal ese detalle, o que no se refiera al mismo diagrama. Trátalo con más cautela que el resto.
- **VPN:** en junio **no repitió** el ejercicio de la 1ª convocatoria — cambió la topología (4 sedes, 2 clientes y 2 sedes por ciudad) y la tecnología te la daban ya decidida (**VPWS**), no había que elegirla. Pedía: dibujar la topología, justificar tipo y número de conexiones, y asignar IPs.
- **Trama MAC CE→PE:** en el ejercicio 4 pedían dibujar la trama MAC que pasaría de un CE a un PE con su etiquetado correspondiente. Comprobado contra `ARA-OCR.pdf` pág. 136 ("PWE3 Ethernet para MPLS, RFC 4448"): es exactamente el apartado que explica cómo puede llegar la trama al PE (**bruta** o **etiquetada**, con etiqueta **delimitadora** o **no delimitadora** de abonado) y qué debe hacer el PE en cada caso (eliminar la etiqueta, no tocarla, insertarla o insertar otra). Detalle abajo en la Semana 3.
- **Encapsulado 802.1Q / 802.1ad / 802.1ah:** pregunta teórica sobre qué le pasa a una trama 802.3 o a una trama ya etiquetada 802.1Q/802.1ad al entrar en un puente 802.1Q, 802.1ad o 802.1ah. Comprobado contra `ARA-OCR.pdf` — es una pregunta real y respondible con contenido de tres sitios distintos de los apuntes: puentes 802.1Q (pág. 7 — la que estás mirando ahora mismo), apilado 802.1ad/QinQ (pág. 128) y encapsulado MAC-in-MAC 802.1ah/PBB (pág. 144). Respuesta desarrollada abajo en la Semana 3.

### Audio de un compañero (23/9/2026, convocatoria extraordinaria/reciente — transcrito y contrastado el 25/9)

Un compañero (el mismo, ya presentado a 1ª y 2ª convocatoria de este curso) contó por audio lo que cayó en una convocatoria muy reciente (probablemente la extraordinaria de septiembre, justo antes de la tuya). Cuatro puntos, los cuatro coherentes con lo de arriba — **refuerzan, no contradicen, las pistas de junio**:
1. **Conformado de tráfico MEF (CIR/CBS/EIR/EBS):** volvió a caer, "casi calcado" (cambian los datos numéricos, no el planteamiento). Van ya dos convocatorias seguidas con este ejercicio → prioridad alta, y ya tienes el método fijado arriba (con las unidades corregidas).
2. **IPv6:** un ejercicio "calcado" del de `exaara2526-1c` P3 (SLAAC). Confirma, otra vez, que ese diagrama es el más rentable de dominar.
3. **802.1Q/802.1ad/802.1ah:** la misma pregunta de la matriz completa (qué hace cada tipo de puente con cada tipo de trama de entrada, "ir uno a uno"). Tu compañero la tiene resuelta a mano (ver `WhatsApp Image 2026-09-23 at 16.41.32.jpeg`, ya cotejada contra el libro) — literalmente una chuleta lista para memorizar.
4. **VPN:** un ejercicio donde el enunciado forzaba VPWS por alguna restricción oculta (no recordaba el detalle exacto de sedes/requisitos). No hay detalle suficiente para reconstruirlo, pero refuerza que debes dominar bien el criterio "¿por qué este enunciado exige VPWS y no VPLS/L3VPN?" como parte del triaje inicial de cualquier problema de VPN.

---

## Semana 1 (18-24 ago) — BGP

**Teoría (1-1,5 h):**
- **Necesidad BGP** (`ARA-OCR.pdf` pág. 40): no siempre es necesario — solo para proveedores/operadores, o si se precisa conexión a más de un proveedor. Si un cliente usa direcciones asignadas por su único proveedor, no hace falta BGP (el proveedor ya sabe encaminar a su propio bloque). Si quiere conexión a más de un proveedor (multihoming) con direcciones propias, necesita BGP en todos los enlaces. Si intenta multihoming usando direcciones prestadas de uno de los proveedores, falla por el efecto del **prefijo más específico** (el proveedor que reciba el anuncio más específico se lleva todo el tráfico, aunque no sea el enlace que querías) — por eso al final se le obliga a tener direcciones propias y BGP en todos los puntos.
- Tipos de sesión: **iBGP** (dentro del AS, en malla) vs **eBGP** (entre AS distintos). Por qué se necesita iBGP.
- Atributos clave: **AS_PATH** (vector de caminos, detecta bucles), **NEXT_HOP**, **LOCAL_PREF** (solo iBGP, mayor = mejor, elige salida), **MED** (a vecinos externos, menor = mejor, elige entrada), **ORIGEN** (IGP<EGP<desconocido).
- Orden de selección de ruta: next-hop alcanzable → prefijo más específico → mayor LOCAL_PREF → AS_PATH más corto → menor origen → menor MED → eBGP sobre iBGP → menor coste IGP → menor router-ID.
- **Efecto de las políticas / Exportación** (`ARA-OCR.pdf` págs. 34 y 55): dos tipos de relación entre AS — **cliente-proveedor** (el cliente paga; regla que se cumple SIEMPRE: el cliente nunca anuncia a su proveedor prefijos que no sean suyos, para no hacer de tránsito gratis entre operadores) y **entre pares/peering** (sin pago, se reparten gastos; si un operador anuncia a un peer lo aprendido de otro proveedor/peer distinto, depende del acuerdo comercial entre ambos — no es una regla fija, es "a veces"). ⚠️ **Esto es literalmente la pregunta P1 de `exaara2526-1c` (tu propio curso, 1ª convocatoria, 1.5 puntos)**: te dan la regla del cliente (la que siempre se cumple) y te piden explicar la otra (la de peering) e indicar cuándo no se aplica y por qué — muy probable que repita algo parecido en tu convocatoria.
- Escalabilidad (memoriza las 6): refresco de rutas, grupos de vecinos, mitigación de oscilaciones, confederaciones, reflectores de rutas, route-refresh. (Ojo: en "reflectores de rutas" la palabra "cliente" significa otra cosa — un vecino iBGP que depende del reflector — no confundir con el cliente-proveedor de arriba.)
- Seguridad: ataques (agujero negro, redirección, redistribución 0.0.0.0/0). **Incidente Pakistán 2008**: AS17557 anunció 208.65.153.0/24 (más específico que el /22 de YouTube) sin limitar el anuncio a Pakistán → bloqueo mundial. Solución: filtrar el anuncio / políticas de exportación.

**Problemas (2-3 h repartidas):**
- ⚠️ **Habilidad que hay que dominar sí o sí — "determine el número y tipo de sesiones BGP":** comprobado, es la primera sub-pregunta de prácticamente todos los problemas de BGP de la carpeta (`ex201312`, `ex201406`, `ex201501`, `ex201606`, `ex201802`, `ex201806`, `ex201812`, `ex201906`). Método: 1 sesión **eBGP** por cada enlace que cruce una frontera de AS; y dentro de cada AS, identifica qué routers hablan BGP (los que tocan el exterior **más** cualquier router interno que esté en el camino entre dos salidas del AS — ver "Necesidad de iBGP" en `ARA-OCR.pdf` pág. 42-43) y cuenta **n·(n−1)/2 sesiones iBGP** entre ellos (malla completa, salvo que el enunciado mencione reflectores de rutas). Practícalo en cada problema de esta semana antes de pasar al resto del enunciado.
- `ex201412` P1, `ex201501` P1 (con atributos), `ex201806` P1, `ex201812` P1.
- Extra si te sobra tiempo: abre `ex201312` y `ex201406` y localiza sus problemas de BGP (vector de caminos) — son los dos exámenes que no están mapeados en este plan, así que identifícalos tú mismo esta semana.

---

## Semana 2 (25-31 ago) — IPv6

**Teoría (1,5-2 h, usa `Teoria_IPv6.md` completo):**
- Cabecera IPv6 (40 oct, 8 campos) vs IPv4: qué se elimina (fragmentación, opciones, checksum, longitud de cabecera), qué se renombra (TTL→saltos, protocolo→siguiente cabecera), qué se añade (etiqueta de flujo).
- Direcciones: **UGA** (2000::/3), **link-local** (FE80::/10, obligatoria), **unique-local** (FC00::/8 o FD00::/8), multicast (FF00::/8). No hay broadcast.
- **EUI-64 modificado**: insertar FFFE en medio de la MAC + complementar el 7º bit (U/L). Practica el ejemplo hasta hacerlo de memoria.
- **ND (sustituye a ARP)**: RS/RA (133/134) para routers, NS/NA (135/136) para vecinos — va a la multicast de nodo solicitado, NUNCA a broadcast. Redirección (137).
- **DAD**: NS con origen `::` preguntando por la propia dirección, antes de usarla.
- **SLAAC**: RS → RA (prefijo /64) → IP = prefijo + EUI-64 → DAD. (`ARA-OCR.pdf` págs. 84-85.)
- **MLD** (≈ IGMP): Query (130) / Report (131, join) / Done (132, leave). (`ARA-OCR.pdf` pág. 86.)

**Problemas (2-3 h):**
- Asignar direcciones: `ex201706` P5a, `ex201802` P4a, `ex201806` P1d.
- Diagramas de paso de mensajes: `ex201412` P2 (ND), `ex201501` P2 (MLD).
- **Guárdate `exaara2526-1c` P3 (SLAAC completo) para la semana 6/7** como parte del simulacro — es el examen de tu propio curso y ese tipo de diagrama es el más probable que repita formato.
- ⚠️ Según un compañero, en el examen de octubre podría variar el final del diagrama SLAAC/ND: en vez de terminar en el envío de un paquete UDP, podría acabar en algo de **grupo de vecinos / multicast (MLD)**, y en vez de un router en la topología, un **puente**. No está confirmado — repasa igualmente ND, DAD, SLAAC y MLD juntos para cubrir cualquier variante (ver "Pistas de un compañero" arriba).

---

## Semana 3 (1-7 sep) — VPN

**Teoría (2 h):**
- Arquitectura IETF: **CE** (cliente), **PE** (frontera del operador), **P** (núcleo, solo transporta), **AC** (circuito de acceso CE↔PE), **PWE3** (pseudocable extremo a extremo, unidireccional → 2 por sentido), **túnel** (transporta varios PW).
- **VPWS** (L2VPN punto a punto): el PE solo conmuta por el AC de entrada, no aprende MAC. CE poda bucles con RSTP.
- **VPLS** (L2VPN tipo puente): el PE actúa como switch virtual (VSI), aprende MAC, malla total de PWE3 con horizonte dividido (sin RSTP en troncal). H-VPLS añade jerarquía.
- **L3VPN** (RFC 4364): VRF por cliente en el PE, iBGP+MPLS, la red MPLS solo transporta entre VRF.
- 802.1ad (QinQ): S-TAG del operador + VID del cliente, hasta 4094 abonados. 802.1ah (PBB/MinM): separa dorsal y metro, I-SID, B-VID.
- **Cómo elegir el servicio**: tramas Ethernet/VLAN → L2VPN (VPWS si es punto a punto sin malla; VPLS si es todos-con-todos como una LAN). Paquetes IP → L3VPN.

**Problemas (2-3 h) — monta la red y cuenta CE/PE/AC/PWE3/túnel/VRF/VSI:**
- `ex201412` P3, `ex201706` P5c, `ex201806` P1e, `ex201812` P1d, `ex201906` P1.
- **`exaara2526-1c` P4 (el de tu curso) guárdalo también para el simulacro final.**
- ⚠️ Según un compañero, en junio el ejercicio de VPN **no repitió** la topología de la 1ª convocatoria: puso 4 sedes (2 clientes × 2 sedes por ciudad) y dio ya decidida la tecnología a usar (VPWS), pidiendo dibujar topología, justificar conexiones y asignar IPs. También pidió dos preguntas de teoría que ya venían en los apuntes y que **no estaban explícitamente en el plan original** — las dos verificadas y desarrolladas abajo.

**Trama MAC de CE a PE (verificado, `ARA-OCR.pdf` pág. 136, "PWE3 Ethernet para MPLS"):**
- La trama que llega al PE por un AC puede venir **bruta** (sin etiqueta con significado para el operador) o **etiquetada** (con una etiqueta que el operador sí interpreta).
- Esa etiqueta, si existe, puede ser **delimitadora** (el CE la puso para diferenciar varios abonados que comparten el mismo PE) o **no delimitadora** (una VLAN propia del cliente que al operador no le dice nada).
- Según la combinación, lo que hace el PE al encapsular sobre el PWE3 es: bruta → **no hace nada** (la trama va tal cual); etiquetada delimitadora → **elimina** la etiqueta antes de meterla en el PWE3; etiquetada no delimitadora → **no hace nada** (la deja, es transparente) o **inserta otra** si además hay que añadir una etiqueta de servicio propia. Dibuja las 4 combinaciones tú mismo con la tabla de la página 136 delante hasta que te salga sin mirarla.

**Qué pasa cuando una trama entra en distintos tipos de puente (verificado en 3 sitios de `ARA-OCR.pdf`):**
- **Trama sin etiquetar (802.3) entra en un puente 802.1Q** (pág. 7): el puente puede **aceptarla y añadirle la etiqueta** de la VLAN por defecto de ese puerto (PVID), o **rechazarla** si el puerto no está configurado para tramas sin etiquetar. (Justo la página que estabas mirando — el apartado siguiente, pág. 8, ya menciona que "802.1Q no prohíbe apilar etiquetas", que enlaza con el punto siguiente.)
- **Trama ya etiquetada (802.1Q, C-VID del cliente) entra en un puente 802.1ad / QinQ** (pág. 128): el puente **no toca la etiqueta del cliente**, le añade encima una **segunda etiqueta S-TAG** propia del operador → apilado de VLAN (hasta 4094×4094 combinaciones). Un puente 802.1d "no-VLAN" simplemente conmutaría mirando solo la MAC, ignorando cualquier etiqueta.
- **Trama etiquetada (802.1Q o ya con doble etiqueta 802.1ad) entra en un puente 802.1ah / PBB** (pág. 144): la trama completa del cliente, **con todas sus etiquetas incluidas**, se mete **entera** dentro de una trama nueva del operador (MAC-in-MAC), con sus propias direcciones MAC de dorsal, un **B-TAG** (VLAN de dorsal) y un **I-SID** (identificador de servicio) — cliente y operador no se ven las MAC ni las VLAN entre sí.
- Resumen para el examen: **más VLAN encima = apilado (QinQ/802.1ad)**; **la trama entera envuelta en otra = encapsulado MAC-in-MAC (PBB/802.1ah)**; un puente 802.1Q normal solo añade o quita una etiqueta, nunca encapsula.

---

## Semana 4 (8-14 sep) — Teoría corta y bloques menores

**Conformado de tráfico Ethernet (MEF) — CIR/CBS/EIR/EBS, el "cubo" real de los apuntes (1 h, NUEVO — corregido):**
- Comprobado contra `ARA-OCR.pdf` (págs. 162-163, apartado "MEF: Atributos del servicio" / "Conformado de tráfico", justo al lado del bloque de OAM Ethernet / LLDP / TPMR). **No es el leaky bucket / token bucket genérico** que puse en la primera versión de este plan — es el modelo específico de la asignatura, así que descarta esa versión anterior y usa esta.
- **Perfil de ancho de banda MEF**, con 5 parámetros: **CIR** (Committed Information Rate, tasa garantizada), **CBS** (Committed Burst Size, ráfaga garantizada), **EIR** (Excess Information Rate, tasa "de más" tolerada), **EBS** (Excess Burst Size, ráfaga "de más" tolerada) y **CM** (Color Mode, si el usuario ya marca el DEI).
- **Conformado (3 colores):** tráfico por debajo de CIR/CBS → **verde**, aceptado tal cual. Tráfico por encima pero dentro de EIR/EBS → **ámbar/amarillo**, se cursa pero marcado **DEI=1** (se descartará primero si hay congestión). Tráfico por encima de EIR/EBS → **rojo**, descartado directamente.
- **El cálculo típico ("cuánto tarda en llenarse el cubo") es sobre el envío de un fichero por un enlace de tasa `Rbin` mayor que el CIR contratado:**
  - Tasa de llenado del cubo verde = `Rbin − CIR` → tiempo de llenado verde = `CBS / (Rbin − CIR)`. Hasta ese instante se transmite a `Rbin` y se agota el CBS.
  - A partir de ahí se transmite a `CIR + EIR`, y el cubo amarillo se llena a tasa `Rbin − CIR − EIR` → tiempo de llenado amarillo = `EBS / (Rbin − CIR − EIR)`.
  - A partir de la suma de ambos tiempos (verde + amarillo) empieza el **desbordamiento (rojo)**: el resto del fichero, si lo hay, se transmite a `CIR + EIR` pero se descarta lo que sobra, hasta agotar el fichero.
  - Con esos tiempos se calcula el tráfico cursado en verde (`T_verde×CIR + CBS`), en ámbar (`T_amarillo×EIR + EBS`) y el tráfico perdido (el resto del fichero).
- Practica exactamente el ejemplo resuelto de `ARA-OCR.pdf` pág. 163 (fichero de 400·10⁶ octetos, enlace 200 Mb/s, CIR 100 Mb/s, EIR 60 Mb/s, **CBS 640 Mb, EBS 80 Mb** — ojo, unidades corregidas el 25/9: eran Mb, no kb, y el fichero es 10⁶ no 10⁵) hasta que te salgan los números de memoria del método, no solo del resultado.

**Preguntas cortas típicas (2-3 h):**
- **OAM Ethernet**: 802.3ah (link, punto a punto, lento subtipo 3) vs Y.1731/802.1ag (servicio, extremo a extremo, CFM). → `ex201606` P3, `ex201912` P1.
- **PON**: EPON (IEEE 802.3ah) vs GPON (ITU-T G.984), diferencias capa MAC/física. → `ex201906` P4, `ex201802` P1, `ex201812` P2.
- **MPLS**: conservación de etiquetas, apilado, LDP. → `ex201802` P2.
- **Registro 802.3ah** (diagrama de paso de mensajes). → `ex201706` P1, `ex201812` P3.
- **Funciones universales de encaminamiento** y familias (vector distancia vs estado de enlace). → `ex201706` P2.
- Lectura rápida: LLDP, VXLAN (UDP 4789, VNI 24 bits), triple oferta.

**Repaso (1 h):** repasa los ejercicios de BGP/IPv6/VPN de las semanas 1-3 que más te costaron.

---

## Semana 5 (15-21 sep) — Primer simulacro completo

- Haz **`ex201806` completo, cronometrado (2,5 h, sin apuntes)** un día que tengas hueco tranquilo.
- Corrige con calma y apunta qué falló (¿tiempo, teoría, o el planteamiento del problema?).
- Otro día de la semana: **`ex201812` completo**, mismas condiciones.
- Cierra la semana repasando solo los fallos de ambos exámenes.

---

## Semana 6 (22-28 sep) — Segundo simulacro + puntos flojos

- **`ex201906` completo cronometrado.**
- **`ex201501` completo cronometrado.**
- Dedica 1-2 sesiones a lo que siga fallando (vuelve a la teoría del bloque correspondiente en `Teoria_IPv6.md` o las secciones de BGP/VPN de arriba).
- Si te sobra tiempo, echa un ojo a `ex201312` y `ex201406` (los dos exámenes más antiguos, sin mapear en este plan) para variar el tipo de enunciados.

---

## Semana final (29 sep - 1 oct) — El simulacro que importa + descanso

- **Martes 29 o miércoles 30 sep: `exaara2526-1c` completo, cronometrado, condiciones de examen real.** Es el examen de la 1ª convocatoria de tu propio curso 2025-26 — el más representativo del nivel y estilo que te vas a encontrar. Presta especial atención a **P1** (la pregunta de las políticas cliente-proveedor/peering, ya la tienes trabajada en la Semana 1), **P3** (SLAAC) y **P4** (VPN), que son justo los que se han ido guardando en las semanas anteriores.
- **Miércoles 30 sep / jueves 1 oct:** repaso ligero — solo relee tus chuletas (atributos BGP, pasos de SLAAC, tabla CE/PE/AC/PWE3, diferencias OAM/PON) y los fallos del simulacro de `exaara2526-1c`. Nada de material nuevo.
- Duerme bien la noche del 1 de octubre.

---

## Viernes 2 de octubre — Examen

- Confirma horario y aula en la plataforma del centro (no está en la carpeta, así que verifícalo tú).
- Por la mañana: repaso tranquilo de las chuletas, nada de estudiar contenido nuevo.
- En el examen: empieza por el problema que mejor domines. Sé conciso (si el enunciado avisa de que no puntúa lo que exceda el espacio, respétalo). En los de montar red, dibuja el esquema y justifica brevemente cada elemento.

---

### Resumen de prioridad (si al final vas más justo de tiempo de lo previsto)
1. **VPN** (más puntos) → 2. **BGP** (más recurrente) → 3. **IPv6** (pocos tipos de problema, fácil de dominar) → 4. **Teoría corta** (OAM, PON, MPLS...).
