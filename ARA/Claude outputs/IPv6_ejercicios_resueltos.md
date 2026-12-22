# IPv6: ejercicios de examen resueltos (corregidos con Hugo, 21-22 dic 2026)

Notación: MAC `00:11:22:33:44:xx` se abrevia `…:xx`. "LL" = link-local. Todas las direcciones en notación compacta.

## Reglas que salen en todos

- **Solo hay dos familias de mensajes:** ND (RS 133, RA 134, NS 135, NA 136; hop limit 255) y MLD (Query 130, Report 131, Done 132; hop limit 1, origen link-local, Router Alert). Más los datos (UDP).
- **El router nunca cambia las IP de lo que reenvía**, solo las MAC (y baja el hop limit). Sus IP solo aparecen en lo que él genera (RA, NS, Query).
- **DAD: origen `::` siempre**, aunque ya haya otras direcciones válidas. Así quien lo recibe sabe que es DAD y no resolución de MAC.
- **RS desde `::`** si se lanza mientras la link-local aún es tentativa (la espera aleatoria de 0-1 s de la RS corre en paralelo con el DAD). Con RS desde `::` la RA va obligatoriamente a `ff02::1`. Las RA periódicas también van siempre a `ff02::1`. **`ff02::1` nunca está mal.**
- **Destinos MLD:** Report → el propio grupo; Done → `ff02::2`; General Query → `ff02::1` con grupo `::`; Query específica → el propio grupo.
- **La MAC de `ff3e::1` es `33:33:00:00:00:01`, la misma que la de `ff02::1`** (el mapeo solo copia 32 bits; los que no están en el grupo descartan en la capa IP).
- **Un origen link-local nunca cruza un router.** El flujo multicast que cruza lleva la global (o ULA) del emisor.

## Ejercicio 1 (1ª conv. 25-26): SLAAC con ULA, A arranca y envía UDP a B

A en el enlace de la int. 1 del router, B en el de la int. 2. MAC `…:5i`. ULA `fd12:3456:789a::/48`, subredes `:1::/64` y `:2::/64`.

| # | Trama | MAC orig → dest | IP orig → dest | Contenido |
|---|---|---|---|---|
| 1 | DAD LL de A | `…:5a` → `33:33:ff:33:44:5a` | `::` → `ff02::1:ff33:445a` | NS, target `fe80::211:22ff:fe33:445a`, sin opción MAC |
| 2 | RS | `…:5a` → `33:33:00:00:00:02` | `::` → `ff02::2` | RS vacío, sin opción MAC |
| 3 | RA | `…:51` → `33:33:00:00:00:01` | `fe80::211:22ff:fe33:4451` → `ff02::1` | M=0 O=0, lifetime>0, prefijo `fd12:3456:789a:1::/64` L=1 A=1, opción MAC `…:51` |
| 4 | DAD ULA de A | `…:5a` → `33:33:ff:33:44:5a` | `::` → `ff02::1:ff33:445a` | NS, target `fd12:3456:789a:1:211:22ff:fe33:445a` (mismo nodo solicitado que la 1) |
| 5 | UDP A→B | `…:5a` → `…:51` | ULA A → ULA B | Datos. **IP destino B, MAC destino router.** Sin NS: la MAC del router venía en la RA |
| 6 | NS del router | `…:52` → `33:33:ff:33:44:5b` | LL router int. 2 → `ff02::1:ff33:445b` | Target ULA de B, opción MAC `…:52` |
| 7 | NA de B | `…:5b` → `…:52` | LL de B → LL router | S=1 O=1, target ULA de B, opción MAC `…:5b` |
| 8 | UDP reenviado | `…:52` → `…:5b` | ULA A → ULA B | **Mismas IP, MAC nuevas** |

- "Llevan tiempo encendidos" = ya tienen direcciones, **no** que el router tenga la MAC de B en caché (caduca). El profesor dibuja NS/NA. Frase: *"si el router tuviera a B en caché, se omitirían 6 y 7"*.

## Ejercicio 2 (2ª conv. 24-25): MLD, A emite a `ff3e::1`; B se une en t=0, C en t=2, C se va en t=4, B en t=6

**Criterio del profesor y del libro (pág. 86-87):** solo informa el primero que se une; *"si B desea adherirse, no necesita enviar REPORT, R1 ya copia el flujo"*. C se une en silencio y, como nunca informó, se va en silencio. RFC 2710 §4: el Report al unirse es "should" y su motivo es *"in case it is the first listener"*; el Done "MAY send nothing" si su Report fue suprimido. **Seguir al profesor.**

| # | t | Trama | IP orig → dest | Contenido |
|---|---|---|---|---|
| 1 | — | Flujo de A (no cruza) | global A → `ff3e::1` | UDP, MAC dest `33:33:00:00:00:01` |
| 2 | 0 | Report de B | LL B → `ff3e::1` | 131, grupo `ff3e::1`, hop limit 1, Router Alert |
| 3 | 0-6 | Flujo reenviado (B, y C de 2 a 4) | global A → `ff3e::1` | MAC orig `…:02` (router) |
| — | 2/4 | C se une y se va en silencio | — | — |
| 5 | 6 | Done de B | LL B → `ff02::2` | 132, grupo `ff3e::1` (MAC `33:33:00:00:00:02`) |
| 6 | 6 | Query específica | LL router int. 2 → `ff3e::1` | 130, grupo `ff3e::1`, 1 s. Nadie contesta → **deja de copiar** (RFC: 2 veces) |

Variante Ene 2015 / Jun 2014: **se va primero el que hizo Report** → Done → Query específica → **el otro contesta con Report** y el flujo sigue (ejemplo del libro, pág. 87).

## Ejercicio Oct 2026: router apagado → flujo multicast → apagado repentino de B

A (int. 1) emisor, B (int. 2) quiere recibir `ff3e::1`. A y B encendidos solo con link-local. Globales `2001:db8:1:1::/64` y `2001:db8:1:2::/64`.

| # | Trama | MAC orig → dest | IP orig → dest | Contenido |
|---|---|---|---|---|
| 1 | GQ int. 1 | `…:01` → `33:33:00:00:00:01` | `fe80::211:22ff:fe33:4401` → `ff02::1` | 130, grupo `::`, 10 s. Nadie contesta |
| 2 | GQ int. 2 | `…:02` → `33:33:00:00:00:01` | `fe80::211:22ff:fe33:4402` → `ff02::1` | Igual |
| 3 | Report de B | `…:0b` → `33:33:00:00:00:01` | LL B → `ff3e::1` | 131, grupo `ff3e::1` (retardo aleatorio ≤10 s) |
| 4 | RA int. 1 | `…:01` → `33:33:00:00:00:01` | LL router → `ff02::1` | Prefijo `2001:db8:1:1::/64` L=1 A=1 |
| 5 | RA int. 2 | `…:02` → `33:33:00:00:00:01` | LL router → `ff02::1` | Prefijo `2001:db8:1:2::/64` |
| 6 | DAD global A | `…:0a` → `33:33:ff:33:44:0a` | `::` → `ff02::1:ff33:440a` | NS, target global de A |
| 7 | DAD global B | `…:0b` → `33:33:ff:33:44:0b` | `::` → `ff02::1:ff33:440b` | NS, target global de B |
| 8 | Flujo de A | `…:0a` → `33:33:00:00:00:01` | `2001:db8:1:1:211:22ff:fe33:440a` → `ff3e::1` | UDP |
| 9 | Flujo reenviado | `…:02` → `33:33:00:00:00:01` | igual que la 8 | Hay Report de B |
| — | B se apaga | — | — | **Sin Done.** El router sigue reenviando |
| 10 | GQ periódica (125 s) | igual que la 2 | | Nadie contesta → a los **260 s** (2×125+10) borra el grupo y corta |

- **Criterio del profesor: GQ antes que RA.** B contesta a la GQ desde su link-local; no necesita global para MLD.
- Con el router apagado el flujo no puede llegar a B: no hay quien reenvíe y A solo tiene link-local (no cruza routers). A emite cuando ya tiene global.
- Matices RFC no dibujados: 2 GQ al arrancar, DAD del router, Reports de los grupos de nodo solicitado.
