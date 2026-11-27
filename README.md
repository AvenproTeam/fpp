# Fork de Avenpro de FPP (rama `avenpro-v10.4`)

Este fork parte de **FPP 10.4** (commit `123b8ca`, rama `v10.4` de
[FalconChristmas/fpp](https://github.com/FalconChristmas/fpp)) y añade unos pocos
cambios para una instalación concreta: unos 100.000 píxeles repartidos en
**13 controladores GC-6612Pro** (Art-Net, FPGA Gowin), con **565 universos**
(289.280 canales) a **40 fps**, reproducidos desde una **Raspberry Pi 5**
(FPP-CEL-1). La secuencia se diseña en xLights.

Con xLights la instalación funcionaba bien; con FPP aparecían interferencias,
falta de fluidez y fallos en los últimos controladores. Este documento recoge
qué se cambió en el código, por qué, y qué se arregló solo con configuración.

> Las actualizaciones automáticas de FPP desde la web no se aplican a este fork.
> Para pasar a otra versión de FPP hay que reaplicar estos commits sobre ella.

---

## 1. Cambios en el código

| Commit | Qué hace | Estado |
|---|---|---|
| `80d505d` | ArtSync opcional (desactivado por defecto) y ping compatible con GC-6612Pro | **Activo** |
| `617bbb4` | Instala la qdisc `fq` en cada interfaz que no la tenga | **Activo** |
| `23810f7` | Envía el frame Art-Net entero de golpe | **Revertido** (ver 1.4) |

### 1.1 ArtSync opcional (`src/channeloutput/ArtNet.cpp/.h`)

FPP 10.4 envía un paquete **ArtSync** en broadcast (`255.255.255.255`) en cada
frame, sin opción para desactivarlo. xLights no lo envía salvo que se active.
Con varios FPP en la misma red, un controlador puede aplicar el frame con el
sync del FPP equivocado.

- Nuevo ajuste **`ArtNetSendSync`**. Por defecto vale `0`, es decir, **no se
  envía ArtSync**.
- Para volver al comportamiento original, añadir `ArtNetSendSync = "1"` en
  `/home/fpp/media/settings` y reiniciar fppd.

### 1.2 Ping compatible con GC-6612Pro (`src/ping.cpp`)

El stack de red de la FPGA de los GC-6612Pro no responde al ping estándar de
Linux (56 bytes). Solo responde al formato del custom component de Home
Assistant [`AvenproTeam/HA_ping_custom`](https://github.com/AvenproTeam/HA_ping_custom):
ID `0x0001`, secuencia `1`, payload `"homeassistant"` (13 bytes) y checksum con
los dos bytes invertidos.

- FPP usa ese formato **solo para las IPs listadas** en
  `/home/fpp/media/config/gc6612pro_hosts` (una por línea, `#` para
  comentarios). El resto de pings no cambia.
- Al recibir la respuesta de esas IPs, no se exige que coincida la secuencia.
- Se ha comprobado que el paquete generado es idéntico byte a byte al de
  Home Assistant.
- Solo tiene efecto si se activa **Monitor** en las salidas. En la instalación
  actual Monitor está desactivado y el fichero no existe, así que este cambio
  está inactivo.

### 1.3 Instalación de `fq` en cada interfaz (`src/channeloutput/UDPOutput.cpp`)

El pacing de FPP necesita la qdisc `fq` en la interfaz de salida. En 10.4, FPP
solo la instalaba si **ninguna** interfaz Ethernet la tenía. Con dos interfaces
(una con `fq` y otra con `fq_codel`), la segunda se quedaba sin `fq` y el
pacing no actuaba, sin ningún aviso.

- Ahora se revisa cada interfaz con IPv4 y se instala `fq` donde falte.
- Solo se ejecuta cuando el **Pacing** de Channel Outputs no está en Disabled.

### 1.4 Envío del frame entero de golpe: **revertido**

**Problema que intentaba resolver.** En FPP 10.4, todo el Art-Net unicast sale
por **un único socket compartido** (puerto 6454) con los universos de todos los
controladores. Por eso el pacing por controlador nunca se aplica a Art-Net
(en el log nunca aparece `is paced`). En su lugar, FPP envía de 8 en 8
paquetes y, entre lote y lote, espera a que se vacíe el buffer del socket
(`flushBuffers`). En un socket compartido el buffer casi nunca se vacía, así que
la espera agota su límite (~3 ms) en cada lote. Medido con port mirroring, cada
frame de un controlador llegaba repartido en 13–27 ms, cuando xLights lo envía
en menos de 1 ms.

**Por qué se revirtió.** Al entregar el frame completo, el buffer del socket se
llenaba varias veces por frame. Para el socket compartido, FPP cuenta cada
`EAGAIN` sin reiniciar el contador aunque haya progreso. Al décimo da el frame
por perdido y descarta el resto, que siempre es el final: los **últimos
controladores** (ARC 8–10). Ampliar `net.core.wmem_max` no lo resolvió.

Con el revert, los 13 controladores funcionan. La fluidez es buena con la
configuración del apartado 3.

### 1.5 Cambios preparados pero no incluidos

Por si vuelve a hacer falta, hay dos parches preparados que **no** están en la rama:

- **`0004` – Buffer de 4 MB** en el socket Art-Net (`SO_SNDBUFFORCE`), para que
  el frame entero quepa.
- **`0005` – Art-Net a ritmo fijo por software.** Envía en lotes de 16 a un
  ritmo constante, tomado del campo Pacing de Channel Outputs (300 Mbit/s si
  está en Disabled; unos 9 ms por frame, como xLights). Es la alternativa
  correcta al commit revertido si se necesita más fluidez. No se ha probado en
  la instalación.

---

## 2. Problemas encontrados que no eran de código

| Síntoma | Causa | Solución |
|---|---|---|
| Interferencias, saltos | **Deduplicate** activado: FPP no reenvía universos que no cambian y el GC-6612Pro necesita frames completos (xLights siempre los envía) | Deduplicate **desactivado** en todas las salidas |
| Últimos arcos fallan, cortes | **eth0 (Ethernet integrada de la Pi 5)** no saca bien el tráfico a 1 Gbit/s: errores `sendmmsg … output count: 255/565 … Resource temporarily unavailable` y descartes en la interfaz. Probado sola, con otros cables y caminos: siempre falla | El show sale por **eth1** (tarjeta del HAT), directa al MikroTik |
| Tras reiniciar, no funciona aunque eth1 esté bien | La interfaz de salida seguía configurada como `eth0`. FPP enlaza el socket Art-Net a la IP de esa interfaz; sin IP, lo crea sobre loopback | Interfaz de salida = **`eth1`**. No hay opción en la interfaz web: está en el campo `interface` de `co-universes.json`, editable vía API |
| Microcortes | eth0 forzado a 100 Mbit/s durante las pruebas: un frame completo (~2,7 Mbit) tarda ~27 ms, más que los 25 ms disponibles | Volver a autonegociación (1 Gbit/s) |
| Home Assistant pierde pings durante el show | El stack de la FPGA deja de responder ICMP con carga Art-Net, aunque la luz funcione | Subir `ping_count` en la integración o añadir un retardo (`for:`) en las alertas |
| Aviso `Requested output range outside read ranges` | El `.fseq` tiene 289.120 canales y las salidas piden 289.280 (los últimos 160 de ARC10) | Revisar en xLights la configuración de ARC10 |

Hipótesis descartadas por medición: saturación de ancho de banda (el troncal es
gigabit y xLights envía más tráfico sin problemas), paquetes desordenados (las
capturas no muestran ninguno), el ping de FPP (Monitor ya estaba desactivado),
EEE en eth0 (inactivo, el switch no lo soporta) y el uso simultáneo de dos
interfaces (eth0 sola también falla).

---

## 3. Configuración actual de FPP-CEL-1

- **Versión:** este fork, rama `avenpro-v10.4`.
- **eth1** (HAT): `10.19.4.51/24`, red de controladores, sin puerta de enlace.
  **Interfaz de salida del show.**
- **eth0** (integrada): `10.19.5.20/24`, red de gestión, puerta de enlace `10.19.5.1`.
- **Channel Outputs:** 13 salidas Art-Net unicast, modo `threaded: 3`, Pacing
  `Disabled`, **Deduplicate desactivado**, Monitor desactivado.
- **ArtSync:** no se envía (por defecto del fork).

---

## 4. Instalar o actualizar en una FPP

```bash
cd /opt/fpp
sudo git remote add avenpro https://github.com/AvenproTeam/fpp.git   # solo la primera vez
sudo git fetch avenpro
sudo git checkout -B avenpro-v10.4 avenpro/avenpro-v10.4
cd src && sudo make -j4 && sudo systemctl restart fppd
```

Comprobar la versión en ejecución: en `/api/system/info`, el campo
`LocalGitVersion` debe coincidir con el último commit de la rama.

---

## 5. Herramientas de diagnóstico útiles

```bash
# Qué sale realmente del FPP (en el propio FPP)
sudo tcpdump -i eth1 -s 96 -c 20000 -w /home/fpp/media/upload/captura.pcap 'udp port 6454'

# Estado de la qdisc y del pacing (throttled sube si hay pacing)
tc -s qdisc show dev eth1

# Errores de envío de FPP
grep -iE "sendmmsg|budget|drops|paced" /home/fpp/media/logs/fppd.log | tail

# Errores de la tarjeta
ip -s -s link show eth1
ethtool -S eth1 | grep -iE "err|drop"
```

Con port mirroring en el MikroTik, conviene capturar **filtrando por destino**
(`host 10.19.4.x`). Al capturar todo el tráfico de golpe, el Mac perdía
paquetes sin avisar y los resultados no eran fiables.

---

*Documentación original de FPP a continuación.*

---

# FPP - Falcon Player

The Falcon Player (FPP) is a lightweight, optimized, feature-rich sequence player designed to
run on low-cost Single Board Computers (SBC). It was originally created to run on the $35
Raspberry Pi, hence the middle 'P' in the short name but now the FPP supports many more
systems. It is still mostly commonly used on a Raspberry Pi (Zero, 2, 3, 4, 5) or a Beagle Bone (Black, Green, Pocket).
The FPP shorthand is still used but it is now just called Falcon Player.

FPP aims to be controller agnostic, it can talk E1.31,
DDP, DMX, Pixelnet, and Renard to hardware from multiple hardware vendors. Using various capes, FPP
can also be a controller on P5 and P10 Matrixes, or strings of ws2811 pixels.

FPP is intended to be used on Raspberry Pi and Beagle based SBC (single board computers).  These are the only platforms 'supported'.

Docker, other SBCs eg Orange Pi, PC hardware, virtual machines, Debian, Ubuntu installs etc are not 'supported'.

Useful Links:

- [Documentation in Github](./docs/README.md)
- [Falcon Player website](https://www.falconplayer.com)
- [Falcon Christmas forums](http://falconchristmas.com/forum/)
- [Falcon Player sub-forum](http://falconchristmas.com/forum/index.php/board,8.0.html)
- [Wiki](http://falconchristmas.com/wiki/index.php/Main_Page)
