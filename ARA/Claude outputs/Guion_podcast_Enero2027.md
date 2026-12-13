# Guía de enfoque: podcast NotebookLM de arranque para el examen de enero (ARA)

**Fuentes que hay que subir:** `Enero2027_Criterios_y_plan.md` (contenido principal) y, si se quiere, `ARA-OCR.pdf` para ampliar.

**Contexto:** estudiante de 4º de Teleco que suspendió ARA en octubre con un 3,5 (necesitaba un 4) y vuelve a presentarse el **8 de enero de 2027**. Fue a la revisión y sabe exactamente qué le quitó el profesor. Además, un compañero le ha pasado lo que el profesor ha dicho en clase este curso que "cae seguro". Lo escuchará volviendo del trabajo, antes de empezar a estudiar el lunes.

**Objetivo:** que termine el episodio con tres ideas claras: **qué no puede volver a fallar**, **qué ha dicho el profesor que cae** y **cómo se va a organizar** hasta el examen. Tono animante pero práctico: el suspenso fue por medio punto y casi todo lo que falló tiene arreglo sencillo.

**Estilo:** conversación clara y algo repetitiva, para escuchar conduciendo. Explicad cada punto y repetid la idea clave con otras palabras antes de pasar al siguiente. Nada de leer tablas: contadlas.

## Orden y énfasis

1. **Cómo fue octubre** (2 min): MEF perfecto (2/2), IPv6 parcial, BGP 0,2 y VPN casi a cero. El mensaje: tiene base, el problema fueron errores concretos y corregibles.

2. **Los fallos que no se pueden repetir** (el bloque más importante, repetidlo al final):
   - IPv6: rellenar **todos los campos** de cada trama; **el router no cambia la IP origen** (solo las MAC); notación **sin ceros a la izquierda**; si el que arranca es el **router**, primero **General Query** y luego **RA**.
   - VPN: **L3VPN ⇒ CE router**, la VLAN no se transporta; **dibujar la trama** campo a campo con valores; **hacer siempre el direccionamiento**.
   - BGP: practicar vectores hasta que salgan rápido.

3. **Lo que el profesor ha dicho que cae seguro:**
   - **VPN en L2VPN** con 2 empresas, 3 ciudades y una sola boca en el PE: VPWS, CE 802.1ad que pone la etiqueta delimitadora, y la frase *"hay que explicar, el dibujo no puntúa"*. Remarcad el contraste: **L2VPN → CE puente con 802.1ad; L3VPN → CE router**.
   - **SLAAC con direcciones localmente únicas** resuelto en clase: la ULA `FC42:7123:ABF1::/48`, la secuencia RS (desde `::` a `FF02::2`), RA a **`FF02::1`** (así lo dibujó el profesor), DAD, UDP, NS del router hacia B, NA y UDP reenviado. Y las variantes: con un switch en lugar de router (solo link-local) y con multicast.
   - **ULA:** *"lo voy a preguntar"*. Decir siempre que **40 bits se eligen al azar**, con probabilidad de colisión 1/2⁴⁰.
   - **BGP:** el escenario 2.3 (13 sesiones; 8 si los clientes son IPv6) y la idea de que en IPv4 un cliente necesita BGP y en IPv6 no.

4. **Las preguntas cortas que dejó caer en clase:** por qué LDP usa la loopback, por qué eBGP no, por qué TCP y no UDP, cómo consigue fiabilidad RIP, las dos ventajas de usar direcciones privadas dentro con MPLS, y la idea de GMPLS. Una pregunta, una respuesta corta, y repetirla.

5. **El plan:** lunes 14-20 dic IPv6; 21-27 VPN; 28 dic-3 ene BGP y teoría; 4-7 ene simulacros cronometrados.

## Cierre

Repasad en un minuto los fallos que no se pueden repetir, como una lista de comprobación, y terminad con un mensaje de ánimo: el lunes empieza por el SLAAC de clase.

## Duración sugerida

15-20 minutos.
