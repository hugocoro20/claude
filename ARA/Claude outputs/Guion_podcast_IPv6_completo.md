# Guía de enfoque: podcast NotebookLM, IPv6 completo (ARA)

**Fuentes:** `IPv6_teoria_completa_fuente.md` (contenido principal) y, opcional, `ARA-OCR.pdf`.

**Contexto:** estudiante de Teleco que repite el examen de ARA el 8 de enero de 2027. Ha empezado a releer IPv6 pero va justo de tiempo y lo escuchará en el coche. Necesita **volver a entender** IPv6 desde cero, no una lista de datos.

**Estilo:** como un buen profesor. Para cada bloque: **el problema** que resuelve, **la solución**, **un ejemplo concreto** con números, y **la idea clave repetida** con otras palabras. Ritmo pausado y repetitivo a propósito. Nada de leer tablas: contarlas.

## Orden

1. Por qué IPv6 y cómo se escribe una dirección. Insistir en la **notación compacta** (le quitaron puntos por no usarla) con un ejemplo hablado.
2. Las dos mitades (red y equipo), el reparto /32, /48, /64, GRP y subred, y la agregación. Multihoming sin BGP.
3. Tipos de dirección, uno a uno: global, link-local, **ULA** (los 40 bits aleatorios, "lo voy a preguntar"), site-local obsoleta, `::` y `::1`. Elección de direcciones solo de pasada.
4. **EUI-64**: para qué sirve y cómo se calcula, despacio, con la MAC `00:11:22:33:44:5a`.
5. Multicast: por qué desaparece el broadcast, `ff02::1`, `ff02::2`, **nodo solicitado** y la **MAC 33:33**.
6. ICMPv6 y Neighbor Discovery: los cinco mensajes con su tipo y su destino.
7. **SLAAC** paso a paso, explicando por qué DAD y RS salen de `::` y por qué el RA va a `ff02::1`.
8. Enviar datos a través del router: **el router cambia MAC, nunca IP**.
9. **MLD**: los cuatro mensajes, unión en silencio, apagado repentino y el **router que arranca** (General Query antes del RA).
10. No fragmentación y Path MTU, brevemente.

## Cierre

Un repaso relámpago de las diez ideas clave, una frase cada una, y ánimo para el examen.

## Duración

25-30 minutos.
