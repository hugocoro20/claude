# Guía de enfoque: Podcast NotebookLM 2, claves del examen (IPv6, VPN y trampas)

**Fuentes que hay que subir:** `Claves_examen_fuente.md` (contenido principal) y `ARA-OCR.pdf` (por si hace falta ampliar). Creado el 1/10/2026, la noche antes del examen.

**Contexto:** el mismo estudiante. Este podcast no es de teoría: es la **estrategia para los ejercicios**. Si el examen se parece a los últimos, tendrá un diagrama de mensajes IPv6, una VPN grande con apartados y teoría corta. Lo escuchará justo antes de entrar.

**Estilo:** práctico, como un entrenador antes del partido. Para cada tipo de ejercicio:
1. **Cómo reconocerlo** en el enunciado.
2. **Los pasos** para resolverlo.
3. **Las trampas** en las que ha caído él mismo en los repasos (están en la fuente).

Repetid las trampas al final de cada bloque.

## Orden

1. **Estructura del examen** (1-2 min): la tabla de los tres últimos y el patrón. Mencionar la pista del profesor: el diagrama IPv6 puede terminar en MLD y llevar un puente.
2. **IPv6** (el bloque más largo):
   - Las 4 señales de reconocimiento.
   - Cálculos: EUI-64 con el ejemplo 00:11:22:33:44:0B, nodo solicitado y MAC 33:33. Decid los números despacio.
   - SLAAC trama a trama, remarcando las correcciones: el **RS va desde ::** a FF02::2 con MAC 33:33:00:00:00:02 (no :01); el **RA de respuesta va en unicast al que lo pidió** (página 83: "a la unicast demandante"); el DAD de la global usa **el mismo** nodo solicitado.
   - MLD: Report al grupo desde link-local; unión en silencio; Done a FF02::2; Query específica; datos con origen global.
   - Asignación: /32, /48, /64, /127, /128 y multihoming IPv6 sin BGP.
3. **VPN:**
   - La pregunta inicial (nivel 2 o nivel 3, y qué tipo de CE impone el enunciado).
   - Los 4 servicios con lo que cuenta cada uno.
   - Las reglas de recuento: PE por ciudad, CE por sede, túneles por pares de PE compartidos, PWE3 por enlace, una etiqueta VPN por VRF.
   - Las trampas, contadas con el ejemplo de enero de 2026: el CE router corta las VLAN, el agregador 802.1Q por el puerto único, la VID delimitadora como AC, y la trama CE->PE campo a campo.
4. **Cierre:** la lista de comprobación del final de la fuente, leída despacio como "lo que tienes que hacer al abrir el examen".

## Duración sugerida

20-25 minutos.
