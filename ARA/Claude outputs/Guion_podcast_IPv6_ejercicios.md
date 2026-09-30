# Guía de enfoque — Podcast NotebookLM: Los 3 tipos de ejercicio de IPv6 (ARA)

Guía de énfasis. Fuentes de contenido: `IPv6_fuente_NotebookLM.md` (Parte 2 — tipos de ejercicio) y `ARA-OCR.pdf`. Creado el 30/9/2026.

**Contexto:** mismo estudiante, mismo examen del viernes. Este podcast es distinto del de "repaso general" — aquí el objetivo es reconocer, en el momento de leer el enunciado, **qué tipo de ejercicio de diagrama de paso de mensajes es**, y saber automáticamente el patrón de resolución de cada uno. Hoy se han resuelto en detalle dos ejercicios reales completos: el SLAAC de `exaara2526-1c` P3 (su propio examen, enero 2026) y el MLD de `2025-2c` P3 — úsalos como ejemplos concretos al explicar cada tipo.

**Instrucción de estilo**: explicativo, con los ejemplos concretos de hoy como hilo conductor — no hace falta tanta repetición como en el podcast de teoría, aquí lo importante es que **cada tipo quede asociado a una "señal" reconocible en el enunciado** que permita identificarlo rápido el día del examen.

## Los 3 (o 4) tipos, y su "señal" de reconocimiento

1. **Resolución de direcciones sin ARP (Neighbor Discovery simple)**: la señal es un enunciado que dice algo como "un equipo ya tiene su dirección y necesita mandarle un paquete a otra IP dada" — sin mencionar arranque ni SLAAC. Patrón: NS a la multicast de nodo solicitado del destino (con la propia MAC como opción), NA de vuelta en unicast directo. Siempre termina con la pregunta trampa de si hace falta broadcast (nunca). Ejemplo real: `ex201412` P2.

2. **SLAAC completo**: la señal es que el enunciado dice explícitamente que un equipo **está apagado** o **se enciende**, y hay que representar el tráfico **desde que arranca**. Patrón de 7 pasos: link-local + DAD → RS (ojo, desde `::`) → RA (con el prefijo, sea global o localmente único) → dirección definitiva + segundo DAD → primer dato real. Ejemplo real resuelto hoy: `exaara2526-1c` P3 (con ULA) — recordad el detalle de que si hay un router de por medio, son 2 tramas de datos, no 1 (se reescribe la trama Ethernet en cada salto).

3. **MLD / multicast**: la señal es que el enunciado habla de un **flujo multicast** (una dirección `FFxx::`) y de varios equipos que empiezan/dejan de recibirlo en instantes de tiempo distintos (t1, t2, t3...). Patrón: Report solo si eres el primero del grupo en tu segmento; unirse en silencio si el grupo ya está activo; Done solo si mandaste Report antes; Query específica del router tras el último Done, dirigida al propio grupo (no a todos los nodos). Ejemplo real resuelto hoy: `2025-2c` P3 (con la variante de un router de por medio que decide si reenvía el flujo a otro segmento).

4. **(Mención rápida) Asignación de direcciones / conteo**: no es un diagrama de mensajes, es un ejercicio de contar cuántas direcciones globales agregables hacen falta en una topología con varios operadores/clientes — mencionar que existe y su trampa típica (un router con N interfaces necesita N direcciones, nunca "una para el router"; un cliente multihomed necesita un prefijo por cada operador en TODA su LAN, no solo en el router de acceso).

## Qué remarcar con los ejemplos de hoy

- Del ejercicio SLAAC (`exaara2526-1c`): el cálculo completo de EUI-64 con un ejemplo numérico, la sorpresa del RS con `::`, y que la multicast de nodo solicitado es la misma en el DAD de la link-local y en el de la ULA.
- Del ejercicio MLD (`2025-2c`): la línea de tiempo con 4 eventos (dos uniones, dos salidas) y por qué solo 3 tramas de control existen en total (Report de uno, Done del mismo, Query del router) — el resto es silencio o repetición de la misma trama de datos.

## Cierre del episodio

Terminad con una tabla hablada rápida: "si el enunciado dice X, es el tipo Y" — repasando las 4 señales de reconocimiento una detrás de otra, para dejarlas grabadas como reflejo automático al leer el examen.

## Duración sugerida
15-20 minutos — este es más corto que el de repaso general, porque es más práctico/de patrones que de teoría pura.
