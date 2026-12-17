# Guía de enfoque: podcast NotebookLM, el ejercicio tipo de IPv6 (ARA)

**Fuentes:** `Guia_ejercicio_IPv6.md` (contenido principal) y, opcional, `IPv6_teoria_completa_fuente.md`.

**Contexto:** el mismo estudiante. Este episodio no es de teoría: es **cómo resolver el diagrama de mensajes de IPv6** que cae en todos los exámenes (el profesor dijo en clase que "cae seguro"). Lo escuchará en el coche.

**Estilo:** como un profesor resolviendo el ejercicio en la pizarra. Leer el enunciado, decidir, y después **trama a trama**: qué pasa, por qué, y cada campo (MAC origen, MAC destino, IP origen, IP destino, protocolo, contenido). Decid las direcciones despacio y en notación compacta. Repetid las trampas.

## Orden

1. **Qué piden** y los tres fallos de octubre: trama sin IP destino, IP origen cambiada al cruzar el router, ceros a la izquierda.
2. **Leer el enunciado**: quién arranca, si hay router o switch, qué direcciones piden y en qué termina. Explicar qué cambia en cada caso.
3. **Calcular las direcciones** del ejercicio de clase: EUI-64, link-local, ULA `fc42:7123:abf1::/48` (con los 40 bits aleatorios), las dos interfaces del router, nodo solicitado y MAC `33:33`.
4. **El ejercicio de clase, trama a trama** (las 8 tramas): DAD de la link-local, RS, RA, DAD de la ULA, UDP de A al router, NS del router, NA de B, UDP del router a B. En cada una, el porqué. Insistid en la última: **misma IP, MAC nuevas**.
5. **Las variantes**: router inicialmente apagado (General Query, Reports, RA, DAD), solo un switch (solo link-local), flujo multicast con MLD y equipo que se apaga de repente.
6. **La lista de comprobación** final, leída despacio.

## Duración

20-25 minutos.
