# Guía de enfoque: Podcast NotebookLM 1, repaso final de teoría (ARA)

**Fuentes que hay que subir:** `Repaso_teoria_final.pdf` (contenido principal) y `ARA-OCR.pdf` (por si hace falta ampliar). Creado el 1/10/2026, la noche antes del examen (viernes 2 de octubre).

**Contexto:** estudiante de 4º de Teleco. Mañana tiene el examen de Arquitectura de Redes Avanzadas. Ha repasado hoy, una por una, las 14 preguntas de teoría del documento: las que han caído en los tres últimos exámenes y las que más se repiten en los anteriores. Lo escuchará en el coche, de camino al examen.

**Estilo, lo más importante:** explicativo y **repetitivo a propósito**. Para cada pregunta:
1. Leed el enunciado tal cual cae en el examen.
2. Explicad la respuesta con calma, usando **las palabras del libro** (están entre comillas en el documento).
3. **Repetid la idea clave** en una frase corta antes de pasar a la siguiente.

Ritmo pausado. Es mejor que se le quede a que vaya rápido.

## Orden y énfasis

1. **Protección local frente a restauración extremo a extremo (MPLS).** Remarcar: detour (1 a 1) frente a bypass (compartido), PATHERR al origen, decenas de ms frente a segundos, y que **se combinan**.
2. **Bucles en MPLS.** La tabla: detección (obligatoria, plano de datos, TTL) frente a prevención (opcional, plano de control, lista de LSR, distribución ordenada). Mencionar los segmentos "No-TTL".
3. **Valle libre.** Las dos políticas con la tabla de "a quién le anuncio qué". Las excepciones: hacia el cliente, respaldo mutuo, AS hermanos, tránsito pagado. Frase: "las políticas siguen al dinero".
4. **Pakistán.** Contadlo como una historia: /22 de YouTube, /24 de Pakistan Telecom, PCCW, prefijo más largo, 2 horas. Las dos faltas y las soluciones (ACL fuera de BGP en cada operador, o NO_EXPORT o filtro de exportación).
5. **Cliente IPv4 con 2 ISP sin AS o sin direcciones propias.** Ejemplo numérico del /16 y el /24, agujero negro sin AS, y el contraste con IPv6.
6. **MEF.** Los 5 parámetros, los 3 colores y el método de cálculo (dictar las fórmulas despacio).
7. **Matriz de puentes.** Las 3 ideas clave primero, y luego la tabla **fila por fila**. Insistir en: borde del 802.1ad (pone o apila la S-TAG), el 802.1Q que no entiende 0x88A8, y el 802.1ad que confunde la B-TAG con una S-TAG.
8. **Delimitadora y bruto/etiquetado.** Explicar qué significa cada término y repetir la tabla de 4 casos dos veces (eliminar, nada, insertar o nada, insertar otra).
9. **PE de L3VPN basada en CE frente a PE de VPWS:** son iguales, cambia el CE.
10. **Funciones del encaminamiento y familias.** BGP como vector de caminos.
11. **Asignación, distribución y conservación de etiquetas.** Cuidado de no confundir asignación (bajo demanda) con distribución (independiente u ordenada).
12. **LDP:** "me descubro, me conecto, reparto, aviso".
13. **eBGP/iBGP**, malla completa, RR y confederaciones.
14. **Escalabilidad BGP:** R-G-M-R-C.

## Cierre

Un **repaso relámpago** de las 14, una frase por pregunta, como si fueran tarjetas de memoria. Terminad con un mensaje tranquilo de ánimo para el examen.

## Duración sugerida

25-30 minutos.
