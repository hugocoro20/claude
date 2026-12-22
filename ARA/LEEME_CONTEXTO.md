# Contexto para continuar la preparación de ARA (léelo primero)

Este archivo resume todo lo necesario para que otro asistente siga ayudando a Hugo a preparar el examen sin repetir trabajo. Rama: `claude/sharp-ride-otmunt`. Actualizado el 22/12/2026.

## Quién y qué

- **Hugo**, 4º de Ingeniería de Telecomunicación (Universidad de Sevilla). Asignatura: **Arquitectura de Redes Avanzadas (ARA)**.
- Suspendió en octubre de 2026 con un **3,5** (necesitaba un 4). **Siguiente examen: 8 de enero de 2027.**
- Material base: el libro **`ARA/ARA-OCR.pdf`** (diapositivas del profesor). **Las páginas que se citan son las impresas al pie del libro; en el PDF son esas +3** (pág. 141 del libro = pág. 144 del PDF).

## Cómo le gusta trabajar

- En **español**, respuestas concisas y claras.
- **Explicar como un profesor**, un concepto cada vez, con el porqué y un ejemplo; después **una pregunta corta** para comprobar que lo ha entendido. No volcar listas sin explicar.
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
| 14-20 dic | IPv6 |
| 21-27 dic | VPN (siempre con trama dibujada y direccionamiento) |
| 28 dic-3 ene | BGP + teoría de clase (incluida la **OAM 802.3ah** y los protocolos lentos) |
| 4-7 ene | Simulacros cronometrados |

**Estado a 22/12:** IPv6 repasado con ejercicios de examen corregidos trama a trama: SLAAC con ULA (1ª conv. 25-26), MLD (2ª conv. 24-25) y el de octubre 2026 (router apagado: GQ → Report → RA → DAD → flujo → apagado brusco). Todo resuelto en `Claude outputs/IPv6_ejercicios_resueltos.md`; los enunciados originales, en `Claude outputs/Ejercicios_IPv6_examenes.pdf`. **Criterio del profesor (libro pág. 86-87):** solo hace Report el primero que se une; el segundo se une en silencio y, si nunca informó, se va sin Done. Dudas que tuvo: por qué la RS sale de `::` (link-local tentativa), que el DAD sale siempre de `::`, que el router no cambia la IP origen, y la MAC de `ff3e::1` (= la de `ff02::1`). **Siguiente paso: BGP** (repaso del libro y ejercicios de examen con vectores). Pendientes opcionales de IPv6: Ene 2015 (se va primero el que hizo Report), Dic 2014 (ND sin ARP) y asignación de direcciones.
