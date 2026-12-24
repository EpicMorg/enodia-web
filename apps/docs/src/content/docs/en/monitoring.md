---
title: Metrics and alerts
description: enodia's Prometheus metrics, the state file that dates each CVE, and ready-made alerts for Zabbix and Alertmanager.
---

enodia publishes numbers; your monitoring decides when to wake somebody
up. Delivery, escalation, acknowledgement and maintenance windows already
exist in Zabbix and Alertmanager, so enodia has no notifications of its
own.

## Publishing the metrics

[`enodia serve`](/en/cli-reference/#enodia-serve) has them at `/metrics`,
refreshed every `--interval`:

```bash
enodia serve --interval 6h --state /var/lib/enodia/state.json
```

`enodia export --format prometheus` writes the same thing to a file, which
any web server can hand out. A cron job that already builds the HTML
report needs no second process and no second collection:

```bash
enodia collect -o inventory.jsonl
enodia export --from inventory.jsonl --format html -o index.html
enodia export --from inventory.jsonl --format prometheus \
  --state /var/lib/enodia/state.json -o metrics.tmp && mv metrics.tmp metrics
```

[`node_exporter`'s textfile collector](https://github.com/prometheus/node_exporter)
can read that file too, if its name ends in `.prom`.

:::caution[Keep them private]
The metrics say which hosts are vulnerable. Open them to your monitoring
only: `serve` has no authentication of its own.
:::

## The metrics

Every metric has an `id` label, the target's `id` from `enodia.yaml`.

| Metric | Labels besides `id` | Value |
|---|---|---|
| `enodia_target_info` | `product`, `owner` | always 1 |
| `enodia_version_info` | `product`, `owner`, `version`, `latest`, `cycle` | always 1; `latest` is the newest release of the branch (`cycle`) the target is on, both empty if unknown |
| `enodia_patch_status`, `enodia_lifecycle_status`, `enodia_branch_status` | `status` | 1 for the current state |
| `enodia_severity` | — | 0 none, 1 info, 2 warn, 3 fail; CVEs don't affect it |
| `enodia_eol_timestamp_seconds`, `enodia_support_end_timestamp_seconds` | — | when support ends |
| `enodia_probe_success` | — | 1 if the target answered, 0 if not |
| `enodia_last_success_timestamp_seconds` | — | when it last answered |
| `enodia_cves` | `owner`, `scope`, `severity`, `fix` | distinct open CVEs |
| `enodia_cve_oldest_seen_timestamp_seconds` | same as `enodia_cves` | when the longest-open of them was first seen; needs [`--state`](#the-state-file) |

The last four are new in 2.3, as is the `owner` label. The CVE ones need a
[`cve:` block](/en/cve/#configuration).
`enodia_version_info` is new in 2.4.

- **`owner`** — the team responsible for the target, from
  [`owner`](/en/configuration/#targets) in `enodia.yaml`. Route alerts by it.
- **`scope`** — `package` for a host's installed packages, `service` for a
  service's own version. Alert on `package` first: `service` also counts
  CVEs the distribution has already fixed by a backport (see
  [Service targets and host targets](/en/cve/#service-targets-and-host-targets)).
- **`severity`** — `critical`, `high`, `medium`, `low` or `unknown`. For
  packages it's the distribution's own rating, with NVD's where there is
  none. On Debian NVD's comes first, because the Debian tracker leaves most
  CVEs unrated. nginx.org's advisories currently carry no ratings either.
- **`fix`** — `available`, `subscription` (published only for
  [Ubuntu Pro](/en/cve/#fixes-that-need-ubuntu-pro)) or `unknown` (every
  `service` CVE).

:::caution[Alert on 2.3.2 or later]
Versions 2.3.0 and 2.3.1 report far too many critical CVEs on Ubuntu, Linux
Mint and the RHEL family: each one got the severity of the worst CVE in its
security notice.
:::

:::tip[Configure `cve.nvd` too]
Without NVD's ratings, nearly all of a Debian host's CVEs are
`severity="unknown"`, and an alert on critical ones never fires.
:::

**Zero and absent are different.** A target that was checked and has no
open CVEs gets zeros. One that enodia has no CVE data for gets no
`enodia_cves` at all, so don't read a missing series as "clean".

## The state file

One inventory can't tell how long a CVE has been open, or what was open on
a target that has stopped answering. `--state <file>`, for `serve` and
`export --format prometheus`, remembers both between runs:

- when each CVE was first seen on each target, which is what
  `enodia_cve_oldest_seen_timestamp_seconds` reports;
- what was open on a target when it last answered. While it's silent, its
  `enodia_cves` keep those values and `enodia_probe_success` is 0. Without
  the file they disappear, which looks like a fix.
  Since 2.4 the file also keeps its last known version.

Dates start from the first run with the file. A CVE that goes away and
comes back gets a new date.

The file can't be rebuilt from anything else, so back it up if the dates
matter. A corrupt or unwritable one is an error at start, never a silent
reset, and `export` refuses an inventory older than the last one it
recorded. In a container, mount the file's directory, not the file itself:
it's replaced on every run.

## Alerts

enodia's repository has the same set of alerts for both systems, in
[`contrib/`](https://github.com/EpicMorg/enodia/tree/master/contrib). Each
one carries the target's `owner`.

| Condition | Zabbix | Prometheus |
|---|---|---|
| critical package CVEs with a fix available | High | critical |
| …open for over 7 days | Disaster | critical |
| high package CVEs with a fix available | Warning | warning |
| …open for over 30 days | High | critical |
| the version is out of support | High | critical |
| the branch has a newer release | Warning | warning |
| the version is the latest of its branch | Information | — |
| a target hasn't answered for 2 days, or never has | Warning | warning |
| nothing has answered for 36 hours, or there have been no metrics for an hour | Warning | warning |

The two "open for over" alerts need `--state`. An overdue CVE replaces the
plain alert instead of adding a second one, and a collection that has
stopped is one alert, not one per target. `service` CVEs raise no alerts.

A target has only one of the three version alerts at a time. Information isn't a
problem, it just gives every known version a line; to hide those, disable the
trigger prototype. In Zabbix the version alerts also stay open while the
target doesn't answer.

If you collect less often than daily, raise the 36 hours and the 2 days,
keeping the second one larger.

### Zabbix

1. Import the template:
   [`enodia_zabbix_7.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_7.0.yaml)
   for 7.0 and later, 8.0 included, or
   [`enodia_zabbix_6.0.yaml`](https://github.com/EpicMorg/enodia/blob/master/contrib/zabbix/enodia_zabbix_6.0.yaml)
   for 6.0.
2. Link it to a host and set `{$ENODIA.URL}` there to the metrics' address
   (default `http://localhost:8080/metrics`).
3. On the same host, set `{$ENODIA.TARGET.MATCHES}`: a regular expression on
   the ids from `enodia.yaml` that says which targets the host shows. For a
   server and everything that runs on it: `^(web01|web01-nginx|jira-main)$`. For
   one host with the whole fleet: `.*`. Until it's set, nothing is shown.

Every linked host reads the whole metrics page, so for a large fleet use one
host with `.*`.

:::caution[Updating the template from 2.3]
On a host that showed every target, set `{$ENODIA.TARGET.MATCHES}` to `.*`.
Otherwise it stops showing them, and their alerts with them.
:::

The thresholds are macros as well:

| Macro | Default | Meaning |
|---|---|---|
| `{$ENODIA.CVE.CRITICAL.MIN}` | `1` | report critical CVEs from this many on |
| `{$ENODIA.CVE.CRITICAL.OVERDUE}` | `7d` | critical CVEs open longer than this are overdue |
| `{$ENODIA.CVE.HIGH.MIN}` | `1` | report high CVEs from this many on |
| `{$ENODIA.CVE.HIGH.OVERDUE}` | `30d` | high CVEs open longer than this are overdue |
| `{$ENODIA.SILENT}` | `2d` | report a target that hasn't answered for this long |
| `{$ENODIA.STALE}` | `36h` | report that nothing has answered for this long |
| `{$ENODIA.NODATA}` | `1h` | report missing metrics after this long |
| `{$ENODIA.INTERVAL}` | `10m` | how often to read the metrics |

### Prometheus and Alertmanager

Scrape enodia and load
[`enodia.rules.yml`](https://github.com/EpicMorg/enodia/blob/master/contrib/prometheus/enodia.rules.yml):

```yaml title="prometheus.yml"
rule_files:
  - enodia.rules.yml
scrape_configs:
  - job_name: enodia
    static_configs:
      - targets: ["enodia.example.com:8080"]
```

Then route by `owner` in Alertmanager like by any other label.
