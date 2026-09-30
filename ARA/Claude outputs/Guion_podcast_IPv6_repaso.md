# Guía de enfoque — Podcast NotebookLM: Repaso general de IPv6 (ARA)

Este documento es la guía de énfasis. La fuente de contenido real es `IPv6_fuente_NotebookLM.md` (ya actualizada hoy con las correcciones de la sesión de repaso) — súbela junto a `ARA-OCR.pdf` por si hace falta ampliar algo. Creado el 30/9/2026, a 2 días del examen.

**Contexto:** estudiante de 4º de Ingeniería de Telecomunicaciones, examen de ARA el viernes 2 de octubre. Hoy ha repasado a fondo, con ejercicios reales, el proceso completo de SLAAC (su propio examen de enero, `exaara2526-1c` P3) y un ejercicio de MLD/multicast (`2025-2c` P3) — este podcast es el **repaso general de toda la teoría de IPv6**, no un ejercicio concreto (para eso hay otro podcast aparte).

**Instrucción de estilo — la más importante**: es un podcast **explicativo y repetitivo a propósito**, para escuchar en el coche. Para cada bloque de teoría: explicadlo una vez con calma, y luego **repetid el punto clave con otras palabras o un mini-ejemplo**, antes de avanzar al siguiente bloque. Ritmo pausado, no hay prisa — mejor que se quede fijado a que se pierda por ir rápido.

## Bloques a cubrir, en este orden (siguiendo la Parte 1 de la fuente)

1. **Estructura de una dirección IPv6**: 128 bits, compresión (quitar ceros, `::` una sola vez), el patrón 64+64 (prefijo de red + identificador de interfaz).
2. **Jerarquía de asignación**: IANA → RIR → operador → cliente, y la regla fija de que toda subred final es `/64`. Repetir especialmente la regla del multihoming sin BGP (dos prefijos simultáneos en toda la LAN, no solo en el router).
3. **Tipos de dirección unicast**: global agregable, local única (ULA), site-local (obsoleta), link-local — con sus prefijos y hasta dónde se enruta cada una. Remarcar que la link-local es obligatoria siempre, automática, no depende de que haya router.
4. **Multicast**: estructura `FF00::/8`, ámbitos, las direcciones reservadas (`FF02::1`, `FF02::2`), la regla de la MAC (`33:33` + últimos 32 bits — y el dato de que NO es biunívoca, puede haber colisiones entre grupos distintos). **La multicast de nodo solicitado** merece tiempo aparte: para qué sirve (DAD y resolución de direcciones), cómo se calcula (últimos 24 bits + prefijo fijo), y por qué es más eficiente que broadcast.
5. **EUI-64 modificado**: los 3 pasos (partir en dos mitades, insertar FF:FE, complementar el bit U/L) — dadlo con un ejemplo numérico completo, despacio, y repetidlo una vez.
6. **ND (Neighbor Discovery)**: RS/RA, NS/NA, Redirect — y la regla general de que todo esto usa siempre direcciones link-local (nunca la global), con el matiz de que el RS concretamente se manda desde `::` según la diapositiva del profesor (raro, pero confirmado — explicarlo y su posible justificación).
7. **SLAAC completo**: los 7 pasos, en orden, remarcando qué DAD corresponde a qué dirección y por qué el identificador de interfaz (y por tanto la multicast de nodo solicitado) es el mismo en todas las direcciones de un equipo.
8. **MLD**: Query (general vs. address specific), Report, Done — y la regla clave de que si el grupo ya está activo en tu segmento, unirte no manda Report; y si nunca mandaste Report, tampoco mandas Done al irte.
9. **Elección de direcciones (RFC 6724)**: mencionar que existe, sin profundizar (peso bajo en examen).
10. **Por qué IPv6 no fragmenta en los routers**: Path MTU Discovery, ICMPv6 "Packet Too Big", MTU mínima 1280.

## Cierre del episodio

Terminad con un resumen relámpago de los 3 detalles que más ha costado fijar hoy en la sesión de repaso: que el RS se manda con IP origen `::` (no la link-local ya validada), que la MAC y la multicast de nodo solicitado son las mismas en el DAD de la link-local y en el DAD de la dirección global/ULA (dependen solo del identificador de interfaz), y que la respuesta a "¿hace falta un envío a FF:FF:FF:FF:FF:FF?" es siempre NO en IPv6 — todo usa multicast dirigida.

## Duración sugerida
20-25 minutos.
