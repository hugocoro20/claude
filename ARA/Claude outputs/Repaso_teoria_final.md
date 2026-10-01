---
title: "ARA - Repaso final de teoría (lo que ha caído últimamente)"
subtitle: "Examen 2 de octubre de 2026 - páginas = numeración impresa del libro ARA-OCR"
geometry: margin=1.8cm
fontsize: 10pt
---

Preguntas de 2025-2c, 2025-26 1c lo que cayó en junio según tu compañero (y lo que él cree que puede volver a caer), más las que más se repiten en exámenes anteriores. **Página = número impreso al pie del libro** (en el PDF es +3).

# 1. MPLS: protección local frente a restauración extremo a extremo (pág. 116-118)

> *Explique el funcionamiento de la protección local y de la restauración extremo a extremo en MPLS, indicando su aplicación y comparando ventajas e inconvenientes.* (2025-2c)

**Protección local ("fast reroute")**

- LSP de reserva **preestablecido** que **"puentea" el fallo**. Objetivo: recuperar en **decenas de ms** (el encaminamiento IP tarda **varios segundos**).
- Dos variantes: **detour LSP** (protección 1 a 1, un desvío propio por cada LSP protegido) y **bypass LSP** (varios LSP protegidos **comparten** un LSP de reserva).
- El LSR que detecta el fallo sustituye la etiqueta por la del desvío y **avisa al origen con PATHERR**.
- Contras: **consume recursos** (reserva por adelantado) y la ruta puede **no ser óptima**.

**Restauración extremo a extremo**

- Ante el aviso, el **LSR origen** pasa el troncal a **otro LSP**, **preestablecido o creado sobre la marcha** según el atributo de **resistencia** del troncal.
- Más **lenta**, pero puede usar la **ruta óptima** para la nueva topología.

**Se combinan:** primero actúa la protección local (salva el tráfico en ms) y luego el origen, avisado por PATHERR, restaura extremo a extremo por la ruta óptima. **Aplicación:** la protección local es para el tráfico crítico o de tiempo real (voz, vídeo).

# 2. MPLS: detección y prevención de bucles (pág. 111-112)

> *Explique mecanismos de detección y prevención de bucles en MPLS.* (2025-2c)

Los bucles aparecen en los **transitorios** (de N3 y de MPLS).

| | **Detección** | **Prevención** |
|---|---|---|
| ¿Obligatoria? | **Obligatoria** | **Opcional** |
| Plano | **Datos** | **Control** |
| Cómo | **TTL**. Ingreso: TTL etiqueta <- TTL IP. Intermedios: TTL - 1. Egreso: TTL IP <- TTL etiqueta. *"Los saltos MPLS cuentan como saltos IP"* | Se incorpora la **secuencia de LSR** a los mensajes de establecimiento del LSP. *"Un LSR solo permite progresar LSP que no impliquen bucle"* (como el AS_PATH) |
| Distribución | Independiente u ordenada | **Ordenada** |
| Pega | Etiquetas no genéricas (N2, p. ej. ATM) pueden no tener TTL: **segmentos "No-TTL"** | Más lento establecer el LSP |

# 3. BGP: política de valle libre (pág. 55)

> *Es política universal que los clientes no propaguen prefijos distintos del propio. Existe otra política frecuente de los operadores. Explíquela e indique en qué casos no se aplica y por qué.* (2025-26 1c)

- **Política 1 (siempre):** *ningún cliente anuncia destinos que no son el suyo*, para no ser **tránsito gratuito** entre sus proveedores.
- **Política 2 (frecuente):** *un operador no anuncia a quien no es su cliente* (iguales y proveedores) lo aprendido de otros operadores; solo **lo suyo y lo de sus clientes**. Motivo: no transportar gratis tráfico entre operadores que no le pagan.
- **No se aplica** (depende de la relación y del acuerdo):
    - **Hacia un cliente:** se le anuncia **todo** (paga por ello). Solo en sentido proveedor -> cliente.
    - **Respaldo mutuo** (*"no rechazarán ninguna ruta"*, ex201806), **AS hermanos** (misma organización), **tránsito pagado**.
- Idea: **las políticas siguen al dinero**.

| Le anuncio a... | Lo mío | Lo de mis clientes | Lo aprendido de otros operadores |
|---|---|---|---|
| Mi cliente | Sí | Sí | **Sí (todo)** |
| Mi proveedor | Sí | Sí | No |
| Un igual (peer) | Sí | Sí | No |

# 4. BGP: incidente de Pakistán 2008 (pág. 56)

> *Explique los aspectos técnicos de BGP en el incidente de Pakistán de 2008. ¿Cómo hubiera conseguido el objetivo sin sus consecuencias?* (2025-26 1c)

- YouTube (AS36561) anunciaba **208.65.152.0/22**. El gobierno ordena bloquearlo.
- Pakistan Telecom (AS17557) anuncia **208.65.153.0/24**, **más específico**, hacia un **agujero negro**.
- Se filtra a su proveedor **PCCW (AS3491)**, que lo propaga a todo el mundo. Por **prefijo más largo**, todo el tráfico mundial a YouTube va a Pakistán y se descarta: **2 horas** caído.
- Faltas: Pakistan Telecom (cliente) anunció un prefijo **que no era suyo** (rompe la política 1) y **PCCW no filtró** a su cliente.
- **Solución:** **fuera de BGP**, ACL o ruta estática a null **en cada operador de Pakistán**, sin redistribuirla. **Con BGP**, anunciarlo solo dentro del AS con **filtro de exportación** al proveedor o comunidad **NO_EXPORT**. Y el proveedor, filtrando los prefijos de sus clientes.

# 5. Cliente IPv4 con 2 ISP sin AS o sin direcciones propias (pág. 40; IPv6 pág. 73)

> *Explique qué pasaría si un cliente IPv4 conectado a dos ISP no constituyera un AS o no tuviera direcciones propias. Ponga un ejemplo.* (2025-2c)

- **Sin direcciones propias** (usa 100.0.5.0/24 de ISP1, cuyo agregado es 100.0.0.0/16): ISP1 anuncia el /16 y ISP2 anuncia el /24. Por **prefijo más largo**, **todo el tráfico entrante va por ISP2**. Solo sirve como respaldo (si cae ISP2 entra por el /16), sin reparto de carga. Además, lo que sale por ISP2 con origen de ISP1 puede **filtrarse** (anti-spoofing).
- **Sin AS:** no habla BGP; los ISP anuncian su prefijo con **estáticas**. Si cae el enlace con ISP1, **ISP1 sigue anunciándolo**: **agujero negro**. Además, el prefijo aparece originado por dos AS distintos.
- Conclusión del libro: BGP *"no siempre es necesario, solo para operadores o si se precisa conexión a más de un proveedor"*. Multihoming IPv4 = **AS propio + direcciones propias + BGP**. **En IPv6 no** (pág. 73): una dirección de cada ISP en cada interfaz.

# 6. MEF: perfil de ancho de banda (pág. 162-163)

- **CIR**: tasa **comprometida (garantizada)**. **CBS**: ráfaga que sigue siendo verde. **EIR**: tasa en **exceso**, sin garantía. **EBS**: ráfaga en exceso tolerada. **CM**: *Color Mode*, si el usuario ya trae marcado el DEI.
- Colores: por debajo de CIR/CBS **verde** (cursado); entre medias **amarillo, DEI = 1** (cursado si hay hueco, primero en descartarse; si se pierde, solo lo recupera TCP); por encima de EIR/EBS **rojo** (descartado).
- Método: T_total = F/R_bin; T_verde = CBS/(R_bin - CIR); tasa amarillo = R_bin - CIR - EIR; T_amarillo = EBS/(tasa amarillo). Si T_verde + T_amarillo < T_total, se **trunca**.

# 7. Matriz 802.1D / Q / ad / ah (pág. 7-8, 129, 144)

**Tres ideas:** lo que el puente no entiende va como **carga útil**; cada norma tiene su Ethertype (C-TAG `0x8100`, S-TAG y B-TAG `0x88A8`, I-TAG `0x88E7`); **ad apila, ah encapsula**.

| Trama \\ Puente | **802.1D** | **802.1Q** | **802.1ad** | **802.1ah** |
|---|---|---|---|---|
| **802.3** | Conmuta por MAC | VLAN del puerto (PVID) y conmuta | **Borde: pone S-TAG** del puerto y conmuta | Encapsula |
| **802.1Q** | Conmuta, etiqueta como carga | Conmuta por C-VID | **Borde: apila S-TAG sobre C-TAG** | Encapsula |
| **802.1ad** | Conmuta, etiquetas como carga | No entiende 0x88A8: sin etiquetar, PVID o descarte | Conmuta por S-VID | Encapsula |
| **802.1ah** | Conmuta por B-MAC (puede descartar por tamaño) | Igual que con 802.1ad | **Confunde B-TAG con S-TAG** y conmuta por ella | Conmuta por B-MAC + B-VID; I-TAG solo en la frontera |

- **802.1ah (MAC-in-MAC):** *"las tramas del cliente van ENTERAS sobre tramas de la operadora, y se añaden etiquetas adicionales"*: | B-DA | B-SA | B-TAG (B-VID) | I-TAG (I-SID, 24 bits) | trama del cliente entera | FCS nuevo |. La I-TAG va siempre; la B-TAG es opcional si hay una sola B-VLAN. Añade unos 22 octetos. El dorsal solo aprende B-MAC.

# 8. Trama CE -> PE: delimitadora y transporte bruto o etiquetado (pág. 136)

- **Delimitadora:** la pone el **CE** para que el PE distinga **abonados o servicios** que comparten PE (S-VID 802.1ad si el abonado tiene VLAN propias, o VID 802.1Q). **Irrelevante para el abonado; identifica el AC para el operador.** (La VID 10/20 del ejercicio E1/E2.)
- **No delimitadora:** VLAN **del cliente**, sin significado para el operador. El CE está en un **puerto exclusivo** (el AC es el puerto) o el AC es otra tecnología.
- **Etiquetado (tagged):** por el PWE3 viaja una etiqueta **con significado para el proveedor**, con el **mismo valor en ambos extremos**. **Bruto (raw):** no viaja etiqueta, o la que viaja no significa nada para el proveedor.

| Qué hace el PE | **Delimitadora** | **No delimitadora** |
|---|---|---|
| **Bruto** | **Eliminar** | **No hacer nada** |
| **Etiquetado** | **Insertar o nada** | **Insertar otra** |

Trama en el PWE3: | Cab. L2 | Túnel | PW label | CW | DA | SA | [etiqueta] | Ethertype | datos |

# 9. PE de L3VPN basada en CE frente a PE de VPWS (pág. 137, 141)

> *Explique en qué se diferencian un PE de L3VPN basada en CE y un PE de VPWS.* (ex201706)

- **Son iguales:** los dos unen **AC <-> PWE3** sin mirar MAC ni IP del cliente, sin VRF ni VSI. L3VPN basada en CE: *"ni PEs ni P saben nada de las VPN; el CE es un encaminador que se conecta con otros CE con una concatenación AC-PWE3-AC"*.
- **Diferencia: el CE.** En L3VPN basada en CE tiene que ser **router**; en VPWS, **router o puente**.
- Contraste: en **L3VPN basada en PE** el PE sí cambia: **VRF por cliente**, enruta por IP y habla **MP-iBGP**.

# 10. Funciones del encaminamiento y familias (pág. 21-23)

- **3 funciones universales:** descubrimiento de **vecindades**; **recogida y distribución** de información de encaminamiento; **cálculo de tablas**.
- **Vector de distancias** (RIP): comunicas **tu tabla** de distancias **solo a tus vecinos**; visión **local**.
- **Estado de enlace** (OSPF, IS-IS): comunicas el **estado y coste de tus enlaces a todos** los nodos; visión **global** (Dijkstra).
- **BGP = vector de caminos:** como vector de distancias (solo vecinos, sus mejores rutas), pero con el **camino completo de AS (AS_PATH)**, lo que da **detección de bucles** y **políticas**.

# 11. MPLS: asignación, distribución y conservación de etiquetas (pág. 101, 102, 110)

- **Asignación** (en sentido inverso al flujo): **por el nodo siguiente** (la anuncia sin que se la pidan) o **por el nodo siguiente bajo demanda** (el anterior la pide para una FEC). Pueden coexistir en la red, **no entre vecinos**.
- **Distribución:** **independiente** (cualquier LSR que reconoce una FEC asigna y distribuye; *"como en encaminamiento IP"*; rápida) frente a **ordenada** (empieza el **último nodo** y los demás asignan solo cuando ya tienen la de su siguiente salto; *"equivale al establecimiento de una conexión"*; más lenta, LSP completo; necesaria para la **prevención de bucles**).
- **Conservación:** **liberal** (guarda las etiquetas de todos los vecinos aunque no sean su siguiente salto: adaptación rápida a cambios, más memoria) frente a **conservadora** (solo las del siguiente salto: menos memoria, más lenta ante cambios). *"Consumo de memoria frente a adaptación a cambios."*

# 12. LDP: los 4 mecanismos (pág. 102)

1. **Descubrimiento de vecinos:** HOLA por **UDP** (multicast para vecinos directos, unicast para remotos).
2. **Establecimiento de sesión:** **TCP**; la inicia el de **dirección (loopback) más alta**; se negocia independiente u ordenada, periodicidad, etc.
3. **Distribución de etiquetas:** asignaciones FEC -> etiqueta por la sesión TCP.
4. **Notificaciones:** errores y eventos.

Regla para recordarlo: "me descubro, me conecto, reparto, aviso".

# 13. eBGP -> eBGP e iBGP -> iBGP (pág. 43, 53)

- **eBGP -> eBGP:** solo si el AS **da tránsito**, es decir, está entre 2 o más AS y se ofrece como tránsito (operador hacia sus clientes, o por acuerdo).
- **iBGP -> iBGP: no.** Dentro del AS el **AS_PATH no cambia**, así que no se detectarían bucles. Consecuencia: **malla completa iBGP, n(n-1)/2 sesiones, no escala**. Soluciones: **reflectores de rutas** (sí reflejan iBGP; ORIGINATOR_ID y CLUSTER_LIST) y **confederaciones**.
- Por iBGP se envían todos los atributos y **no se modifica el NEXT_HOP** (sigue siendo el vecino eBGP).

# 14. BGP: técnicas de escalabilidad (pág. 58-61)

1. **Refresco de rutas:** al cambiar una política, las rutas descartadas antes no se guardaban y había que **reiniciar BGP** (costoso, disruptivo y lento). Solución: mensaje **ROUTE-REFRESH**, que pide al vecino que reenvíe todas sus rutas **sin reiniciar**.
2. **Grupos de vecinos:** los vecinos iBGP reciben copias idénticas del mismo UPDATE. Se agrupan los de **igual política de salida** y se genera **un solo UPDATE**.
3. **Mitigación de oscilaciones:** cada cambio **penaliza** la ruta; la penalización **decae exponencialmente**; por encima de un **umbral** no se propaga, y cuando baja se reanuncia. Para anuncios de vecinos externos.
4. **Reflectores de rutas:** el RR anuncia la mejor ruta de un **cliente a todos**, y la de un **no cliente solo a sus clientes**. Los RR sí están mallados.
5. **Confederaciones:** el AS se divide en **sub-AS**; entre ellos, eBGP (pero se preservan NEXT_HOP, LOCAL_PREF y MED); desde fuera, un solo AS. Más compleja: *"suelen preferirse los reflectores"*.

Para recordarlas: **R-G-M-R-C**.
