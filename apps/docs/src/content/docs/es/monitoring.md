---
title: Métricas y alertas
description: Las métricas de Prometheus de enodia, el archivo de estado que fecha cada CVE y alertas listas para usar en Zabbix y Alertmanager.
---

enodia publica números; su sistema de monitorización decide cuándo
despertar a alguien. La entrega, el escalado, la confirmación y las
ventanas de mantenimiento ya existen en Zabbix y Alertmanager, así que
enodia no tiene notificaciones propias.

## Publicación de las métricas

[`enodia serve`](/es/cli-reference/#enodia-serve) las ofrece en `/metrics`,
actualizadas en cada `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` escribe lo mismo en un archivo, que
puede servir cualquier servidor web. Una tarea de cron que ya genera el
informe HTML no necesita un segundo proceso ni una segunda recopilación:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

El [recopilador textfile de `node_exporter`](https://github.com/prometheus/node_exporter)
también puede leer ese archivo, si su nombre termina en `.prom`.

:::caution[Manténgalas privadas]
Las métricas indican qué hosts son vulnerables. Permita el acceso solo a su
sistema de monitorización: `serve` no tiene autenticación propia.
:::

## Las métricas

Todas las métricas tienen una etiqueta `id`, el `id` del destino en
`enodia.yaml`.

| Métrica | Etiquetas además de `id` | Valor |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | siempre 1 |
| `enodia_version_info` | `product`, `owner`, `version`, `latest`, `cycle` | siempre 1; `latest` es la versión más reciente de la rama (`cycle`) en la que está el destino; ambas quedan vacías si se desconocen |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 para el estado actual |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; las CVE no la afectan |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | cuándo termina el soporte |
| `enodia_probe_success` | — | 1 si el destino respondió, 0 si no |
| `enodia_last_success_timestamp_seconds` | — | cuándo respondió por última vez |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | CVE abiertas distintas |
| `enodia_cve_oldest_seen_timestamp_seconds` | las mismas que `enodia_cves` | cuándo se vio por primera vez la que lleva más tiempo abierta; necesita [`--state`](#el-archivo-de-estado) |

Las cuatro últimas son nuevas en la 2.3, al igual que la etiqueta `owner`.
Las de CVE necesitan un [bloque `cve:`](/es/cve/#configuración).
`enodia_version_info` es nueva en la 2.4.

- **`owner`**: el equipo responsable del destino, tomado de
  [`owner`](/es/configuration/#targets) en `enodia.yaml`. Enrute las
  alertas según esta etiqueta.
- **`scope`**: `package` para los paquetes instalados de un host, `service`
  para la versión propia de un servicio. Empiece por las alertas sobre
  `package`: `service` también cuenta las CVE que la distribución ya ha
  corregido mediante un retroporte (consulte
  [Destinos de servicio y destinos de host](/es/cve/#destinos-de-servicio-y-destinos-de-host)).
- **`severity`**: `critical`, `high`, `medium`, `low` o `unknown`. Para los
  paquetes es la valoración propia de la distribución, y la de NVD cuando
  no hay ninguna. En Debian se usa primero la de NVD, porque el tracker de
  Debian deja sin valorar la mayoría de las CVE. Los avisos de nginx.org
  tampoco incluyen valoraciones actualmente.
- **`fix`**: `available`, `subscription` (publicada solo para
  [Ubuntu Pro](/es/cve/#correcciones-que-requieren-ubuntu-pro)) o `unknown` (todas las
  CVE de `service`).

:::caution[Use la versión 2.3.2 o posterior para las alertas]
Las versiones 2.3.0 y 2.3.1 muestran demasiadas CVE críticas en Ubuntu, Linux
Mint y la familia RHEL: cada una recibía la severidad de la CVE más grave de su
aviso de seguridad.
:::

:::tip[Configure también `cve.nvd`]
Sin las valoraciones de NVD, casi todas las CVE de un host Debian son
`severity="unknown"`, y una alerta sobre las críticas nunca se dispara.
:::

**Cero y ausente no son lo mismo.** Un destino que se comprobó y no tiene
CVE abiertas recibe ceros. Uno para el que enodia no tiene datos de CVE no
recibe ninguna `enodia_cves`, así que no interprete una serie ausente como
«limpio».

## El archivo de estado

Un único inventario no puede indicar cuánto tiempo lleva abierta una CVE,
ni qué había abierto en un destino que ha dejado de responder.
`--state <file>`, para `serve` y `export --format prometheus`, recuerda
ambas cosas entre ejecuciones:

- cuándo se vio por primera vez cada CVE en cada destino, que es lo que
  informa `enodia_cve_oldest_seen_timestamp_seconds`;
- qué había abierto en un destino cuando respondió por última vez. Mientras
  no responda, sus `enodia_cves` conservan esos valores y
  `enodia_probe_success` es 0. Sin el archivo desaparecen, lo que parece
  una corrección.
  Desde la 2.4, el archivo también conserva su última versión conocida.

Las fechas empiezan a contar desde la primera ejecución con el archivo. Una
CVE que desaparece y vuelve recibe una fecha nueva.

El archivo no se puede reconstruir a partir de ninguna otra cosa, así que
haga una copia de seguridad si las fechas le importan. Uno dañado o en el
que no se puede escribir es un error al arrancar, nunca un reinicio
silencioso, y `export` rechaza un inventario más antiguo que el último que
registró. En un contenedor, monte el directorio del archivo, no el archivo
en sí: se sustituye en cada ejecución.

## Alertas

El repositorio de enodia incluye el mismo conjunto de alertas para ambos
sistemas, en
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Cada
una lleva el `owner` del destino.

| Condición | Zabbix | Prometheus |
|---|---|---|
| CVE críticas de paquetes con una corrección disponible | High | critical |
| …abiertas durante más de 7 días | Disaster | critical |
| CVE altas de paquetes con una corrección disponible | Warning | warning |
| …abiertas durante más de 30 días | High | critical |
| la versión está fuera de soporte | High | critical |
| la rama tiene una versión más reciente | Warning | warning |
| la versión es la más reciente de su rama | Information | — |
| un destino lleva 2 días sin responder, o nunca ha respondido | Warning | warning |
| nada ha respondido durante 36 horas, o no ha habido métricas durante una hora | Warning | warning |

Las dos alertas «abiertas durante más de» necesitan `--state`. Una CVE
fuera de plazo sustituye a la alerta simple en lugar de añadir una segunda,
y una recopilación que se ha detenido es una sola alerta, no una por
destino. Las CVE de `service` no generan alertas.

Un destino solo tiene una de las tres alertas de versión a la vez. Information
no es un problema: solo da una línea a cada versión conocida; para ocultarlas,
desactive el prototipo de trigger. En Zabbix, las alertas de versión también
siguen abiertas mientras el destino no responde.

Si recopila con una frecuencia inferior a la diaria, aumente las 36 horas y
los 2 días, manteniendo el segundo valor por encima del primero.

### Zabbix

1. Importe la plantilla:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   para la 7.0 y posteriores, incluida la 8.0, o
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   para la 6.0.
2. Vincúlela a un host y establezca en él `{$ENODIA.URL}` con la dirección de
   las métricas (por defecto, `http://localhost:8080/metrics`).
3. En el mismo host, establezca `{$ENODIA.TARGET.MATCHES}`: una expresión
   regular sobre los id de `enodia.yaml` que indica qué destinos muestra el
   host. Para un servidor y todo lo que se ejecuta en él:
   `^(web01|web01-nginx|jira-main)$`. Para un solo host con todos los destinos:
   `.*`. Hasta que se establezca, no se muestra nada.

Cada host vinculado lee la página de métricas completa, así que, si tiene muchos
destinos, use un solo host con `.*`.

:::caution[Al actualizar la plantilla desde la 2.3]
En un host que mostraba todos los destinos, establezca
`{$ENODIA.TARGET.MATCHES}` en `.*`. De lo contrario, dejará de mostrarlos,
junto con sus alertas.
:::

Los umbrales también son macros:

| Macro | Predeterminado | Significado |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | informar de las CVE críticas a partir de esta cantidad |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | las CVE críticas abiertas durante más tiempo están fuera de plazo |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | informar de las CVE altas a partir de esta cantidad |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | las CVE altas abiertas durante más tiempo están fuera de plazo |
| `{$ENODIA.SILENT}` | `2d` | informar de un destino que lleva este tiempo sin responder |
| `{$ENODIA.STALE}` | `36h` | informar de que nada ha respondido durante este tiempo |
| `{$ENODIA.NODATA}` | `1h` | informar de la ausencia de métricas pasado este tiempo |
| `{$ENODIA.INTERVAL}` | `10m` | con qué frecuencia leer las métricas |

### Prometheus y Alertmanager

Configure Prometheus para leer las métricas de enodia y cargue
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Después, enrute por `owner` en Alertmanager como por cualquier otra
etiqueta.
