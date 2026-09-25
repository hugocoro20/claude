# Guía de enfoque — Podcast NotebookLM: VPN (ARA)

Este documento no es la teoría en sí (ya la tienes en `Teoria_VPN.pdf` y `ARA-OCR.pdf`) — es una guía para que NotebookLM sepa **qué priorizar** dentro de esos documentos al generar el audio. Súbelo como una fuente más, junto a los otros dos.

**Contexto para el podcast:** estudiante de 4º de Ingeniería de Telecomunicaciones, examen de Arquitecturas de Redes Avanzadas (ARA) el viernes 2 de octubre de 2026. Ya domina MPLS a fondo (etiquetas, LDP, PHP, jerarquía). Lo que le falta es la parte de VPN construida sobre MPLS. El examen reparte ~30% teoría corta + ~70% problemas, y VPN es el bloque de más peso de los tres recurrentes (junto a BGP e IPv6).

## Qué SÍ debe cubrir el episodio (por orden de prioridad)

1. **Vocabulario de arquitectura de acceso (RFC 4664): CE, PE, P, AC, PWE3, túnel.** Es la base de casi todos los problemas de VPN del examen. Explicar qué hace cada uno y por qué el PE es "el que trabaja de verdad" mientras que el P solo transporta.

2. **VPWS vs. VPLS — la comparación más preguntada.** Insistir en la diferencia clave: en VPWS el PE elige el pseudocable mirando solo por qué AC entró la trama (nunca mira la trama), relación PWE3↔AC 1 a 1, y es el propio CE (con RSTP) quien poda bucles. En VPLS el PE se comporta como un conmutador virtual (VSI) que aprende MAC y decide por la MAC destino, lo que obliga a una malla total de PWE3 entre los PE del cliente — y como esa malla tiene bucles por definición, se sustituye RSTP por **horizonte dividido** (split horizon: una trama que entra por un PWE3 nunca sale por otro PWE3). Explicar también H-VPLS como parche de escalabilidad (PW medulares + radiales, nodos MTU).

3. **L3VPN (RFC 4364) y el papel de la VRF.** Cada PE mantiene una VRF (tabla de rutas aislada) por cliente, anuncia prefijos + etiqueta por iBGP a los demás PE del mismo cliente, y la red MPLS solo transporta esa etiqueta. Mencionar que permite IPs solapadas entre clientes distintos.

4. **La "receta" para resolver un problema de examen tipo "monta la red y cuenta los elementos":** ¿el cliente entrega tramas/VLAN o paquetes IP? (L2VPN vs L3VPN). Si es L2VPN, ¿quiere enlaces punto a punto entre sedes concretas (VPWS) o una LAN compartida todos-con-todos (VPLS)? Después, contar explícitamente CE, PE, AC, PWE3 (recordar que van de 2 en 2 por ser unidireccionales), túneles y VRF/VSI según lo que pida el enunciado.

5. **Trama MAC de CE a PE (verificado que cayó en junio 2026):** la trama puede llegar bruta o etiquetada, y la etiqueta (si existe) puede ser delimitadora (la pone el operador para diferenciar abonados) o no delimitadora (VLAN propia del cliente, transparente para el operador). Según la combinación, el PE al encapsular sobre el PWE3: no hace nada, elimina la etiqueta, o inserta otra. Repasar las 4 combinaciones.

6. **Encapsulado de trama al entrar en distintos tipos de puente (verificado que cayó en junio 2026):** trama sin etiquetar entrando en un puente 802.1Q (acepta con PVID o rechaza); trama etiquetada 802.1Q entrando en un puente 802.1ad/QinQ (añade S-TAG encima, apilado); trama etiquetada entrando en un puente 802.1ah/PBB (encapsula la trama entera, MAC-in-MAC, con B-TAG + I-TAG/I-SID). Remarcar la regla mnemotécnica: más VLAN encima = apilado; trama entera envuelta = encapsulado MAC-in-MAC.

7. **802.1ad (QinQ) vs. 802.1ah (PBB) — por qué existe el segundo.** Limitación de 802.1ad: solo 4094 clientes (S-VID de 12 bits) y el núcleo del operador aprende las MAC de los clientes (no escala). 802.1ah lo resuelve separando espacios de MAC (el núcleo solo aprende MAC de puentes frontera) y amplía a 16 millones de clientes (I-SID de 24 bits).

## Qué NO hace falta cubrir (ya lo domina, no perder tiempo del episodio)

- Explicación básica de qué es MPLS, push/swap/pop, LDP, penultimate hop popping, apilado de etiquetas genérico, RSVP-TE, fast reroute, GMPLS. Todo esto ya lo tiene trabajado a fondo.
- Los "cuatro servicios de RFC 4026" como lista teórica aislada — mejor ir directo a VPWS/VPLS/L3VPN con ejemplos.

## Puntos que su compañero confirmó que cayeron en la convocatoria de junio 2026 (dar énfasis especial)

- Ejercicio de VPN con 4 sedes (2 clientes × 2 sedes por ciudad), tecnología ya decidida (VPWS dada, no había que elegirla) — pedía dibujar topología, justificar conexiones y asignar IPs.
- Pregunta de trama MAC CE→PE con su etiquetado (ver punto 5 arriba).
- Pregunta de encapsulado 802.1Q/802.1ad/802.1ah al entrar en distintos puentes (ver punto 6 arriba).

## Estructura sugerida para el episodio

1. Arranque: por qué existe VPN sobre MPLS (motivación de operador, no repetir la parte de MPLS puro).
2. Vocabulario CE/PE/P/AC/PWE3/túnel con un ejemplo mental sencillo (una empresa con dos sedes).
3. VPWS a fondo, con un ejemplo de 3 sedes.
4. VPLS a fondo, insistiendo en el horizonte dividido y por qué sustituye a RSTP.
5. L3VPN y VRF, comparando brevemente con L2VPN.
6. La receta de decisión para un problema de examen.
7. Los dos temas de teoría corta confirmados por el compañero (trama CE-PE, encapsulado de puentes).
8. Cierre: resumen de 30 segundos tipo "si solo recuerdas tres cosas de este episodio..."
