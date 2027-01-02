# Contexto para continuar la preparación de ARA (léelo primero)

Este archivo resume todo lo necesario para que otro asistente siga ayudando a Hugo a preparar el examen sin repetir trabajo. Rama: `claude/sharp-ride-otmunt`. Actualizado el 26/12/2026.

## Quién y qué

- **Hugo**, 4º de Ingeniería de Telecomunicación (Universidad de Sevilla). Asignatura: **Arquitectura de Redes Avanzadas (ARA)**.
- Suspendió en octubre de 2026 con un **3,5** (necesitaba un 4). **Siguiente examen: 8 de enero de 2027.**
- Material base: el libro **`ARA/ARA-OCR.pdf`** (diapositivas del profesor). **Las páginas que se citan son las impresas al pie del libro; en el PDF son esas +3** (pág. 141 del libro = pág. 144 del PDF).

## Cómo le gusta trabajar

- En **español**, respuestas concisas y claras.
- **Explicar como un profesor**, un concepto cada vez, con el porqué y un ejemplo; después **una pregunta corta** para comprobar que lo ha entendido. No volcar listas sin explicar.
- En las tramas, escribir **"MAC destino" y "MAC origen"**, nunca DA/SA: se lía con las siglas.
- Prefiere **hacer ejercicios y que se los corrijan** trama a trama, sin darle la solución antes. Cuando dice "dámelo", se le da directamente.
- **Verificar todo con el libro** (citar página) y, si hay duda, con las RFC.
- Le sirven los **podcasts de NotebookLM** para el coche: se le dan una guía `.md` y un prompt para pegar en "Personalizar".

## Documentos clave (en `ARA/Claude outputs/`)

| Archivo | Qué es |
|---|---|
| **`Enero2027_Criterios_y_plan.md`** | **El más importante**: fallos de la revisión de octubre, lo que el profesor dijo en clase que "cae seguro" y el plan hasta el examen |
| `Guia_ejercicio_IPv6.md` (+ `.docx`) | Guía explicada del ejercicio tipo de IPv6, con el ejercicio de clase trama a trama y sus variantes |
| `IPv6_teoria_completa_fuente.md` | Toda la teoría de IPv6 actualizada (manda sobre documentos más antiguos) |
| `Repaso_teoria_final.md` / `.pdf` | 14 preguntas de teoría (MPLS, BGP, puentes 802.1, MEF, VPN) con respuestas del libro |
| `Guion_podcast_*.md` | Guías para generar podcasts en NotebookLM |
| `Claves_examen_fuente.md`, `IPv6_fuente_NotebookLM.md` | Antiguos (septiembre). **Ojo:** dicen que el RA va en unicast; **el profesor lo dibujó a `ff02::1`**, que es lo correcto para el examen |

Otros: `ARA/Examenes/` (exámenes de 2013 a 2026 en PDF), `ARA/Apuntes_amigo_dic2026/` (fotos de los apuntes de clase de un compañero, su audio y su transcripción), `ARA/wuolah-*.pdf` (soluciones de otros alumnos).

## Estructura del último examen (octubre de 2026)

| Pregunta | Valor | Nota de Hugo |
|---|---|---|
| MEF: calcular el EBS mínimo para que un fichero no se trunque (al revés que el ejemplo del libro, pág. 163) | 2 | **2/2** |
| IPv6: equipo inicialmente apagado hasta recibir un flujo multicast, y qué pasa si se apaga de repente | 1,5 | Parcial |
| BGP: ejercicio de vectores de camino | 1,5 | 0,2 |
| VPN: L3VPN basada en PE, 3 ciudades, 2 clientes con 2 sedes por ciudad (cada sede con VLAN 100 y 200), un solo puerto libre en el PE: solución (2,5), trama y delimitación (1-1,5), direccionamiento IPv6 (1-1,5) | ~5 | Casi 0 |

No hubo teoría corta, pero el profesor deja caer preguntas de teoría en clase (ver el documento de criterios, sección 3.4).

## Fallos de la revisión (no repetir)

- **IPv6:** faltó una IP destino en una trama; puso como IP origen del flujo multicast la del router (es la del emisor: **el router cambia MAC, nunca IP**); escribió **ceros a la izquierda** (hay que usar notación compacta); si **arranca el router**, primero manda **General Query** y luego **RA**.
- **VPN:** usó CE puentes 802.1ad con S-TAG en una L3VPN. El profesor: **"si es L3VPN, el CE tiene que ser un router; la VLAN no se transporta"**. La trama la describió pero **no la dibujó** (hay que dibujarla campo a campo con valores). No hizo el **direccionamiento**.
- **BGP:** casi nada; hay que practicar vectores.

## Lo que el profesor ha dicho en clase que cae (diciembre de 2026)

1. **VPN en L2VPN** (2 empresas, 3 ciudades, 1 boca libre): eligió **VPWS**; CE **802.1ad** que pone la **etiqueta delimitadora**; "hay que explicar, el dibujo no puntúa"; donde varias cosas comparten la boca, **el AC es la etiqueta**. Regla: **L2VPN → CE puente con 802.1ad; L3VPN → CE router**.
2. **SLAAC con ULA** (el de enero de 2026, resuelto en clase): ULA `fc42:7123:abf1::/48`; orden RS (desde `::` a `ff02::2`) → RA (a **`ff02::1`**) → DAD → UDP → NS del router para la MAC de B → NA → UDP reenviado. Variantes: con **switch** (solo link-local) y con **multicast**.
3. **ULA**: "lo voy a preguntar": decir siempre que **40 bits se eligen al azar** (colisión 1/2^40).
4. **BGP**: escenario 2.3 de prácticas (13 sesiones; 8 si los clientes son IPv6).
5. **Teoría**: por qué LDP usa la loopback, por qué eBGP no, por qué TCP y no UDP, fiabilidad en RIP, ventajas de direcciones privadas con MPLS, GMPLS.

## Nuevo material de clase (16-17 dic): ver sección 3.5 del documento de criterios

- El profesor dijo **"ya os he dicho todas las preguntas del examen"**. **Confirmar la fecha** (en un audio se oye "8" y "18 de enero").
- **La VPN de octubre resuelta por el profesor** (`Apuntes_amigo_dic2026/VPN_L3VPN_resuelto_en_clase.pdf`): router de salida + CE por sede, agregador con una etiqueta por sede (= AC), VRF1/VRF2 por PE, recuento de etiquetas y túneles, **"lo voy a preguntar: el formato de trama que entra por esa boca"**, y la misma red con VPLS (VSI en malla por horizonte dividido, 1 AC por comunicación CE–PE, etiqueta delimitadora puesta por la operadora).
- **7 preguntas de teoría** que hizo en clase: descubrimiento de vecinos en MPLS y BGP, función de coste intra/interdominio (pág. 36), protocolos lentos (pág. 150), **OAM 802.3ah y comprobación de continuidad** (págs. 151-153: tramas periódicas, pérdida a los 5 s), y núcleo con ingeniería de tráfico (MPLS, PBB-TE). **La OAM no estaba en el plan inicial: hay que repasarla.**
- **Práctica 5** (`foto9_escenario_practica5.jpg`): "¿qué formato de trama va entre dos PE?" y capturar tráfico en los enlaces, "porque lo voy a preguntar".
- **EUI-64:** en clase usó MAC que empiezan por `0c` → `0e`. El bit U/L se invierte; no es siempre `00` → `02`.

## Plan y dónde lo dejamos

| Fechas | Bloque |
|---|---|
| 26-27 dic | Cerrar BGP: Dic 2018 (IPv4 e IPv6) y Jun 2019 |
| 28 dic-1 ene | **VPN** (la mitad del examen): L3VPN de octubre, L2VPN "cae seguro", trama dibujada y direccionamiento |
| 2-3 ene | Teoría de clase (LDP, OAM 802.3ah, protocolos lentos, valle libre, Pakistán) y un cálculo MEF de repaso |
| 4-7 ene | Simulacros cronometrados y repaso de fallos |

**Estado a 26/12:** IPv6 repasado con ejercicios (ver `Claude outputs/IPv6_ejercicios_resueltos.md`). BGP: libro leído y hechos con ayuda **Ene 2015** y **Jun 2014** completos; **Dic 2018** empezado (12 sesiones: 8 eBGP + 4 iBGP; faltan los vectores de los routers 3, 4 y 5 y la parte IPv6). ASN propuestos: C1=100 (80.0.0.0/16), C2=200 (90.0.0.0/16), E1=1 (81.1.0.0/16), E2=2 (82.2.0.0/16), E3=3 (83.3.0.0/16). Fallos que tuvo en BGP: añadir el propio AS en iBGP, aplicar una preferencia a todos los prefijos y no solo al afectado, poner MED/LOCAL_PREF donde nadie lo pide. **VPN sin empezar: es lo siguiente y lo que más vale.** Criterio MLD del profesor (libro pág. 86-87): el segundo que se une no hace Report ni Done.

- **26/12:** creado `Claude outputs/Repaso_IPv6_y_BGP.pdf` (teoría de IPv6 y BGP con método y test). Después toca terminar el BGP de dic 2018: vectores de los routers 3, 4 y 5, y la parte de IPv6.
- **27/12:** Dic 2018 a) hecho (vectores de 3, 4 y 5), b) direccionamiento IPv6 a medias y c) explicado (4 sesiones: 5-7, 4-6, 6-7 y 4-5; 6 con malla en C1). El profesor hizo hincapié en el **escenario 5 de prácticas** (L3VPN, `memoria.pdf`, págs. impresas 29-36): R1, R2 y R3 son PE; R4 a R7 son P; R8 a R13 son CE; 2 clientes con 3 sedes. Usarlo como ejemplo base para empezar VPN el lunes 28.
- **27/12 (noche):** creado `Claude outputs/Repaso_VPN.pdf` (teoría, tramas, los dos ejemplos de clase, direccionamiento y test). El lunes se empieza leyéndolo y haciendo el ejercicio de octubre.
- **28/12:** teoría de MPLS (asignación, distribución, conservación, LDP, bucles, multicast, protección y restauración) y de VPN.
- **29-30/12:** resueltos **con ayuda** octubre 2026, enero 2026 P4 y 2025-2c P5 (este con F2–S1–F3 por VPWS y un CE puente en S1; 7 AC, 10 PWE3, 3 túneles, 8 subredes superpuestas y 3 subyacentes con un P). Esquemas en `Claude outputs/`: `Esquema_L3VPN_octubre.pdf`, `Esquema_L3VPN_enero2026.pdf`, `Tramas_L3VPN.pdf`, `Tramas_VPN_2025_2c.pdf`. **Falta hacer uno entero sin ayuda** (enero 2026, 60 min). A vigilar: tramas del núcleo (confunde CE–PE con PE–P).
- **"Cae seguro" L2VPN:** el enunciado es del profesor, el dibujo no. No está claro si las subredes son las mismas en todas las ciudades: preguntarlo en el examen y escribir la suposición. La sección 7 de `Repaso_VPN.pdf` no es una solución fiable.
- **Reglas clave de VPN:** extender una VLAN ⇒ L2VPN **y** CE puente; en VPWS el PE no conmuta, así que el paso por una sede intermedia lo hace su CE; L2VPN transporta la trama entera y L3VPN solo el paquete.
- **02/01:** SLAAC de enero 2026 (P3) hecho: 7 de 8 tramas bien. Fallo: en el UDP de A al router puso como IP destino la del router en vez de la de B (mismo tipo de fallo que en octubre). Siguiente: multicast 2025-2c P3 y después BGP.
