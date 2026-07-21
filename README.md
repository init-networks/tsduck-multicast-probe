# Sonda de monitoreo multicast con Raspberry Pi + TSDuck

Sonda de bajo costo para monitorear la calidad de servicios de video sobre IP
multicast (MPEG-TS), basada en una Raspberry Pi, [TSDuck](https://tsduck.io/) y
un stack InfluxDB + Grafana.

Cada stream monitoreado corre como una instancia independiente de systemd que
analiza el transporte en tiempo real según **ETSI TR 101 290** y publica las
métricas en InfluxDB.

> **Estado:** en producción, monitoreando >150 streams simultáneos sobre
> hardware de ~USD 80 por sonda.

<!-- TODO: screenshot del dashboard de Grafana acá -->

---

## El problema

En una red que transporta televisión sobre IP, el momento en que te enterás de
que un canal se degradó suele ser el momento en que llama el cliente. Los
síntomas —microcortes, pixelado, pérdida de audio— aparecen mucho antes en la
capa de transporte, como errores de continuidad, pérdida de PAT/PMT o jitter de
llegada de paquetes.

TR 101 290 define exactamente ese conjunto de indicadores. Lo único que hace
falta es medirlos de forma continua y en el punto correcto de la red.

## Por qué TSDuck

- Analiza MPEG-TS a nivel de transporte, no de contenido: no hay que decodificar
  video, y por eso una Raspberry Pi alcanza y sobra.
- Trae salida nativa a InfluxDB (`-P influx`), así que no hay parsers propios ni
  scripts intermedios que mantener.
- Arquitectura de pipeline (`-I` entrada, `-P` procesadores, `-O` salida) que se
  configura entera desde la línea de comandos, lo que la hace trivialmente
  parametrizable desde systemd.

## Arquitectura

```
  Red multicast
       │
       │  IGMP join + MPEG-TS
       ▼
 ┌─────────────────────────────┐
 │  Raspberry Pi               │
 │                             │
 │  eth0  ── interfaz servicio │──► tsp@stream1 ─┐
 │  eth1  ── interfaz mgmt     │    tsp@stream2 ─┤
 │                             │    tsp@streamN ─┤
 │  telegraf (salud del host) ─────────────────  ┤
 └─────────────────────────────┘                 │
                                                 ▼
                                          InfluxDB v2
                                                 │
                                                 ▼
                                            Grafana
```

Dos interfaces separadas a propósito: `eth0` (o una subinterfaz VLAN) recibe el
tráfico multicast, `eth1` queda para administración. Ver
[Nota sobre rp_filter](#nota-sobre-rp_filter) más abajo, porque esta separación
tiene una consecuencia que rompe la sonda de forma poco obvia.

---

## Instalación

### 1. Sistema base

Grabar **Raspberry Pi OS Lite (64 bits)** con Raspberry Pi Imager y actualizar:

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Hostname

El hostname se usa como tag en las métricas (`--tag probe=%H`), así que conviene
que sea descriptivo del sitio donde está la sonda.

```bash
# Evitar que cloud-init lo sobrescriba
echo "preserve_hostname: true" | sudo tee -a /etc/cloud/cloud.cfg

sudo hostnamectl set-hostname sonda-sitio-01
sudo sed -i 's/raspberrypi/sonda-sitio-01/g' /etc/hosts
```

### 3. Red

Conectar el adaptador USB-Ethernet (será `eth1`) y listar lo que haya:

```bash
sudo nmcli connection show
sudo nmcli connection delete netplan-eth0   # si existe
```

**Interfaz de servicio (`eth0`)** — sin gateway, es solo para recibir multicast:

```bash
sudo nmcli con add con-name "static-eth0" ifname eth0 type ethernet \
  ip4 198.51.100.10/24
sudo nmcli connection up "static-eth0"
```

Si el servicio llega etiquetado (ejemplo, VLAN 100):

```bash
sudo nmcli con add type vlan con-name static-eth0.100 \
  ifname eth0.100 dev eth0 id 100
sudo nmcli con mod static-eth0.100 \
  ipv4.addresses 198.51.100.10/24 ipv4.method manual
sudo nmcli con up static-eth0.100
```

**Interfaz de administración (`eth1`)** — esta sí lleva gateway:

```bash
sudo nmcli con add con-name "static-eth1" ifname eth1 type ethernet \
  ip4 10.0.0.10/29 gw4 10.0.0.9
sudo nmcli connection up "static-eth1"
```

#### Nota sobre `rp_filter`

Con dos interfaces en subredes distintas, el *reverse path filtering* estricto
de Linux puede descartar el tráfico multicast entrante por `eth0`, porque la
ruta de retorno hacia el origen del stream sale por `eth1`. El síntoma es
desconcertante: el IGMP join se ve en el switch, el grupo aparece en la tabla
del router, y `tsp` no recibe un solo paquete.

Verificar y, si hace falta, relajarlo:

```bash
sysctl net.ipv4.conf.eth0.rp_filter    # 1 = estricto
echo "net.ipv4.conf.eth0.rp_filter = 2" | sudo tee /etc/sysctl.d/99-probe.conf
sudo sysctl --system
```

El modo `2` (*loose*) alcanza: sigue validando que exista alguna ruta hacia el
origen, sin exigir que sea por la misma interfaz.

#### IGMP

El kernel usa IGMPv3 por defecto. Si la red de acceso solo habla v2 —común en
plataformas ASM con switches viejos—, el join se ignora silenciosamente:

```bash
echo "net.ipv4.conf.eth0.force_igmp_version = 2" | sudo tee -a /etc/sysctl.d/99-probe.conf
sudo sysctl --system
```

Verificar que el join efectivamente se está haciendo:

```bash
ip maddr show dev eth0
```

### 4. Sincronización horaria

Sin hora correcta las métricas de jitter y de intervalo no significan nada.
Editar `/etc/systemd/timesyncd.conf`:

```ini
[Time]
NTP=10.0.0.1
```

```bash
sudo systemctl restart systemd-timesyncd
timedatectl status
```

### 5. TSDuck

Descargar el `.deb` para Debian ARM64 desde
[tsduck.io/tsduck-binaries](https://tsduck.io/tsduck-binaries/):

```bash
wget https://github.com/tsduck/tsduck/releases/download/v3.43-4549/tsduck_3.43-4549.debian13_arm64.deb
sudo apt install ./tsduck_3.43-4549.debian13_arm64.deb
```

Verificar que el plugin de InfluxDB esté disponible:

```bash
tsp --list-plugins | grep influx
```

### 6. Telegraf

Telegraf **no** monitorea los streams —de eso se encarga TSDuck— sino la salud
de la propia sonda: CPU, memoria, disco y temperatura. Una Pi con throttling
térmico empieza a perder paquetes y produce falsos positivos, así que esta
métrica no es decorativa.

Instalar siguiendo el procedimiento de Debian de
[InfluxData Downloads](https://www.influxdata.com/downloads/) y usar
[`telegraf/telegraf.conf.example`](telegraf/telegraf.conf.example).

```bash
sudo systemctl enable --now telegraf
```

---

## Servicios de monitoreo

El corazón del diseño: **una unidad systemd parametrizada**, una instancia por
stream. Nada de scripts que levantan procesos en background ni de un `tsp` por
archivo de servicio.

### La unidad

`/etc/systemd/system/tsp@.service`:

```ini
[Unit]
Description=Monitoreo TSP para %I
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
EnvironmentFile=/etc/tsp/common.conf
EnvironmentFile=/etc/tsp/instances/%i.conf
ExecStart=/usr/bin/tsp --verbose \
  -I ip ${SOCKET} --buffer-size 20000000 --local-address ${LOCAL_ADDR} \
  -P until \
  -P analyze --error-analysis --wide-display \
  -O drop \
  -P influx --host-url ${INFLUX_URL} --token ${INFLUX_TOKEN} \
     --org ${INFLUX_ORG} --bucket ${INFLUX_BUCKET} \
     --tr-101-290 --iat --interval 60 \
     --tag probe=%H --tag "tuner=${PROVIDER}-${SOCKET}"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Configuración: común vs. por instancia

systemd admite múltiples `EnvironmentFile=`, y conviene aprovecharlo. Las
credenciales van una sola vez, en un archivo con permisos restrictivos; lo que
varía por stream va aparte.

`/etc/tsp/common.conf` — **modo 0600, root:root**:

```bash
INFLUX_URL=http://10.0.0.20:8086/
INFLUX_TOKEN=<TOKEN>
INFLUX_ORG=miorg
INFLUX_BUCKET=probe
LOCAL_ADDR=198.51.100.10
```

`/etc/tsp/instances/stream1.conf` — uno por stream:

```bash
SOCKET=233.252.0.1:5000
PROVIDER=proveedor-a
```

```bash
sudo mkdir -p /etc/tsp/instances
sudo chmod 600 /etc/tsp/common.conf
sudo systemctl daemon-reload
sudo systemctl enable --now tsp@stream1
```

Con esta separación, rotar el token de InfluxDB es editar **un** archivo y
reiniciar las instancias, en vez de tocar 150 archivos idénticos. Si ya tenés
sondas desplegadas con el token repetido en cada `.conf`, vale la pena migrar
antes de que la cantidad crezca.

### Sobre `--buffer-size 20000000`

20 MB no es un número mágico. Es aproximadamente el resultado de:

```
bitrate del stream (bits/s) ÷ 8 × segundos de burst a absorber
```

Para un stream de HD a ~8 Mbps, 20 MB dan unos 20 segundos de margen. El buffer
absorbe ráfagas y momentos en que el proceso no llega a leer el socket (por
ejemplo, durante throttling térmico). Demasiado chico produce pérdidas que se
reportan como errores del stream cuando en realidad son de la sonda; demasiado
grande desperdicia memoria, que en una Pi con muchas instancias importa.

Si monitoreás streams de bitrate muy distinto, moveló al `.conf` de instancia.

### Operación

```bash
systemctl status 'tsp@*'                    # estado de todas las instancias
journalctl -u tsp@stream1 -f                # log de una
sudo systemctl restart 'tsp@*'              # tras rotar el token
```

---

## Filesystem en solo lectura

Una vez configurado todo, activar el Overlay File System protege la microSD del
desgaste por escritura. Las sondas quedan meses sin tocarse y una tarjeta muerta
significa un viaje al sitio.

```bash
sudo raspi-config
# Performance Options -> Overlay File System -> yes
```

Reiniciar para aplicar. Para cambios persistentes posteriores hay que
deshabilitarlo, reiniciar, cambiar, y volver a habilitarlo. Conviene dejar los
streams bien definidos antes de este paso.

---

## Dashboard

En [`grafana/dashboard.json`](grafana/dashboard.json) hay un dashboard de
ejemplo con los paneles que resultaron más útiles en operación:

- Errores TR 101 290 por prioridad (1, 2 y 3) y por stream
- Bitrate y su desviación respecto del nominal
- IAT (*inter-arrival time*) máximo y desvío estándar — el mejor indicador
  temprano de problemas de red antes de que se traduzcan en errores de TS
- Salud de las sondas: temperatura, CPU, uptime

---

## Costo

| Componente | Aprox. |
|---|---|
| Raspberry Pi 4 (2 GB) | USD 45 |
| microSD 32 GB clase A2 | USD 10 |
| Adaptador USB-Ethernet | USD 12 |
| Fuente + gabinete | USD 15 |
| **Total por sonda** | **~USD 82** |

Contra los equipos comerciales de análisis TR 101 290, que arrancan en el orden
de los cinco dígitos por unidad.

---

## Licencia

MIT.

## Notas

Todas las direcciones IP de este documento pertenecen a los rangos reservados
para documentación (RFC 5737, RFC 6890) o a rangos privados genéricos, y los
grupos multicast a la asignación de ejemplo de RFC 5771. Reemplazalas por las
de tu red.
