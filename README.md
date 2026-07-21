# Sonda de monitoreo de servicios multicast basada en TSDuck

Implementación de una sonda de monitoreo continuo para servicios de video sobre
IP multicast (MPEG-TS), construida sobre hardware de propósito general
(Raspberry Pi), el analizador [TSDuck](https://tsduck.io/) y una plataforma de
series temporales InfluxDB + Grafana.

Cada servicio monitoreado se instancia como una unidad independiente de systemd
que analiza el flujo de transporte en tiempo real y exporta las métricas
resultantes al backend de series temporales.

<!-- TODO: captura del dashboard de Grafana -->

---

## El problema

La degradación de un servicio de video sobre IP suele detectarse de forma
reactiva, a partir del reclamo del abonado. Las manifestaciones perceptibles
—congelamiento de imagen, artefactos de compresión, pérdida de audio—
constituyen la etapa final de un proceso observable con anterioridad en la capa
de transporte.

El contador de continuidad (*continuity counter*) del MPEG-TS es un campo de
cuatro bits que se incrementa en cada paquete de un mismo PID. Su discontinuidad
indica pérdida, duplicación o reordenamiento de paquetes en la red de
transporte, y constituye el indicador de Prioridad 1 de la norma ETSI TR 101 290
con mayor correlación directa con la degradación percibida en servicios
distribuidos sobre IP.

La presente implementación instrumenta este indicador de forma continua sobre
los servicios multicast transportados, en un punto de medición topológicamente
representativo de la red de distribución.

## Selección de la herramienta de análisis

La implementación adopta TSDuck sobre la base de los siguientes criterios:

- **Análisis en capa de transporte.** El procesamiento opera sobre la estructura
  del MPEG-TS sin decodificación de los flujos elementales de audio y video, lo
  que reduce la demanda computacional en órdenes de magnitud respecto de una
  solución basada en decodificación y habilita el despliegue sobre hardware de
  propósito general de bajo costo.

- **Integración nativa con la plataforma de series temporales.** El complemento
  de salida `influx` exporta las métricas directamente al backend InfluxDB.

- **Extensibilidad del alcance de análisis.** La detección de errores de
  continuidad constituye la línea de base de la implementación. La arquitectura
  de complementos permite incorporar el resto del conjunto de indicadores de
  TR 101 290 —variación de PCR, integridad de tablas de programa, intervalo de
  llegada entre paquetes— sin modificar la topología de la solución ni el modelo
  de despliegue.

- **Arquitectura de procesamiento en cadena.** El modelo de complementos de
  entrada (`-I`), procesamiento (`-P`) y salida (`-O`) se especifica íntegramente
  por línea de comandos, lo que permite parametrizar la cadena de análisis
  mediante variables de entorno e instanciar la unidad de servicio de forma
  declarativa, sin duplicación de configuración entre servicios monitoreados.

## Arquitectura de la solución

```
  Red multicast
       │
       │  IGMP join + MPEG-TS
       ▼
 ┌─────────────────────────────┐
 │  Raspberry Pi               │
 │                             │
 │  eth0  ── interfaz servicio │──► tsp@stream1 ─┐
 │  eth1  ── interfaz gestión  │    tsp@stream2 ─┤
 │                             │    tsp@streamN ─┤
 │  telegraf (salud del host) ─────────────────  ┤
 └─────────────────────────────┘                 │
                                                 ▼
                                          InfluxDB v2
                                                 │
                                                 ▼
                                            Grafana
```

La separación en dos interfaces responde a la segregación entre el plano de
servicio y el plano de gestión: `eth0` —o una subinterfaz VLAN sobre ella—
recibe exclusivamente el tráfico multicast bajo análisis, mientras que `eth1`
provee el acceso administrativo al equipo. Esta separación tiene implicancias
sobre el reenvío de paquetes en el kernel que se detallan en
[Consideraciones sobre el plano de recepción](#consideraciones-sobre-el-plano-de-recepción).

---

## Procedimiento de instalación

### 1. Sistema base

Generar la imagen de **Raspberry Pi OS Lite (64 bits)** sobre la tarjeta microSD
mediante Raspberry Pi Imager. Actualizar los repositorios y el sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Configuración de hostname

El hostname se propaga como etiqueta en las métricas exportadas
(`--tag probe=%H`), por lo que debe identificar unívocamente el sitio de
emplazamiento de la sonda.

Deshabilitar la sobrescritura por parte de cloud-init en `/etc/cloud/cloud.cfg`:

```yaml
preserve_hostname: true
```

Asignar el nombre y actualizar la resolución local:

```bash
sudo hostnamectl set-hostname sonda-sitio-01
sudo sed -i 's/raspberrypi/sonda-sitio-01/g' /etc/hosts
```

### 3. Configuración de red

Conectar el adaptador USB-Ethernet, que será enumerado como `eth1`. Listar las
conexiones preexistentes y eliminar las asociadas a los dispositivos a
configurar:

```bash
sudo nmcli connection show
sudo nmcli connection delete netplan-eth0
```

#### Interfaz de servicio

Se configura sin gateway, dado que su única función es la recepción del tráfico
multicast:

```bash
sudo nmcli con add con-name "static-eth0" ifname eth0 type ethernet \
  ip4 198.51.100.10/24
sudo nmcli connection up "static-eth0"
```

En caso de que el servicio se transporte etiquetado (a modo de ejemplo,
VID 100), la dirección debe asignarse sobre una subinterfaz VLAN:

```bash
sudo nmcli con add type vlan con-name static-eth0.100 \
  ifname eth0.100 dev eth0 id 100
sudo nmcli con mod static-eth0.100 \
  ipv4.addresses 198.51.100.10/24 ipv4.method manual
sudo nmcli con up static-eth0.100
```

#### Interfaz de gestión

```bash
sudo nmcli con add con-name "static-eth1" ifname eth1 type ethernet \
  ip4 10.0.0.10/29 gw4 10.0.0.9
sudo nmcli connection up "static-eth1"
```

#### Consideraciones sobre el plano de recepción

La configuración con interfaces en subredes distintas requiere verificar dos
parámetros del stack IP del kernel, cuyo efecto sobre la recepción de tráfico
multicast no resulta evidente a partir de los síntomas observados.

**Reverse path filtering.** El modo estricto (`rp_filter = 1`) descarta el
tráfico entrante por `eth0` cuando la ruta hacia el origen del flujo resuelve
por `eth1`. El cuadro resultante es un servicio sin recepción de paquetes pese a
que el grupo multicast figura correctamente suscripto en el equipamiento de red.
El modo *loose* mantiene la validación de existencia de ruta sin exigir simetría
de interfaz:

```bash
sysctl net.ipv4.conf.eth0.rp_filter
echo "net.ipv4.conf.eth0.rp_filter = 2" | sudo tee /etc/sysctl.d/99-probe.conf
sudo sysctl --system
```

**Versión de IGMP.** El kernel emite suscripciones IGMPv3 por defecto. En
plataformas ASM cuyo equipamiento de acceso opera IGMPv2, la suscripción es
descartada sin generar notificación:

```bash
echo "net.ipv4.conf.eth0.force_igmp_version = 2" | sudo tee -a /etc/sysctl.d/99-probe.conf
sudo sysctl --system
```

Verificar la efectiva suscripción a los grupos:

```bash
ip maddr show dev eth0
```

### 4. Sincronización horaria

La sonda debe mantenerse sincronizada, dado que la marca temporal de las
métricas exportadas condiciona la correlación de eventos entre sondas y con el
resto de los sistemas de gestión. Configurar el servicio en
`/etc/systemd/timesyncd.conf`:

```ini
[Time]
NTP=10.0.0.1
```

```bash
sudo systemctl restart systemd-timesyncd
timedatectl status
```

### 5. Instalación de TSDuck

Obtener el paquete correspondiente a Debian ARM 64 bits desde
[tsduck.io/tsduck-binaries](https://tsduck.io/tsduck-binaries/) e instalarlo:

```bash
wget https://github.com/tsduck/tsduck/releases/download/v3.43-4549/tsduck_3.43-4549.debian13_arm64.deb
sudo apt install ./tsduck_3.43-4549.debian13_arm64.deb
```

Verificar la disponibilidad del complemento de salida:

```bash
tsp --list-plugins | grep influx
```

### 6. Instalación de Telegraf

Telegraf no participa del análisis de los flujos de transporte; su función es la
instrumentación del estado del propio equipo —utilización de CPU, memoria,
almacenamiento y temperatura del SoC—. Esta métrica resulta necesaria para
discriminar entre degradación del servicio monitoreado y degradación de la
capacidad de procesamiento de la sonda, dado que el *throttling* térmico induce
pérdidas atribuibles al equipo de medición.

Instalar según el procedimiento para Debian publicado en
[InfluxData Downloads](https://www.influxdata.com/downloads/) y aplicar la
configuración de [`telegraf/telegraf.conf.example`](telegraf/telegraf.conf.example).

```bash
sudo systemctl enable --now telegraf
```

---

## Generación de los servicios de monitoreo

El monitoreo se implementa mediante una unidad de systemd parametrizada, con una
instancia por servicio monitoreado. Este modelo evita tanto la proliferación de
archivos de unidad como la gestión de procesos en segundo plano por fuera del
supervisor del sistema, y delega en systemd el reinicio ante falla y el arranque
ordenado respecto de la disponibilidad de red.

### Unidad de servicio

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
     --interval 60 \
     --tag probe=%H --tag "tuner=${PROVIDER}-${SOCKET}"
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Segregación de la configuración

systemd admite la declaración de múltiples directivas `EnvironmentFile=`, lo que
permite separar los parámetros comunes a todas las instancias de aquellos
específicos de cada servicio monitoreado. Las credenciales de acceso al backend
se declaran una única vez, en un archivo con permisos restrictivos.

`/etc/tsp/common.conf` — modo 0600, propietario `root:root`:

```bash
INFLUX_URL=http://10.0.0.20:8086/
INFLUX_TOKEN=<TOKEN>
INFLUX_ORG=miorg
INFLUX_BUCKET=probe
LOCAL_ADDR=198.51.100.10
```

`/etc/tsp/instances/stream1.conf` — un archivo por servicio monitoreado:

```bash
SOCKET=233.252.0.1:5000
PROVIDER=proveedor-a
```

Habilitación:

```bash
sudo mkdir -p /etc/tsp/instances
sudo chmod 600 /etc/tsp/common.conf
sudo systemctl daemon-reload
sudo systemctl enable --now tsp@stream1
```

La consecuencia operativa de esta segregación es que la rotación del token de
acceso al backend requiere la modificación de un único archivo, con
independencia de la cantidad de servicios monitoreados por la sonda.

### Dimensionamiento del buffer de recepción

El parámetro `--buffer-size` determina la capacidad de absorción de ráfagas y de
los intervalos en que el proceso no alcanza a vaciar el socket de recepción. Su
dimensionamiento se deriva del caudal del flujo y del intervalo de
indisponibilidad que se pretende tolerar:

```
buffer (bytes) = bitrate (bits/s) / 8 × intervalo a absorber (s)
```

Un dimensionamiento insuficiente introduce pérdidas atribuibles al equipo de
medición, que se reportan indistinguibles de las pérdidas del servicio bajo
análisis. Un dimensionamiento excesivo compromete la memoria disponible, factor
relevante en equipos con un número elevado de instancias concurrentes. En
escenarios con caudales heterogéneos, el parámetro debe trasladarse al archivo
de configuración de instancia.

### Operación

```bash
systemctl status 'tsp@*'
journalctl -u tsp@stream1 -f
sudo systemctl restart 'tsp@*'
```

---

## Configuración del sistema de archivos como solo lectura

Una vez configurados la totalidad de los servicios de monitoreo, corresponde
habilitar el Overlay File System a fin de mitigar el desgaste de la tarjeta
microSD por ciclos de escritura, dado que el reemplazo del medio de
almacenamiento implica intervención presencial sobre el emplazamiento.

```bash
sudo raspi-config
# Performance Options -> Overlay File System -> yes
```

Es necesario reiniciar el sistema para aplicar los cambios. La aplicación
posterior de modificaciones persistentes requiere deshabilitar la función,
reiniciar, aplicar los cambios y volver a habilitarla.

---

## Visualización

<!-- TODO: describir los paneles efectivamente implementados -->

El dashboard de referencia se incluye en
[`grafana/dashboard.json`](grafana/dashboard.json).

---

## Licencia

MIT.

## Nota sobre los datos de ejemplo

La totalidad de las direcciones IP consignadas en este documento pertenecen a
los rangos reservados para documentación (RFC 5737) o a rangos de
direccionamiento privado, y los grupos multicast a la asignación de ejemplo
definida en RFC 5771. Deben ser reemplazados por los correspondientes a cada
implementación.
