# Guía de enfoque — Podcast NotebookLM: Teoría corta (ARA)

Este documento es la guía de énfasis para generar el podcast a partir de `Teoria_corta_examenes_recientes.md` (súbelo como fuente principal, junto a `ARA-OCR.pdf` para que pueda ampliar cualquier detalle si hace falta). Creado el 30/9/2026, a 2 días del examen (viernes 2 de octubre).

**Contexto para el podcast:** estudiante de 4º de Ingeniería de Telecomunicaciones, examen de ARA el viernes. Ya tiene VPN, BGP de problemas y las partes grandes de IPv6 muy trabajadas — lo que pide ahora es un repaso de las **14 preguntas de teoría corta** que han aparecido en exámenes recientes y siguen vigentes en el temario actual, explicadas de forma que se queden grabadas escuchando en el coche, **no leyendo**.

**Instrucción de estilo, la más importante de este podcast**: es explicativo y **repetitivo a propósito**. Para cada uno de los 14 temas: explicadlo una vez con calma, luego **repetid el punto clave con otras palabras o un ejemplo corto**, y al terminar cada bloque grande (MPLS, BGP, Encaminamiento, OAM, PON, VPN) haced un resumen relámpago de los puntos de ese bloque antes de pasar al siguiente. No hace falta ir rápido — mejor que vaya despacio y quede fijado, que no que vaya rápido y se pierda.

## Orden y bloques a seguir (el mismo que trae la fuente)

1. **MPLS** (3 preguntas): protección local vs. restauración extremo a extremo, detección/prevención de bucles, conservación de etiquetas (liberal vs. conservadora).
2. **BGP** (5 preguntas): política del "valle libre", incidente de Pakistán 2008, necesidad de propagar eBGP↔iBGP, confederaciones/reflectores como misma solución, las técnicas de escalabilidad.
3. **Encaminamiento** (1 pregunta): funciones universales + las 2 familias (vector de distancia vs. estado de enlace).
4. **OAM Ethernet** (2 preguntas): LLDP vs. Y.1731/802.1ag, los 3 protocolos de gestión.
5. **PON** (2 preguntas): diferencias EPON/GPON en capa MAC, procedimiento de registro 802.3ah.
6. **VPN** (1 pregunta): la "trampa" de que el PE de L3VPN-CE y el de VPWS son arquitectónicamente idénticos.

## Qué remarcar especialmente en cada bloque

- **MPLS**: insistir en que protección local = rápida pero cara en recursos (LSP de reserva preestablecido), restauración extremo a extremo = lenta pero más simple. Repetir el ejemplo del LSP A-C-E-F con sus desvíos, es el más visual. En conservación de etiquetas, remarcar el truco mnemotécnico: liberal = guarda todo (gasta memoria, rápido de adaptar), conservadora = guarda solo lo del mejor camino actual (ahorra memoria, lento de adaptar).
- **BGP**: el incidente de Pakistán es el más "contado como historia" — dejadle tiempo, funciona bien en audio narrado como anécdota. Remarcar el matiz de la política del valle libre: nunca se aplica entre cliente-proveedor, solo entre peers o entre proveedores. En escalabilidad, decir explícitamente que el libro solo nombra 5 técnicas aunque el examen pida "6", y que el candidato a sexta (ECMP) no está confirmado al 100% — así no se lleva una sorpresa si ve una respuesta distinta en otro sitio.
- **OAM y PON**: son los temas que menos ha tocado estos días, dadles un poco más de tiempo relativo que a MPLS/BGP (que ya domina bien). Para LLDP vs Y.1731, el contraste clave a repetir: LLDP = un solo salto, sin diálogo, inventario; Y.1731/802.1ag = servicio completo, con niveles jerárquicos, cruza varios saltos.
- **VPN**: remarcar que es una pregunta "trampa" — la respuesta correcta es que el PE **no cambia nada**, la diferencia está en el CE. Es un punto que sorprende, así que merece una frase aparte del tipo "cuidado, aquí la respuesta esperada es que casi no hay diferencia".

## Cierre del episodio

Terminad con un repaso ultra-rápido de los 14 títulos, uno detrás de otro sin desarrollar (solo para refrescar la lista completa antes de despedir el episodio), y recordad la nota final del documento: **triple oferta, bucle de abonado y UMTS ya no están en el temario actual — si oye algo de eso en un examen viejo, que lo ignore.**

## Duración sugerida

20-25 minutos — hay 14 temas, así que no hace falta alargarlo más; mejor ritmo pausado y repetitivo que meter prisa.
