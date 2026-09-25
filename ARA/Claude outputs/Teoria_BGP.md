# Teoría de BGP / Encaminamiento interdominio — ARA (apuntes completos)

> Basado en el "Material de Clase" de Vozmediano (bloque Encaminamiento interdominio, pág. 34-64, justo antes de IPv6). Lo que más cae en examen va marcado con ⭐. Contrastado con las prácticas que hemos resuelto juntos (julio 2019, diciembre 2014) — los ejemplos siguen esa misma notación.

---

## 1. Estructura de Internet

**Tiers informales de proveedores (ISP):**
- **Tier 1**: no son clientes de nadie. Tienen acceso a toda la tabla de rutas de Internet solo por sus relaciones (peering), poseen o alquilan transporte internacional, y entregan tráfico a/desde clientes y a/desde peers por todo el mundo.
- **Tier 2**: no son clientes de nadie en su zona geográfica, pero sí necesitan a otros para llegar al resto de Internet.
- **Tier 3**: dan servicio a usuarios finales, no son proveedores de otros.

**Default free zone**: los routers que no necesitan ruta por defecto porque saben encaminar todo (típicamente los Tier 1, entre ellos).

**Estructura de un PoP** (Point of Presence): routers de frontera (peering con otros operadores/IXP), routers de núcleo, y capas de agregación hacia clientes corporativos y residenciales, más los servicios propios del ISP (DNS, SMTP, hosting).

---

## 2. Encaminamiento inter vs. intradominio ⭐

**Sistema Autónomo (AS)** (definición IETF): conjunto de redes que comparten una estrategia de encaminamiento común, posiblemente gestionadas por una misma administración = dominio de encaminamiento (ISO). Precisa un identificador único (el ASN). Un ISP puede tener uno o más AS.

**Dos tipos de encaminamiento**, cada uno puede tener varios niveles jerárquicos:
- **Intradominio** (IntraSA): dentro de un AS.
- **Interdominio** (InterSA): entre AS.

**Relación entre AS:**
- **Cliente/proveedor**: transporte de tráfico, usualmente con pago.
- **Entre pares (peering)**: sin pago.

**Función de coste — por qué interdominio no usa una métrica simple:**
- Intradominio: una única métrica a lo largo de la ruta, se minimiza un coste.
- Interdominio: pueden existir varias métricas distintas por AS, no hay ni puede haber un coste directo comparable entre rutas de distintos administradores. Se sustituye por una **función de preferencia** que combina varias características de cada ruta (esto es, en esencia, el proceso de selección de ruta de BGP).

**Características deseables** de un protocolo interdominio: topología arbitraria, expresividad, escalabilidad, intercambio de información mínimo, convergencia rápida sin bucles, independencia entre organizaciones, independencia del protocolo intradominio, lentitud de cambio, descentralización de funciones, independencia de protocolos de red.

**Flujo de tráfico vs. flujo de encaminamiento**: van en direcciones opuestas.
- Si filtras el encaminamiento **saliente**, deshabilitas el tráfico **entrante**.
- Si filtras el encaminamiento **entrante**, deshabilitas el tráfico **saliente**.

*(Esto es la base de por qué MED se toca en lo que anuncias hacia fuera para influir en lo que te llega, y LOCAL_PREF se toca en lo que decides tú para influir en lo que envías.)*

**Políticas de uso**: reglas administrativas que afectan a la elección de ruta (cambio, calidad de servicio, clase de usuarios, tiempo, autenticación, no interferencia/límite de recursos, tipo de aplicación).

**Necesidad de las políticas — el ejemplo del libro:**
> D no desea encaminar desde U hasta V → D no anuncia a U que puede alcanzar V.
> X anuncia a U que sabe llegar a A → U NO anuncia a V que sabe llegar a A.

Esta segunda frase **es la política del "valle libre" / regla de oro** que hemos aplicado en todas las prácticas: lo que aprendes de un peer o proveedor no se lo vuelves a anunciar a otro peer o proveedor — solo se anuncia a tus propios clientes. Es la respuesta a la pregunta típica de teoría corta ("otra política frecuente que aplican los operadores, además de que los clientes no propaguen prefijos ajenos"): **no se aplica entre cliente-proveedor**, porque al proveedor sí le cuentas todo lo tuyo y de tus clientes (te paga para eso), y de tu proveedor sí recibes todo (le pagas tú).

---

## 3. BGP — generalidades

**BGP = Border Gateway Protocol v4 (RFC 4271).** Permite a cada AS: recabar de los AS vecinos información de alcanzabilidad, propagarla internamente, determinar "buenas" rutas (según esa información + las políticas), y **anunciar las propias subredes al resto de Internet (es OBLIGATORIO)**.

**Número de Sistema Autónomo (ASN):** identificador de 16 ó 32 bits (RFC 4893).
- Rango privado, prohibido en Internet pública: 64512-65534, y 4200000000-4294967294.
- Reservados: 0, 23456, 65535.
- El resto los asigna el RIR correspondiente.
- Un camino (AS-PATH) contiene una secuencia de ASN.

**¿Cuándo hace falta BGP?** No siempre — solo para proveedores/operadores, o si un cliente necesita conexión a más de un proveedor. *(Esto es exactamente la regla que hemos usado en las prácticas: cliente single-homed → no necesita ASN ni BGP; multihomed a 2+ AS distintos → sí.)*

**Interconexión de redes**: directa entre dos routers frontera, a través de puntos neutros (IXP — Internet eXchange Point, NAP — Network Access Point), o ambos (el punto neutro como respaldo).

**Generalidades de BGP:** encaminamiento salto a salto, distribuido, jerárquico.
- Vecindades: **manuales** (no hace falta estar conectados directamente).
- Intercambio de información: **vector de caminos** (no tiene sentido un "estado de enlaces" en BGP). Libre de bucles (rechaza rutas que porten el propio ASN) y libre de cuenta-a-infinito.
- Cálculo de rutas: camino más corto, matizado por las políticas de uso; prefijo coincidente más largo.

---

## 4. Vecindades: iBGP vs. eBGP ⭐

**eBGP** — entre vecinos BGP de **distinto AS**:
- Habitualmente adyacentes (puede usarse IP unnumbered).
- Envía **una ruta por destino**, con los atributos importantes.
- **Añade el propio ASN** a la secuencia de ASN (AS-PATH).
- **Sobreescribe el atributo NEXT-HOP** (se pone a sí mismo).

**iBGP** — entre vecinos BGP del **mismo AS**:
- No necesariamente adyacentes.
- Autovecino con la interfaz de **loopback** ("el otro" loopback) — no depende de la topología interna, nunca se corta la comunicación con ella. Ojo: no es la 127.0.0.x.
- Debe ejecutarse en **todos los routers internos** que estén entre conexiones al exterior.

### Por qué hace falta iBGP (razonamiento del libro, con R1-R8)

Con una topología tipo R1-R2(AS65001)—R6-R8-R5—R4-R3(AS65002):
- Si R6 dejara de propagar N1/N2 (aprendidos por eBGP de R2), R5 solo se entera si R6 se lo dice **por iBGP**, para que R5 lo vuelva a anunciar por eBGP a AS65002.

**Las dos reglas de propagación, de memoria:**
> **Lo que aprendes con eBGP, lo comunicas por iBGP.**
> **Lo que aprendes con iBGP, lo comunicas por eBGP.**
> Lo que NO aprendes con eBGP, NO lo comunicas por iBGP (¿para qué está el IGP si no?).

Esta última regla es la clave de por qué **una ruta aprendida por iBGP nunca se retransmite a otro vecino iBGP** — solo se retransmiten por iBGP las rutas aprendidas por eBGP (o propias). Es el motivo de fondo de la malla completa.

### ¿Malla total o no?

Lo importante es la **consistencia** de la información. El camino (AS-PATH) se incrementa AL SALIR de cada AS y permanece constante dentro de él — así que si la topología interna tiene bucles, algún router puede acabar recibiendo el mismo "mejor camino" por más de un enlace. Se podría aplicar horizonte dividido (como en RIP), pero entonces el camino no llega a todos los sitios ni siquiera sin bucles. **Una solución es extender las vecindades hasta malla total, pero NO es siempre necesaria ni obligatoria** (existen alternativas: confederaciones, reflectores de rutas — ver §8).

---

## 5. Atributos BGP ⭐⭐ (la parte que más cae, la de los vectores de camino)

Una **ruta** = prefijo + secuencia de atributos.
- **Prefijo**: partición del espacio de direcciones cuya alcanzabilidad se anuncia (dirección + máscara). Inicialmente solo IPv4; con RFC 4760 (MP-BGP) también IPv6.
- Atributos: **reconocidos** (obligatorios o discrecionales) y **opcionales** (transitivos o no transitivos).

| Atributo | Tipo | Qué hace |
|---|---|---|
| **AS-PATH** | Obligatorio | Identifica los AS por los que ha pasado el prefijo. Detecta bucles. Se incrementa a la salida con el ASN del emisor. Se prefieren los más cortos. |
| **NEXT-HOP** | Obligatorio | IP del router que debe usarse para llegar a las rutas anunciadas. |
| **Origen (ORIGIN)** | Obligatorio | Procedencia: IGP (de los protocolos intradominio), EGP (de un vecino externo), Desconocido/Incompleto. Preferencia débil IGP > EGP > desconocido. |
| **Preferencia local (LOCAL_PREF)** | Discrecional | Solo en **iBGP**. Indica qué salida propia prefiere el AS. Mayor = mejor. |
| **MED** (Discriminador de Salida Múltiple) | No transitivo | Indica a los vecinos externos el enlace de **entrada** preferido. Menor = mejor. Afecta a todas las rutas con el mismo AS-PATH (solo comparable entre rutas del mismo AS vecino). |

**El ejemplo canónico del libro (el mismo patrón que hemos usado en las prácticas):**
- LOCAL_PREF: dos routers de AS3847 anuncian internamente el prefijo 208.1.1.0/24 con PREF 800 y PREF 100 — **gana el 800**, ese es el que usará AS3847 para *salir* hacia ese prefijo.
- MED: AS6201 anuncia el mismo prefijo hacia AS3847 con MED 10 por un enlace y MED 100 por otro — AS3847 **prefiere entrar** por el de MED 10.

*(Nota importante que ya vimos en diciembre 2014: LOCAL_PREF se decide antes que MED en el proceso de selección — ver §7 — así que si hay conflicto entre "por dónde quiero salir yo" y "por dónde quiere que le entre el otro", gana quien decide LOCAL_PREF.)*

---

## 6. Mensajes BGP

Fiabilidad sobre **TCP, puerto 179**.

- **OPEN**: abre la conexión y autentica al emisor.
- **UPDATE**: anuncia nuevas rutas o borra las viejas.
- **KEEPALIVE**: mantiene la conexión en ausencia de UPDATE, o asiente un OPEN.
- **NOTIFICATION**: informa de errores en el mensaje precedente, o libera la conexión.
- **[ROUTE-REFRESH]**: capacidad adicional (ver escalabilidad).

Si cae la conexión TCP, hay que **purgar las rutas**.

**Temporizadores habituales** (no os impacientéis en prácticas, son altos por defecto):
- ConnectRetryTimer = 120s
- HoldTimer = 90s (mínimo 3s) — tiempo de silencio para dar por muerto al interlocutor
- KeepAliveTimer = 30s (1/3 del HoldTimer)
- MinRouteAdvertisementIntervalTimer = 5s (iBGP) / 30s (eBGP)
- MinASOriginationIntervalTimer = 15s — espera mínima entre anuncios de un prefijo PROPIO

**Anuncios de ruta por iBGP** (repitiendo la regla clave de §4):
- Solo envía las rutas que aprende **directamente de vecinos eBGP**, no las que aprende de vecinos iBGP.
- Envía todos los atributos.
- **No modifica NEXT-HOP**, que sigue siendo el vecino eBGP del otro AS. *(Esto es justo lo que marcasteis con los círculos en la tabla de diciembre 2014: el next-hop viaja sin tocarse por iBGP.)*

---

## 7. Selección de ruta ⭐⭐ — el orden de prelación completo

En cada instante solo hay **una** ruta BGP activa por bloque de IPs (puede no ser la de la RIB del router). Al establecer la vecindad se intercambia todo el vector; después solo los cambios.

**Orden de prelación (de memoria, en este orden exacto):**
1. Descartar las rutas con **NEXT-HOP inalcanzable**.
2. Escoger la ruta más específica (**prefijo coincidente más largo**).
3. Mayor **LOCAL-PREF**.
4. Ruta generada **localmente**.
5. **AS-PATH** más corto.
6. **NEXT-HOP** más cercano.
7. Menor **origen** (IGP < EGP < desconocido).
8. Menor **MED**.
9. **eBGP mejor que iBGP** ("que pague otro...").
10. Menor coste IGP al siguiente salto.
11. Menor ID de router.

**Por qué esto es la clave del ejercicio de diciembre 2014**: LOCAL_PREF (paso 3) se compara mucho antes que MED (paso 8). Si dos rutas al mismo prefijo ya difieren en LOCAL_PREF, el proceso se resuelve ahí y el MED del otro AS ni se llega a mirar.

**ECMP (Equal-Cost Multipath)**: BGP normalmente guarda solo la mejor ruta por destino; ECMP permite usar varias rutas de igual coste a la vez para balancear tráfico (`maximum-paths <n>`). No modifica mensajes ni atributos, no hay nada que comunicar a nadie. Ojo: no confundir con "balancear prefijos".

---

## 8. Políticas BGP: importación y exportación

**Efecto de las políticas**: determinan la aceptación o rechazo de rutas del UPDATE según la relación entre interlocutores (cliente-proveedor: el primero paga al segundo; entre pares: comparten gastos), basándose en el prefijo o el AS-PATH. **Las rutas rechazadas no se consideran en la elección.**

- **Importación**: qué hacer con las rutas aprendidas de los vecinos y cómo elegir entre ellas.
- **Exportación**: qué rutas anunciar, según el tipo de relación con el vecino. *(Aquí es donde vive la regla de oro del §2.)*

---

## 9. Seguridad ⭐⭐

**Sensible a**: ataques a BGP y al protocolo subyacente, y errores de configuración (anomalías).

- **Ataque de agujero negro**: anunciarse falsamente como la mejor ruta a un destino.
- **Ataque de redirección**: desvío del tráfico a rutas comprometidas (puede seguir llegando al destino, así que es más difícil de detectar).
- **Ataque de redistribución 0.0.0.0/0**: envenena las rutas de los más cercanos haciéndoles creer que el redistribuidor es el mejor camino a cualquier destino.

### Incidente de Pakistán de 2008 ⭐⭐ (pregunta de examen segura)

- AS36561 (YouTube) se anuncia con **208.65.152.0/22**.
- El gobierno de Pakistán ordena bloquear contenidos ofensivos de YouTube.
- Pakistan Telecom (AS17557) se anuncia como ruta a **208.65.153.0/24** (dentro del /22 de YouTube).
- Al ser **más específica**, todo el tráfico a/de YouTube en Pakistán habría sido interceptado y descartado — eso era el objetivo, y hasta ahí sería correcto (bloquear solo dentro de Pakistán).
- **El fallo**: no limitaron el anuncio a Pakistán, lo enviaron a todo el mundo (no filtraron el anuncio saliente hacia fuera de su propio AS/proveedor).
- **Resultado**: 2 horas con YouTube bloqueado mundialmente.

**¿Cómo se habría conseguido el objetivo sin las consecuencias?** Bloqueando el tráfico *localmente* dentro de la red de Pakistan Telecom (p. ej. con una ACL o política de filtrado en sus propios routers de acceso), o si se anunciaba la ruta más específica por BGP, aplicando una **política de exportación** que impidiera que ese anuncio saliera hacia su proveedor ascendente (filtrar el AS_PATH o el prefijo en el border router, para que no se propagara fuera del propio AS).

**Otros incidentes similares** (para contexto, no hace falta memorizarlos): pirateo del prefijo de Northrop Grumman (2003), agujero negro de ISP turco (2004) y chino (2010), suplantación de servidores Bitcoin (2014). Ha habido propuestas para asegurar BGP (soBGP, IRV, SPV, psBGP, Pretty Good BGP, PHAS, SBGP, Whisper...) pero **no se ha implementado ninguna** de forma generalizada.

---

## 10. Escalabilidad de BGP ⭐⭐

Las preguntas de fondo que motivan esta sección: si iBGP malla a los vecinos internos, ¿es escalable? Si crece la red, ¿son escalables los UPDATE? Si cambia una política, ¿hay oscilaciones?

**Las técnicas que da el libro explícitamente (5, bajo el título "Escalabilidad"):**

1. **Refresco de rutas**: problema — cambiar de política exige reiniciar BGP manualmente porque las rutas descartadas con la política antigua no se guardan (costoso, disruptivo, lento). Solución — petición manual de refresco tras el cambio, o el mensaje **ROUTE-REFRESH**.

2. **Grupos de vecinos**: problema — los vecinos iBGP reciben copias idénticas del mismo UPDATE, mallarlos es costoso y se repiten cálculos. Solución — agrupar vecinos con la misma política de **salida** y generar un solo UPDATE para el grupo.

3. **Mitigación de oscilaciones** (route flap damping): problema — un cambio en algún atributo puede causar oscilaciones en la ruta con efecto de largo alcance. Solución — usar el historial para predecir el comportamiento y suprimir rutas inestables, anunciando solo las estables. Mecanismo: penalizar cada cambio en anuncios entrantes de vecinos externos, decrementar la penalización exponencialmente con el tiempo; si se supera un umbral no se propaga la ruta, si se rebaja lo bastante se reanuncia y reinicia la penalización.

4. **Confederaciones**: problema — los vecinos iBGP en malla no escalan. Solución — dividir el AS en sub-AS; entre sub-AS se usa eBGP (como si fueran vecinos externos) pero **se preservan NEXT-HOP, LOCAL_PREF y MED**; dentro de cada sub-AS, malla de iBGP; visto desde fuera sigue siendo el mismo AS. Es la solución "natural" pero compleja — se suelen preferir los reflectores.

5. **Reflectores de rutas (RR)**: problema — igual que confederaciones, la malla no escala. Solución — un RR es un vecino iBGP del que dependen otros (sus **clientes**); el resto de vecinos del RR son "no clientes". Los RR sí están mallados entre sí, y los clientes de un mismo RR pueden estarlo. Regla clave: si el RR recibe la mejor ruta **de un cliente, la anuncia a todos**; si la recibe **de un no-cliente, la anuncia solo a los clientes**. Un cliente puede serlo de varios RR por robustez. Imprescindible en redes de Clos (CPDs); mejor aún si se puede eliminar iBGP del núcleo.

> ⚠️ **Ojo con el "6"**: el examen (`ex201912` P3) pide "las 6 técnicas". El libro, en la diapositiva de "Escalabilidad", solo nombra estas 5 de forma explícita. El candidato más plausible para la sexta es el **ECMP** del §7 (Equal-Cost Multipath), que también mejora la escalabilidad aunque el libro no lo agrupe bajo ese título — pero no está confirmado al 100%. Merece la pena preguntarlo directamente o revisar si hay una diapositiva adicional que se me haya escapado.

---

## Chuleta rápida (lo mínimo para el examen)

- **ASN necesario** solo si eres proveedor/operador, o cliente conectado a más de un proveedor.
- **eBGP**: entre AS distintos, prepend del propio ASN, next-hop a uno mismo. **iBGP**: dentro del mismo AS, next-hop NO se toca, malla completa (o RR/confederación).
- **Regla de propagación**: lo aprendido por eBGP se comunica por iBGP; lo aprendido por iBGP se comunica por eBGP (nunca a otro iBGP).
- **Atributos**: AS-PATH (obligatorio, detecta bucles), NEXT-HOP (obligatorio), Origen (IGP>EGP>desconocido), **LOCAL_PREF** (solo iBGP, mayor mejor, decide *salida* propia), **MED** (a vecinos externos, menor mejor, sugiere *entrada* preferida).
- **Orden de selección**: next-hop alcanzable → prefijo más específico → **LOCAL_PREF** → local → AS-PATH corto → next-hop cercano → origen → **MED** → eBGP>iBGP → coste IGP → router-ID. **LOCAL_PREF siempre antes que MED.**
- **Regla de oro / valle libre**: no anuncies a un peer o proveedor lo aprendido de otro peer o proveedor — solo lo tuyo y lo de tus clientes. No se aplica entre cliente-proveedor.
- **Incidente Pakistán 2008**: ruta más específica + anuncio no limitado geográficamente = bloqueo mundial. Solución: filtrar el anuncio de salida para que no escape del propio AS/proveedor.
- **Escalabilidad (5 seguras + revisar la 6ª)**: refresco de rutas, grupos de vecinos, mitigación de oscilaciones, confederaciones, reflectores de rutas.
